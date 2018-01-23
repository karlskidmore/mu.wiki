<img src="https://github.com/stelligent/mu/wiki/img/mu.png" width="150">
<br/>

Anytime mu manages AWS resources, it is done via a CloudFormation template.  To preview the template without actually making any changes in your AWS account, add the `--dryrun` or `-d` flag.  For example:

```
> mu -d env up acceptance
Upserting VPC environment 'acceptance' ...
  DRYRUN: Skipping create of stack named 'mu-vpc-acceptance'.  Template and parameters written to '/tmp/mu-cloudformation'
Upserting ECS environment 'acceptance' ...
  DRYRUN: Skipping create of stack named 'mu-cluster-acceptance'.  Template and parameters written to '/tmp/mu-cloudformation'
```

You can then view the CloudFormation templates and the parameter files passed into the templates in the directory provided in the output message.

# Customization

You can customize the generated CloudFormation by adding a `templates` section to your mu.yml file.  Additionally, you can override the tags applied to the stacks and the parameters used by the stacks via the `tags:` and `parameters:` sections respectively.  The [custom-cloudformation](https://github.com/stelligent/mu/blob/develop/examples/custom-cloudformation) example in the GitHub repo provides a good demonstration:

```
environments:
  - name: example

templates:
  mu-cluster-example:
    Resources:

      # Define a new security group
      ExtraSG:
        Type: AWS::EC2::SecurityGroup
        Properties:
          VpcId:
            Fn::ImportValue: !Sub ${VpcId}
          GroupDescription: Example additional ECS Host Security Group
          SecurityGroupIngress:
          - IpProtocol: tcp
            FromPort: '8080'
            ToPort: '8080'
            CidrIp: !Ref SshAllow

      ## Update the existing launch config to reference new SG
      ContainerInstances:
        Properties:
          SecurityGroups: [ !Ref ExtraSG ]


## Override stack parameters
parameters:
  'mu-environment-acceptance':
    ImageId: ami-xxx

## Override stack tags
tags:
  'mu-environment-acceptance':
    CostCenter: research
```

In this example, the `mu-cluster-example` stack will be updated to include an additional security group named `ExtraSG`.  Additionally, the existing resource that mu creates named `ContainerInstances` will be modified to include the additional security group.


**WARNING**: do not use the short for for intrinsic functions (e.g. use `Fn::Sub`, not `!Sub`).  The `!` is a YAML tag and is not able to survive deserialization and serialization.

# Handling Arrays
By default, arrays are *merged* by concatenating them together.  In some cases, you may want to replace an entire array.  This can be done with `Fn::Replace`:

```
      ...

      ContainerInstances:
        Properties:
          SecurityGroups:
            Fn::Replace:
              - !Ref ExtraSG
```

Additionally, if you want to merge values in a array, consider `Fn::Splice`:

```
    ...

    Actions:
      Fn::Splice:
        - 1                 # start splice at index `1` in the existing list
        - 2                 # merge with next `2` items
        - - RunOrder: 10    # set the `RunOrder` for index `1`
          - RunOrder: 20    # set the `RunOrder` for index `2`
```



# Extensions
You can share custom CloudFormation via extensions.  The [extension](https://github.com/stelligent/mu/blob/develop/examples/extension) example in the GitHub repo provides a good demonstration:

```
## Supported URL can be:
##  - relative path to a directory, zipball or tarball
##  - s3 URL to zipball or tarball
##  - http/https/file URL to zipball or tarball
extensions:
  - url: security-group                     # relative path
  - url: s3://my-bucket/prefix/file.zip
  - url: https://www.mysite.com/file.tar.gz
```

You can optionally specify a `mu-extension.yml` file in the root of your extension:

```
name: bucket            # name of extension
version: '1.0'          # version of extension

## use 'templateUpdateMode: replace' to completely replace a template
templateUpdateMode: merge
```

## FAQ
How do I declare the correct IAM permissions for my mu extension?

How do I find the mu's existing CloudFormation assets and how do I merge template content?

https://github.com/stelligent/mu/tree/master/templates/assets

What is the purpose of the `mu-extensions.yml` file and how do I create one?

How do I release an extension on GitHub

How do I refer to the extension from within the `mu.yml`?

How do I use dry run to get the environment names?

How do I refer to environment names within the `mu.yml`?

How do I pass in parameters to the extension within the `mu.yml`?

How do I test the mu extension by starting with a baseline mu example? 

How do I use multiple extensions in the same `mu.yml`?

What is the suggested GitHub repository naming convention for a mu extension?

What is the suggested parameter naming convention for a mu extension (CloudFormation template)?


**WARNING**: do not use the short for for intrinsic functions (e.g. use `Fn::Sub`, not `!Sub`).  The `!` is a YAML tag and is not able to survive deserialization and serialization.
