<!-- frontmatter client=Web description="Upgrade CloudBeaver AWS Edition with Docker Compose. Connect to your EC2 instance, pull the latest image, and restart the container." -->
<!-- META products: [AWS] -->
<!-- START doctoc -->
#### Table of contents
- [Update steps](#update-steps)
<!-- END doctoc -->


Keep your CloudBeaver AWS Edition server up to date to access the latest features, improvements, and security patches.

> **Tip**: For detailed instructions, see
> the [Docker CLI Documentation](https://docs.docker.com/reference/cli/docker/), [Docker Compose Documentation](https://docs.docker.com/reference/cli/docker/compose/),
> and [Connect to your EC2 instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-to-linux-instance.html).

## Update steps

> **Warning**: Always [back up your workspace](CloudBeaver-Workspace-Backup) before updating. Downgrades are not
> supported.

To update CloudBeaver on your AWS EC2 instance:

1. Connect to your EC2 instance via SSH:
    
    ```sh
    ssh -i your-key.pem ec2-user@your-instance-ip
    ```

2. Navigate to the deployment directory:
    
    ```sh
    cd /path/to/cloudbeaver-deploy
    ```

3. Update the value of `CLOUDBEAVER_VERSION_TAG` in your `.env` file to the desired version. If using the `latest` tag,
   skip this step.
4. Pull the latest changes for `cloudbeaver-deploy` to get updated configuration files:
    
    ```sh
    git pull
    ```

5. Pull new Docker images:
    
    ```sh
    docker-compose pull
    ```

6. Restart the cluster:

    ```sh
    docker-compose up -d
    ```