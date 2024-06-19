<!-- META products: [EE] -->
<!-- START doctoc -->
#### Table of contents
- [Pull new server version](#pull-new-server-version)
<!-- END doctoc -->


To upgrade the server, you need to pull a new image from Docker Hub and restart the server.

Before upgrading, ensure you have a [[backup|CloudBeaver-Workspace-Backup]]. In some cases, you won't be able to downgrade if something goes wrong.

### Pull new server version

```sh
docker pull dbeaver/cloudbeaver-ee:${version.number}
docker restart ${containerId}
```

By default, the CloudBeaver EE container has the name `cloudbeaver-ee` (for the AWS server, it is `cloudbeaver-aws`).  
If you use a non-default run configuration, run `docker ps` to see all running containers and find your container (it is `dbeaver/cloudbeaver-ee:tag`).  

To upgrade to the latest version, use `latest` as `${version.number}`. Otherwise, specify the exact version number, e.g., `23.0.0`.   