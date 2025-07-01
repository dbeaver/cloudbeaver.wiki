<!-- frontmatter client=Web -->
<!-- META products: [EE] -->
> **Note**: This deployment method is available in the [Enterprise](CloudBeaver-Enterprise) edition only.
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
  - [Deploying with host networking](#deploying-with-host-networking)
- [Installation on Ubuntu](#installation-on-ubuntu)
  - [Required tools setup](#required-tools-setup)
  - [Configuring and starting CloudBeaver Enterprise](#configuring-and-starting-cloudbeaver-enterprise)
- [Installation on macOS](#installation-on-macos)
  - [Required tools setup](#required-tools-setup)
  - [Configuring and starting CloudBeaver Enterprise](#configuring-and-starting-cloudbeaver-enterprise)
- [Installation on Windows](#installation-on-windows)
  - [Required tools setup](#required-tools-setup)
  - [Configuring and starting CloudBeaver Enterprise](#configuring-and-starting-cloudbeaver-enterprise)
- [Update CloudBeaver Enterprise](#update-cloudbeaver-enterprise)
- [Environment file configuration](#environment-file-configuration)
- [Docker Compose variables](#docker-compose-variables)
- [CloudBeaver configuration variables](#cloudbeaver-configuration-variables)
<!-- END doctoc -->

### Overview

CloudBeaver Enterprise can be easily deployed using Docker Compose. This guide provides step-by-step instructions for
setting up CloudBeaver Enterprise on Ubuntu, macOS, and Windows.

> For advanced configurations, such as system requirements, ssl configuration, or podman requirements, refer to
> the [Advanced settings guide](https://github.com/dbeaver/cloudbeaver-deploy).

> **Note**: CloudBeaver Enterprise's Docker Compose setup includes a pre-configured web service.

#### Deploying with host networking

By default, CloudBeaver Enterprise runs using `docker-compose.yml`, which uses Docker's bridge network. If you need
containers to run directly on the host network (for example, to bind CloudBeaver to a specific network
interface), use `docker-compose-host.yml`.

### Installation on Ubuntu

#### Required tools setup

- Ensure Docker and Docker Compose are installed by following
  the [Docker installation guide for Linux](https://docs.docker.com/desktop/install/linux/).
- Install [Docker Compose](https://docs.docker.com/compose/install/) if it’s not already installed.
- Install [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) if it’s not already installed.

#### Configuring and starting CloudBeaver Enterprise

1. Clone the deployment repository:
   ```bash
   git clone https://github.com/dbeaver/cloudbeaver-deploy
   ```

2. Navigate to the CloudBeaver deploy directory:
   ```bash
   cd cloudbeaver-deploy
   ```

3. Set up the `.env` file as described [here](#environment-file-configuration).

    > **Important:** You **must** change the default password in the `.env` file before starting the cluster.

4. Start the cluster:
   ```bash
   docker compose up -d
   ```

5. Access CloudBeaver Enterprise at `http://<server-ip>`.

    > **Tip**: Replace `<server-ip>` with your server’s actual IP address. You can configure the domain during the initial
    > setup. For more details, see [Domain Manager](Domain-Manager).

### Installation on macOS

#### Required tools setup

- Install Docker Desktop for macOS from [Docker website](https://docs.docker.com/desktop/install/mac-install/). Make
  sure Docker Desktop is running before proceeding.
- Install Docker Compose if it’s not bundled with Docker Desktop:

  ```bash
  brew install docker-compose
  ```
- Install Git if it’s not already installed:

  ```bash
  brew install git
  ```
- Verify the installation:
  ```bash
  docker --version
  docker-compose --version
  git --version
  ```

#### Configuring and starting CloudBeaver Enterprise

1. Clone the deployment repository:

    ```bash
    git clone https://github.com/dbeaver/cloudbeaver-deploy
    ```

2. Navigate to the CloudBeaver deploy directory:

    ```bash
    cd cloudbeaver-deploy
    ```

3. Set up the `.env` file as described [here](#environment-file-configuration).

    > **Important:** You **must** change the default password in the `.env` file before starting the cluster.

4. Start the cluster:

    ```bash
    docker-compose up -d
    ```

5. Access CloudBeaver Enterprise at `http://<server-ip>`.

    > **Tip**: Replace `<server-ip>` with your server’s actual IP address. You can configure the domain during the initial
    > setup. For more details, see [Domain Manager](Domain-Manager).

### Installation on Windows

#### Required tools setup

- Install Docker Desktop.
- Install Git.

> **Tip**: Supported on Windows 10 and 11. Docker Desktop doesn’t work on Windows Server.

#### Configuring and starting CloudBeaver Enterprise

1. Clone the deployment repository:

     ```powershell
     git clone https://github.com/dbeaver/cloudbeaver-deploy
     ```

2. Navigate to the deployment directory:

    ```powershell
    cd cloudbeaver-deploy
    ```

3. Set up the `.env` file as described [here](#environment-file-configuration).

    > **Important:** You **must** change the default password in the `.env` file before starting the cluster.

4. Start the cluster:

    ```powershell
    docker-compose up -d
    ```

5. Access CloudBeaver Enterprise at `http://<server-ip>`.

    > **Tip**: Replace `<server-ip>` with your server’s actual IP address. You can configure the domain during the initial
    > setup. For more details, see [Domain Manager](Domain-Manager).

### Update CloudBeaver Enterprise

For detailed update instructions, see [Update version](CloudBeaver-Enterprise-Update#update-docker-compose).

### Environment file configuration

The `.env` file provides configuration settings for CloudBeaver Enterprise. Below are key variables:

### Docker Compose variables

| Variable                  | Description                                                                                                                                                                   | Default value       |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------|
| `IMAGE_SOURCE`            | Defines the primary source of the Docker image.                                                                                                                               | `dbeaver`           |
| `PODMAN_IMAGE_SOURCE`     | Sets the Podman image source.                                                                                                                                                 | `docker.io/dbeaver` |
| `COMPOSE_PROJECT_NAME`    | Defines the project name for Docker Compose.                                                                                                                                  | `dbeaver`           |
| `CLOUDBEAVER_VERSION_TAG` | Specifies the CloudBeaver version to use. See [Docker tags](CloudBeaver-release-cycles#docker-tags).                                                                       | `24.3.0`            |
| `REPLICA_COUNT_EE`        | Specifies the number of replicas for Enterprise Edition. See [Docker Service Scale Documentation](https://docs.docker.com/engine/reference/commandline/service_scale/).       | `1`                 |
| `PROXY_TYPE`              | Specifies the proxy server to use. Supported values: `nginx`, `haproxy`. For more details on configuring proxy server, see the [Proxy configuration](Proxy-Configuration). | `nginx`           |

### CloudBeaver configuration variables

| Variable                                            | Description                                                                                                                                                                                                                                                         | Default value                                                                            |
|-----------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| `CLOUDBEAVER_WEB_SERVER_PORT`                       | Configures the web server port for CloudBeaver.                                                                                                                                                                                                                     | `8978`                                                                                   |
| `CLOUDBEAVER_DB_DRIVER`                             | Sets the database driver. See [Server database](Server-Database) for details.                                                                                                                                                                                    | `postgres-jdbc`                                                                          |
| `CLOUDBEAVER_DB_URL`                                | Provides the database connection URL.                                                                                                                                                                                                                               | `jdbc:postgresql://postgres:5432/cloudbeaver`                                            |
| `CLOUDBEAVER_DB_USER`                               | Sets the username for database authentication.                                                                                                                                                                                                                      | `postgres`                                                                               |
| `CLOUDBEAVER_DB_PASSWORD`                           | Sets the password for database authentication.                                                                                                                                                                                                                      | You **must** change the default password in the `.env` file before starting the cluster. |
| `CLOUDBEAVER_DB_SCHEMA`                             | Defines the schema used in the CloudBeaver database.                                                                                                                                                                                                                | `cb`                                                                                     |
| `CLOUDBEAVER_QM_DB_DRIVER`                          | Specifies the database driver for the Query Management (QM) system.                                                                                                                                                                                                 | `${CLOUDBEAVER_DB_DRIVER}`                                                               |
| `CLOUDBEAVER_QM_DB_URL`                             | Defines the connection URL for the QM database.                                                                                                                                                                                                                     | `${CLOUDBEAVER_DB_URL}`                                                                  |
| `CLOUDBEAVER_QM_DB_USER`                            | Sets the username for connecting to the QM database.                                                                                                                                                                                                                | `${CLOUDBEAVER_DB_USER}`                                                                 |
| `CLOUDBEAVER_QM_DB_PASSWORD`                        | Sets the password for authenticating the QM database connection.                                                                                                                                                                                                    | `${CLOUDBEAVER_DB_PASSWORD}`                                                             |
| `CLOUDBEAVER_QM_DB_SCHEMA`                          | Defines the schema used in the QM database.                                                                                                                                                                                                                         | `qm`                                                                                     |
| `CLOUDBEAVER_DMSVC_URL`                             | Sets the URL of the Domain Manager service.                                                                                                                                                                                                                         |                                                                                          |
| `CLOUDBEAVER_RESTRICT_EXTERNAL_SERVICES_INVOCATION` | Blocks outbound calls to the License Manager.                                                                                                                                                                                                                       | `true`                                                                                   |
| `CLOUDBEAVER_QM_SAVE_TO_FILE_FOLDER`                | Sets the folder where Query Manager saves query records as files. To use a custom folder, set this variable and create the folder manually. Make sure that `Save records to a file` is enabled in the [Query Manager](Local-Preferences#query-manager) settings. | `/opt/workspace/.metadata`                                                               |
| `DBEAVER_LICENSE_CUSTOM_PATH`                       | Sets the full path to the license file. This allows installing a license without using the UI. For more details, see [License management](License-Management#install-license-using-environment-variable).                                                        |                                                                                          |

> For more details on Server configuration, see [Server configuration](Server-configuration).