<!-- META products: [TE] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [On-premise deployment](#on-premise-deployment)
- [Cloud deployment](#cloud-deployment)
  - [Amazon Web Services](#amazon-web-services)
  - [Google Cloud](#google-cloud)
  - [Azure](#azure)
<!-- END doctoc -->


### Overview

Team Edition is a client-server application that requires server deployment. You can deploy it on a single
host or in the cloud.

### On-premise deployment

Deploy Team Edition in your private network:

- [Docker Compose](Team-Edition-deployment-with-Docker-Compose) - the simplest way to deploy and run the server on a single host.
- [Kubernetes](https://github.com/dbeaver/team-edition-deploy/blob/main/k8s) - ideal for those using Docker
  orchestration for managing clusters.

### Cloud deployment

Team Edition supports deployment on major cloud platforms:

#### Amazon Web Services

- [AMI](Team-Edition-deployment-with-AWS-AMI) - deploy using Amazon Machine Image.
- [ECS](https://github.com/dbeaver/team-edition-deploy/blob/devel/AWS/ecs-fargate) - create and deploy a
  scalable ECS cluster for containerized applications.
- [EKS](https://github.com/dbeaver/team-edition-deploy/blob/devel/AWS/aws-eks) - deploy with Elastic
  Kubernetes Service.

#### Google Cloud

- [Image](Team-Edition-deployment-with-GCP-Image) - use a Google Cloud image.
- [GKE](https://github.com/dbeaver/team-edition-deploy/blob/devel/GCP/gke) - deploy with Google Kubernetes
  Engine.

#### Azure

- [Image](Team-Edition-deployment-with-Azure-Image) - deploy using an Azure image.
- [AKS](https://github.com/dbeaver/team-edition-deploy/blob/devel/Azure/aks) - deploy with Azure Kubernetes
  Service.