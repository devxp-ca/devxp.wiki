So you're curious about the DevXP platform eh? This page should give you a good idea of how to get started.

# An Example Workflow

I would like you to meet Dave. Dave is an intermediate (to be continued)...

# Terraform

This section will discuss how to use DevXP to set up your cloud services with Terraform, but for more background information about what Terraform is and why you should use it, please read the [Terraform](https://github.com/devxp-ca/devxp/wiki/Terraform) page of the wiki.

## The Goal

It is always useful to start by identifying your goal. Perhaps you are like Dave and have been tasked to set up [insert Dave's requirements] on top of your already long list of responsibilities. Perhaps you are investigating what resources are available to you through each provider and what some of the configuration parameters mean. Perhaps you want to get an understanding of how to write a complete Terraform configuration file, or maybe you were just overwhelmed by all the options that were available to you and are looking for a simpler set of configuration options that you can digest. You may have a different goal in mind, but regardless, you probably want to end up with a set of cloud services configured and deployed. If you are just here to learn, feel free to keep exploring the wiki and clicking around in the [tool manager](https://devxp.ca/toolManager/) to see what this is all about.

## Prerequisites
- [x] Determine what cloud resources you would like to configure to achieve your end goal.
- [x] Choose a [provider](https://github.com/devxp-ca/devxp/wiki/Terraform#providers), and create an account with them. Currently DevXP only supports three major providers as discussed in the linked Terraform page of the wiki.
- [x] [Download Terraform](https://www.terraform.io/downloads)
- [x] Familiarize yourself with the [core workflow](https://www.terraform.io/intro/core-workflow) commands. Run `terraform -help` to get a list of commands. The main commands are init, plan, apply, and destroy.
- [x] Configure credentials so that Terraform knows what account to deploy the resources to (and so the cloud service provider knows who to bill!). There are multiple [ways to do this](https://blog.knoldus.com/add-aws-credentials-in-terraform/) (a good initial technique is to pass them as environment variables), so long as you are careful not to let your credentials leak into your repository or any other public files.
- [x] Now you are ready to create a terraform configuration file using DevXP!
## Terraform Resource Configuration

This section describes the required configuration parameters associated with each supported resource for terraform. To learn more about the resources themselves, please visit the [supported resources](https://github.com/devxp-ca/devxp/wiki/Terraform#supported-resources) section in the Terraform page of the wiki.

- AWS
  - EC2
  - S3
  - Lambda Functions
  - Glacier Vault
  - Dynamo DB
- GCP
  - GCE
  - Google Storage Bucket
- Azure (Coming Soon!)