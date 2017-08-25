# Amazon Athena as Code

A set of Custom Resources that enables Amazon Athena support for CloudFormation

[![Build Status](https://travis-ci.org/vitalibo/amazon-athena-as-code.svg?branch=master)](https://travis-ci.org/vitalibo/amazon-athena-as-code)

### Topics

- [Setting Up](#setting-up) <br>
- [Resource Types](#resource-types) <br>
  - [Custom::AthenaDatabase](database)
  - [Custom::AthenaTable](table)
  - [Custom::AthenaNamedQuery](namedQuery)
- [Sample](#sample)

### Setting Up

This setup is fully based on [AWS CloudFormation](https://aws.amazon.com/ru/cloudformation/) templates.
Folder `infrastructure` contains all necessary templates and scripts for Create/Update Amazon Athena as Code service, see below:

- `user.json` - This AWS CloudFormation template Create/Update deployment user and execution role of Amazon Athena as Code service.
- `stack.json` - This AWS CloudFormation template Create/Update infrastructure of Amazon Athena as Code service.
- `update-user.sh` and `update-stack.sh` - Bash scripts to Create/Update user and infrastructure in accordance.
- `stage/sample.json` - The JSON file which contains sample of environment configuration.

#### Prerequisites

- You need an [AWS Account](http://aws.amazon.com/).
- Ensure you have installed [Git](https://git-scm.com/), [JDK 8](http://www.oracle.com/technetwork/pt/java/javase/downloads/jdk8-downloads-2133151.html),
  [Maven](https://maven.apache.org/), [AWS Cli](https://aws.amazon.com/ru/cli/) and [Jq](https://stedolan.github.io/jq/).
- Clone [Amazon Athena as Code](https://github.com/vitalibo/amazon-athena-as-code) GitHub repository.
- Based on `stage/sample.json` create own environment configuration, for example `stage/dev.json` with yours properties.

#### Create

In order to deploy you need create user stack, which create IAM User and Lambda execution Role with permission restriction on resources.
For this please execute following command:

```
./update-user.sh stage/sample.json
```

All changes set must be reviewed and approved by super admin in [AWS CloudFormation Console](https://console.aws.amazon.com/cloudformation). 
After successfully create stack in `Outputs` section you will see `AccessKey` and `SecretKey`. Please use this credentials for the next step creating service infrastructure.

```
./update-stack.sh stage/sample.json
```

This script copy compiled lambdas in deployment S3 bucket and Create/Update necessary resources. 

#### Update

So that to update stack, please follow steps above.

#### Delete

Simply delete the stack from your [AWS CloudFormation Console](https://console.aws.amazon.com/cloudformation).

### Resource Types

This section contains reference information for AWS resources that are supported by Amazon Athena as Code service.

#### Topics

- [Custom::AthenaDatabase](database)
- [Custom::AthenaTable](table)
- [Custom::AthenaNamedQuery](namedQuery)


### Sample

As sample of usage Amazon Athena as Code, used source from Big Data blog post [Analyzing Data in S3 using Amazon Athena](https://aws.amazon.com/ru/blogs/big-data/analyzing-data-in-s3-using-amazon-athena/).
