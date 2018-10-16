# Mu Extensions

## About

Extensions provide additional features in mu that are not provided in mu's core service.  You can create your own extensions for mu as described in the [wiki](https://github.com/stelligent/mu/wiki/Custom-CloudFormation#extensions).

## Public Extensions

Public extensions are not part of the mu core platform but can be used to extend capabilities of the platform using the `extensions` section of a `mu.yml` file.

## Private Extensions

Private extensions behave the same way as public extensions but require additional permissions in order to execute them. The permissions feature has yet to be implemented.

## List of Available Extensions:

* **cfn_nag** - Add [cfn_nag](https://github.com/stelligent/cfn_nag) static analysis of your CloudFormation templates to your pipeline [[stelligent/mu-cfn_nag](https://github.com/stelligent/mu-cfn_nag)]
* **guardduty** - Enable [Amazon GuardDuty](https://aws.amazon.com/guardduty/) for your VPC [[stelligent/mu-guardduty](https://github.com/stelligent/mu-guardduty)]
* **cloudfront** - Create a CloudFront distribution in front of your ALB [[stelligent/mu-cloudfront](https://github.com/stelligent/mu-cloudfront)]
* **Datadog** - Monitor containers with Datadog [[stelligent/mu-datadog](https://github.com/stelligent/mu-datadog)]
* **mongodb** - Add support for defining a MongoDB for your service [[stelligent/mu-mongodb](https://github.com/stelligent/mu-mongodb)]
