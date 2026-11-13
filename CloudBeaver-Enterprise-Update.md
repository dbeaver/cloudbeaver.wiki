<!-- frontmatter client=Web description="Upgrade CloudBeaver Enterprise Edition with Docker. Pull the latest version and restart your container to update the server." -->
<!-- META products: [EE] -->
<!-- START doctoc -->
#### Table of contents
- [Update steps](#update-steps)
<!-- END doctoc -->


Keep your CloudBeaver Enterprise server up to date to access the latest features, improvements, and security patches.

This guide applies only to Docker deployments.

> **Tip**: For detailed instructions, see
> the [Docker CLI Documentation](https://docs.docker.com/reference/cli/docker/)
> and [Docker Compose Documentation](https://docs.docker.com/reference/cli/docker/compose/).

## Update steps

> **Important**: Back up the server database, workspace, and related deployment data before updating. Changing only the
> image or version tag against upgraded data isn't a supported rollback. To return to a previous version, restore a
> matching pre-update backup before starting that server version. For information on preparing the backup and restoring
> it, see [Back up and restore the server](Server-Backup-and-Rollback).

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