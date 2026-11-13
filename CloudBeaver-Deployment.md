<!-- frontmatter client=Web description="Learn more about CloudBeaver deployment options. On-premise: Docker Compose or Kubernetes. Cloud deployment: AWS, ECS, Google Cloud or Azure." -->
<!-- META products: [CE, EE, AWS] -->
<!-- START doctoc -->
#### Table of contents
- [CloudBeaver AWS deployment options](#cloudbeaver-aws-deployment-options)
- [Community deployment options](#community-deployment-options)
<!-- END doctoc -->


CloudBeaver is a client-server application that requires server deployment. You can deploy it on a single host or in the
cloud, depending on your needs.

<!-- PRO versions: [EE] start -->
<!--

## Enterprise deployment options

CloudBeaver can be deployed in various environments. Choose the option that works best for your needs:

### On-premises deployment

- [Docker Compose](CloudBeaver-Enterprise-deployment-from-docker-compose) - the simplest way to deploy and run the
  server on a single host.
- [Kubernetes](https://github.com/dbeaver/cloudbeaver-deploy/tree/main/k8s) - ideal for those using Docker
  orchestration for managing clusters.

## Cloud deployment

CloudBeaver supports deployment on major cloud platforms:

### Amazon Web Services

- [AMI](CloudBeaver-Enterprise-deployment-in-AWS) - deploy using Amazon Machine Image.
- [ECS](https://github.com/dbeaver/cloudbeaver-deploy/tree/main/AWS/ecs-fargate) - create and deploy a
  scalable ECS cluster for containerized applications.
- [EKS](https://github.com/dbeaver/cloudbeaver-deploy/tree/main/AWS/aws-eks) - deploy CloudBeaver EE on an existing EKS
  cluster.

### Google Cloud

- [Google Cloud image](CloudBeaver-Enterprise-deployment-in-Google-Cloud)

### Azure

- [Azure image](CloudBeaver-Enterprise-deployment-in-Microsoft-Azure)

### Oracle Cloud

- [Oracle Marketplace](CloudBeaver-Enterprise-deployment-on-Oracle-Marketplace)


-->
<!-- PRO versions: [EE] end -->
## CloudBeaver AWS deployment options

- [AWS Marketplace](CloudBeaver-AWS-deployment-on-the-AWS-Marketplace) - use the AWS Marketplace.

<!-- PRO versions: [CE] start -->
## Community deployment options

CloudBeaver Community Edition can be deployed on various platforms and environments:

- [Docker image](https://github.com/dbeaver/cloudbeaver/wiki/CloudBeaver-Community-deployment-from-docker-image)
- [AWS Marketplace](https://github.com/dbeaver/cloudbeaver/wiki/CloudBeaver-Community-deployment-on-the-AWS-Marketplace)
- [Google Cloud](https://github.com/dbeaver/cloudbeaver/wiki/CloudBeaver-Community-deployment-in-Google-Cloud)
- [Microsoft Azure](https://github.com/dbeaver/cloudbeaver/wiki/CloudBeaver-Community-deployment-in-Microsoft-Azure)
<!-- PRO versions: [CE] end -->