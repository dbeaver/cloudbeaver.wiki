<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Enterprise deployment options](#enterprise-deployment-options)
  - [On-premise deployment](#on-premise-deployment)
- [Cloud deployment](#cloud-deployment)
  - [Amazon Web Services](#amazon-web-services)
  - [Google Cloud](#google-cloud)
  - [Azure](#azure)
- [AWS deployment options](#aws-deployment-options)
- [Community deployment options](#community-deployment-options)
<!-- END doctoc -->


### Overview

CloudBeaver is a client-server application that requires server deployment. You can deploy it on a single host or in the
cloud, depending on your needs.

<!-- PRO versions: [EE] start -->
### Enterprise deployment options

CloudBeaver can be deployed in various environments. Choose the option that works best for your needs:

#### On-premise deployment

- [Docker Compose](CloudBeaver-Enterprise-deployment-from-docker-compose) - the simplest way to deploy and run the
  server on a single host.
- [Kubernetes](https://github.com/dbeaver/cloudbeaver-deploy/tree/main/k8s) - ideal for those using Docker
  orchestration for managing clusters.

### Cloud deployment

CloudBeaver supports deployment on major cloud platforms:

#### Amazon Web Services

- [AMI](CloudBeaver-Enterprise-deployment-in-AWS) - deploy using Amazon Machine Image.
- [ECS](https://github.com/dbeaver/cloudbeaver-deploy/tree/main/AWS/ecs-fargate) - create and deploy a
  scalable ECS cluster for containerized applications.

#### Google Cloud

- [Google Cloud image](CloudBeaver-Enterprise-deployment-in-Google-Cloud)

#### Azure

- [Azure image](CloudBeaver-Enterprise-deployment-in-Microsoft-Azure)

<!-- PRO versions: [EE] end -->
<!-- PRO versions: [AWS] start -->
### AWS deployment options

- [AMI](CloudBeaver-AWS-Edition-deployment-in-AWS) - deploy using Amazon Machine Image.
- [AWS Marketplace](CloudBeaver-AWS-deployment-on-the-AWS-Marketplace) - use the AWS Marketplace.

<!-- PRO versions: [AWS] end -->
### Community deployment options

CloudBeaver Community Edition can be deployed on various platforms and environments:

- [Docker image](https://github.com/dbeaver/cloudbeaver/wiki/CloudBeaver-Community-deployment-from-docker-image)
- [AWS Marketplace](https://github.com/dbeaver/cloudbeaver/wiki/CloudBeaver-Community-deployment-on-the-AWS-Marketplace)
- [Google Cloud](https://github.com/dbeaver/cloudbeaver/wiki/CloudBeaver-Community-deployment-in-Google-Cloud)
- [Microsoft Azure](https://github.com/dbeaver/cloudbeaver/wiki/CloudBeaver-Community-deployment-in-Microsoft-Azure)