<!-- META products: [AWS] -->
<!-- START doctoc -->
#### Table of contents
- [Requirements](#requirements)
- [Installation](#installation)
- [Running](#running)
- [Daemon mode](#daemon-mode)
<!-- END doctoc -->


CloudBeaver AWS is a web application, that requires server deployment.

### Requirements
* [Install Docker](https://docs.docker.com/engine/install/) 20.10 or higher
* amd64 or arm64 system.

### Installation 

To install the latest version of CloudBeaver AWS use the following script:

```sh
docker pull dbeaver/cloudbeaver-aws:latest
```

### Running 

To run CloudBeaver AWS in the terminal:
```
docker run --name cloudbeaver-aws --rm -ti -p 8080:8978 -v /var/cloudbeaver/workspace:/opt/cloudbeaver/workspace dbeaver/cloudbeaver-aws:latest
```

Then switch to the browser and open http://localhost:8080/

### Daemon mode

Add the following parameters:
```
-d --restart unless-stopped 
```