<img src="https://github.com/stelligent/mu/wiki/img/mu.png" width="150">
<br/>

# CLI usage

Check out the following pages for details on specific subcommands:

* **[Environments](https://github.com/stelligent/mu/wiki/Environments#commands)** - managing VPCs, ECS clusters, container instances and ALBs
* **[Services](https://github.com/stelligent/mu/wiki/Services#commands)** - managing ECS service configuration
* **[Databases](https://github.com/stelligent/mu/wiki/Databases#commands)** - managing RDS configuration
* **[Pipelines](https://github.com/stelligent/mu/wiki/Pipelines#commands)** - managing continuous delivery pipelines
* **[Validate](https://github.com/stelligent/mu/wiki/Validate#commands)** - validate mu.yml configuration file

The following args are available on all subcommands:

```bash
# Path to mu config
> mu -c path/to/mu.yml ...

# AWS region
> mu -r us-west-2 ...

# or via environment variable
> AWS_REGION=us-west-2 mu ...

# AWS profile
> mu -p my-profile ...

# or via environment variable
> AWS_PROFILE=my-profie mu ...

# Assume role role before connecting to AWS service
> mu -a arn:aws:iam....

# Use a different namespace for your cloudformation stacks (default: "mu")
> mu -n foo ...

# Allows the replacement or deletion of Databases Or KMS Keys
> mu --allow-data-loss
```
