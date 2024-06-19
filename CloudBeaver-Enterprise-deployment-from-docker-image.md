<!-- META products: [AWS] -->
<!-- START doctoc -->
#### Table of contents
- [Deploy with a single docker container](#deploy-with-a-single-docker-container)
  - [Requirements](#requirements)
  - [Installation](#installation)
  - [Running](#running)
  - [Daemon mode](#daemon-mode)
- [Deploy with docker-compose](#deploy-with-docker-compose)
<!-- END doctoc -->


CloudBeaver Enterprise is a web application that requires server deployment.

You only need a Linux, macOS, or Windows machine with Docker.

## Deploy with a single docker container

### Requirements
* [Install Docker](https://docs.docker.com/engine/install/) 20.10 or higher
* amd64 or arm64 system.

### Installation 

To install the latest version of CloudBeaver, use the following script:

```sh
docker pull dbeaver/cloudbeaver-ee:latest
```

### Running 

To run CloudBeaver Enterprise in the terminal:
```
docker run --name cloudbeaver-ee --rm -ti -p 8080:8978 -v /var/cloudbeaver/workspace:/opt/cloudbeaver/workspace dbeaver/cloudbeaver-ee:latest
```

Then switch to the browser and open http://localhost:8080/

### Daemon mode

Add the following parameters:
```
-d --restart unless-stopped 
```

## Deploy with docker-compose

Instructions on how to deploy via Docker-compose with configuration examples can be found here: https://github.com/dbeaver/cloudbeaver-deploy