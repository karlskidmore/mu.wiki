<img src="https://github.com/stelligent/mu/wiki/img/mu.png" width="150">
<br/>

Amazon ECS (EC2 Container Service) provides an excellent platform for deploying microservices as containers.  The challenge however is that there is a significant learning curve for microservice developers to deploy their applications in an efficient manner.  Specifically, they must learn to use CloudFormation to orchestrate the management of ECS, ECR, EC2, ELB, VPC, and IAM resources.  Additionally, tools like CodeBuild and CodePipeline must be mastered to create a continuous delivery pipeline for their microservices.

To address these challenges, this tool was created to simplify the declaration and administration of the AWS resources necessary to support microservices.  Similar to how the [Serverless Framework](https://serverless.com/) improved the developer experience of Lambda and API Gateway, this tool makes it easier for developers to use ECS as a microservices platform.

The `mu` tool uses CloudFormation stacks to manage all resources it creates.  Additionally, `mu` will not create any databases or other AWS resources to support itself.  It will only create resources (via CloudFormation) necessary to run your microservices.  This means at any point you can stop using `mu` and continue to manage the AWS resources that it created via AWS tools such as the CLI or the console.

![Architecture Diagram](https://github.com/stelligent/mu/wiki/img/mu-architecture.gif)

# Demo
Watch the 90 second demo below to see mu in action!

![Demo](https://github.com/stelligent/mu/wiki/quickstart/mu-quickstart.gif)

# Getting Started
Install latest version to /usr/local/bin (or for additional options, see [wiki](https://github.com/stelligent/mu/wiki/Installation)):

```bash
curl -s https://getmu.io/install.sh | sh
```

Assuming your project already has a Dockerfile, you can initialize your mu.yml file with: `mu init`.  More details available in the [quickstart](https://github.com/stelligent/mu/wiki/Quickstart).

# Examples
Check out the the following snippets of `mu.yml` configuration that you can use in your own project:

* **[Basic](https://github.com/stelligent/mu/tree/develop/examples/basic)** - Simple website with continuous delivery pipeline deploying to dev and prod environments
* **[Service Discovery](https://github.com/stelligent/mu/tree/develop/examples/consul)** - Service discovery via [Consul](https://www.consul.io/) and [Registrator](http://gliderlabs.com/registrator/latest/)
* **[Test Automation](https://github.com/stelligent/mu/tree/develop/examples/pipeline-newman)** - Example of automating end-to-end testing via [Newman](https://github.com/postmanlabs/newman)
* **[Databases](https://github.com/stelligent/mu/tree/develop/examples/database)** - Defining databases for a service
* **[Scheduled Tasks](https://github.com/stelligent/mu/tree/develop/examples/scheduled-tasks)** - Defining commands to be run on a recurring schedule
* **[Env Variables](https://github.com/stelligent/mu/tree/develop/examples/service-env-vars)** - Defining environment variables for the service
* **[Local Env Variables](https://github.com/stelligent/mu/tree/develop/examples/mu-yml-env-variables)** - Substituting local environment variables into `mu.yml`
* **[HTTPS](https://github.com/stelligent/mu/tree/develop/examples/elb-https)** - Enable HTTPS on the ALB for an environment
* **[DNS](https://github.com/stelligent/mu/tree/develop/examples/elb-dns)** - Associate Route53 resource record with ALB for an environment
* **[VPC Target](https://github.com/stelligent/mu/tree/develop/examples/vpc-target)** - Targeting an existing VPC for an environment
* **[Custom CloudFormation](https://github.com/stelligent/mu/tree/develop/examples/custom-cloudformation)** - Demonstration of adding custom AWS resources via CloudFormation
* **[VPN Connection](https://github.com/stelligent/mu/tree/develop/examples/vpn)** - Demonstration of adding VPN via CloudFormation
* **[Traditional Infrastructure](https://github.com/stelligent/mu/tree/develop/examples/ec2-provider)** - Demonstration of using EC2 + CodeDeploy rather than ECS for running services

## Reference Implementations

Implementation | Description
---------- | ------------
[Wordpress](https://github.com/stelligent/mu-wordpress) | Demonstration of deploying PHP application with database
[Sinatra](https://github.com/stelligent/munatra)| Demonstration of deploying Sinatra application 
[Rails](https://github.com/cplee/hello-rails) | Demonstration of deploying Rails application
[ASP.NET Core 2.0](https://github.com/cplee/hello-aspdotnet) | Running .NET on ECS
[Spring Boot](https://github.com/stelligent/banana-service) | Running Spring Boot on ECS
[NGINX](https://github.com/stelligent/mu-demo) | Simple webserver on ECS 
[DynamoDB](https://github.com/stelligent/mu-ref-dynamodb) | Service that uses a private DynamoDB extension 
[SPA](https://github.com/stelligent/mu-ref-spa) | Single-page Application with CloudFront 
[EC2](https://github.com/cplee/hello-ec2) | Deploying VPC, EC2 instances, ALB, and RDS instances without configuring or deploying an application 
[Node.js](https://github.com/brentley/ecsdemo-nodejs ) | Deploying a Node.js application 
[Crystal](https://github.com/brentley/ecsdemo-crystal) | Deploying a [Crystal](https://en.wikipedia.org/wiki/Crystal_(programming_language)) application 

# Reference
Refer to the following for complete details on the configuration of `mu.yml` and the cli usage:

* **[Environments](https://github.com/stelligent/mu/wiki/Environments)** - managing VPCs, ECS clusters, container instances and ALBs
* **[Local Environment Variables](https://github.com/stelligent/mu/wiki/mu-yml-env-variables)** - using local environment variables with `mu.yml`

* **[Services](https://github.com/stelligent/mu/wiki/Services)** - managing ECS service configuration
* **[Databases](https://github.com/stelligent/mu/wiki/Databases)** - managing RDS database configuration
* **[Scheduled Tasks](https://github.com/stelligent/mu/wiki/Scheduled-Tasks)** - managing tasks to be run on a schedule
* **[Pipelines](https://github.com/stelligent/mu/wiki/Pipelines)** - managing continuous delivery pipelines
* **[IAM](https://github.com/stelligent/mu/wiki/IAM)** - managing IAM roles that mu uses
* **[CLI](https://github.com/stelligent/mu/wiki/CLI-Usage)** - details about using the CLI
* **[Custom CloudFormation](https://github.com/stelligent/mu/wiki/Custom-CloudFormation)** - details about customizing the CloudFormation that is generated by mu.
* **[Service Discovery](https://github.com/stelligent/mu/wiki/Service-Discovery)** - details about configuring and using service discovery
* **[Traditional Infrastructure](https://github.com/stelligent/mu/wiki/Traditional-Infrastructure)** - details about using traditional infrastructure (EC2 instances) for running services, rather than ECS and Docker.

# Support

Need help?  Check out the [FAQ](https://github.com/stelligent/mu/wiki/FAQ) to try to find an answer to your question.  If you can't find an answer there, ask on [Gitter](https://gitter.im/stelligent/mu)!

# Contributing

Want to contribute to Mu?  Awesome!  Check out the [contributing guidelines](https://github.com/stelligent/mu/blob/develop/CONTRIBUTING.md) to get involved.
