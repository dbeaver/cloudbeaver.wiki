<!-- frontmatter client=Web -->
<!-- META products: [EE] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Migration process](#migration-process)
  - [Step 1: Stop the CloudBeaver EE server](#step-1--stop-the-cloudbeaver-ee-server)
  - [Step 2: Copy the workspace folder](#step-2--copy-the-workspace-folder)
  - [Step 3: Start the CloudBeaver EE server](#step-3--start-the-cloudbeaver-ee-server)
<!-- END doctoc -->


### Overview

This article provides a guide on how to migrate the CloudBeaver Enterprise Edition workspace. The process
involves stopping the server, copying the workspace folder, and then restarting the server.

> **Tip**: For detailed deployment
instructions, refer to the [Docker image deployment](CloudBeaver-Enterprise-deployment-from-docker-image).

### Migration process

#### Step 1: Stop the CloudBeaver EE server

First, stop the CloudBeaver server to ensure that no data is being written to the workspace during
the migration. This can typically be done by terminating the running server instance.

#### Step 2: Copy the workspace folder

Create a copy of the workspace folder. This folder is typically located in the directory specified when the Docker
container is launched. For example, to start the container with a specific workspace directory, you might use the
command:

```shell
docker run --name cloudbeaver-ee --rm -ti -p 8978:8978 -v /var/cloudbeaver/workspace:/opt/cloudbeaver/workspace dbeaver/cloudbeaver-ee:latest
```

You will need to copy all files from the workspace. Make sure to transfer all files to the new location where you wish
to migrate your CloudBeaver workspace.

> **Tip**: For more details, see [Workspace location](Workspace-Location).  

#### Step 3: Start the CloudBeaver EE server

After relocating the workspace, restart the CloudBeaver Docker container at the new location. When launching the Docker
container, it is essential to specify the correct path to the moved workspace to ensure proper configuration. Use the
Docker run command with the updated volume path, like so:

```shell
docker run --name cloudbeaver-ee --rm -ti -p 8978:8978 -v [new-workspace-path]:/opt/cloudbeaver/workspace dbeaver/cloudbeaver-ee:latest
```

This command ensures that the CloudBeaver server operates with the workspace in its new environment, maintaining all
your configurations.