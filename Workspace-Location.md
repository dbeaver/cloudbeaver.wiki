<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Access workspace](#access-workspace)
<!-- END doctoc -->


By default, CloudBeaver stores all its files (configurations, scripts, etc.) in the`/opt/cloudbeaver/` on the host machine.

| Folder      | Description                                                                     |
|-------------|---------------------------------------------------------------------------------|
| `workspace` | Workspace files for CloudBeaver.                                           |
| `drivers`   | Auto downloaded database drivers.                                               |
| `conf`      | Configuration files for CloudBeaver. [Learn more](Server-configuration) |

> **Note**: Workspace files can be stored in AWS or other cloud-based object storage and may not be present on the
> local filesystem inside the container. For configuration details, see [Workspace on AWS and S3 Storage](Workspace-on-AWS-and-S3-Storage)

## Access workspace

1. Locate the name of the running container:

   1. Open a terminal on the host machine.
   2. Run the following command to list all running containers in the Compose project:
      ```bash
      docker-compose ps
      ```

2. Identify the service name and open a shell inside the container:
   ```bash
   docker-compose exec <service_name> /bin/bash
   ```
   > Replace `<service_name>` with the actual name of the service from your `docker-compose.yml` file.

3. After entering the container, navigate to the workspace directory:
   ```bash
   cd workspace/
   ```