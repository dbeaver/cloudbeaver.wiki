<!-- frontmatter client=Web description="Upgrade CloudBeaver Enterprise Edition with Docker. Pull the latest version and restart your container to update the server." -->
<!-- META products: [EE] -->
<!-- START doctoc -->
#### Table of contents
- [Update steps](#update-steps)
<!-- END doctoc -->


Keep your CloudBeaver Enterprise server up to date to access the latest features, improvements, and security patches.

> **Tip**: For detailed instructions, see
> the [Docker CLI Documentation](https://docs.docker.com/reference/cli/docker/)
> and [Docker Compose Documentation](https://docs.docker.com/reference/cli/docker/compose/).

## Update steps

> **Warning:** Always [backup your workspace](CloudBeaver-Workspace-Backup) before updating. Downgrades are not
> supported.

To update a cluster, managed with Docker Compose:

1. Update the value of `CLOUDBEAVER_VERSION_TAG` in your `.env` file to the desired version. If using the `latest` tag,
   skip this step.

2. Pull the latest changes for `cloudbeaver-deploy` to get updated configuration files:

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