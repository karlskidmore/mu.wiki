<img src="https://github.com/stelligent/mu/wiki/img/mu.png" width="150">
<br/>

# Traditional Infrastructure

Some applications prefer not to run as Docker containers and therefore would rather launch traditional EC2 instances for each microservice as seen in the following diagram:

![Environment Diagram](https://github.com/stelligent/mu/wiki/img/ms-architecture-ec2.png)

To configure an environment to use traditional EC2 instances for each service rather than containers on ECS, just set the `provider` to `ec2` for the environment:

```yaml
---

environments:
  - name: acceptance
    provider: ec2

```

Finally, you'll need to create an `appspec.yml` file and any necessary hook scripts as per the [CodeDeploy User Guide](http://docs.aws.amazon.com/codedeploy/latest/userguide/reference-appspec-file.html) to define how to setup your EC2 instance to run your application.

The [ec2-provider](https://github.com/stelligent/mu/blob/develop/examples/ec2-provider) example provides a reference on how to setup mu to deploy to EC2 instances.
