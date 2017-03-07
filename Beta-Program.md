<img src="https://github.com/stelligent/mu/wiki/img/mu.png" width="50">
Welcome to the beta program for `mu`!  The goal of this program is to receive feedback from potential users of this tool before a GA release.  We need your _brutally honest_ thoughts, suggestions, and opinions...don't hold back!

## What is "mu"?
First, let's make sure you understand the problem that `mu` is trying to solve. Amazon ECS (EC2 Container Service) provides an excellent platform for deploying microservices as containers.  The challenge however is that there is a significant learning curve for microservice developers to deploy their applications in an efficient manner.  Specifically, they must learn to use CloudFormation to orchestrate the management of ECS, ECR, EC2, ELB, VPC, and IAM resources.  Additionally, tools like CodeBuild and CodePipeline must be mastered to create a continuous delivery pipeline for their microservices.

To address these challenges, we will create a tool to simplify the declaration and administration of the AWS resources necessary to support microservices.  Similar to how the [Serverless Framework](https://serverless.com/) improved the developer experience of Lambda and API Gateway, this tool will make it easier for developers to use ECS as a microservices platform.

## What do you want from me?
We want you to evaluate `mu` and let us know your thoughts.  Here are some specific areas we could use your help:

* **Use Case** - Does `mu` fit into any applications that you own/support?  Would `mu` help you with the continuous delivery of your application?  Why or why not? 
* **Architecture** - What concerns do you see with the architectural choices that `mu` has made?  What is missing?
* **Features** - What features would you need `mu` to add for it to be valuable to you? 
* **User Experience** - What is your feedback on the way `mu` is configured?  How was the CLI experience?  What suggestions do you have to improve the user experience?

## How do I share my feedback?
We have a few options for getting us your feedback:

* Join our gitter room and share your feedback publicly: [stelligent/mu](https://gitter.im/stelligent/mu).
* Email feedback privately: [casey.lee@stelligent.com](casey.lee@stelligent.com)
* If you've identified a bug in `mu` or have a feature request, please [submit an issue](https://github.com/stelligent/mu/blob/develop/CONTRIBUTING.md#issue) to our GitHub repo: [stelligent/mu](https://github.com/stelligent/mu/issues/new).  Please also feel free to submit a [Pull Request](https://github.com/stelligent/mu/blob/develop/CONTRIBUTING.md#pr) with a proposed implementation!