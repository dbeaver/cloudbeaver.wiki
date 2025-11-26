<!-- frontmatter client=Web description="Upgrade CloudBeaver Enterprise Edition with Docker. Pull the latest version and restart your container to update the server." -->
<!-- META products: [EE] -->
<!-- START doctoc -->
#### Table of contents
- [Update CloudBeaver Enterprise](#update-cloudbeaver-enterprise)
- [Update steps](#update-steps)
  - [Update Docker Compose](#update-docker-compose)
  - [Update Docker image](#update-docker-image)
<!-- END doctoc -->


## Update CloudBeaver Enterprise

Keep your CloudBeaver Enterprise server up to date to access the latest features, improvements, and security patches.

> **Tip**: For detailed instructions, see
> the [Docker CLI Documentation](https://docs.docker.com/reference/cli/docker/)
> and [Docker Compose Documentation](https://docs.docker.com/reference/cli/docker/compose/).

## Update steps

> **Warning:** Always [backup your workspace](CloudBeaver-Workspace-Backup) before updating. Downgrades are not
> supported.

### Update Docker Compose

To update a cluster, managed with Docker Compose:

1. Update the value of `CLOUDBEAVER_VERSION_TAG` in your `.env` file to the desired version. If using the `latest` tag,
   skip this step.

2. Pull the latest changes for `cloudbeaver-deploy` (Optional):  
   ```sh
   git pull
   ```

3. Pull new Docker images:
   ```sh
   docker-compose pull
   ```

4. Restart the cluster:
   ```sh
   docker-compose up -d
   ```

### Update Docker image

To update using a standalone Docker image:  

1. Stop and remove the existing container:  
   ```sh
   docker stop cloudbeaver-ee
   docker rm cloudbeaver-ee
   ```

2. Pull the new image:  
   ```sh
   docker pull dbeaver/cloudbeaver-ee:latest
   ```
3. Run the updated container:  
   ```sh
   docker run --name cloudbeaver-ee -d --restart unless-stopped -p 8978:8978 -v /var/cloudbeaver-ee/workspace:/opt/cloudbeaver/workspace dbeaver/cloudbeaver-ee:latest
   ```