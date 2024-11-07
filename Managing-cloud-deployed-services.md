<!-- META products: [CE, EE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Launch your instance](#launch-your-instance)
- [Managing your server with the server manager utility](#managing-your-server-with-the-server-manager-utility)
  - [Using the server manager](#using-the-server-manager)
  - [Managing the server state](#managing-the-server-state)
  - [Version update procedure](#version-update-procedure)
  - [Backup and restore procedure](#backup-and-restore-procedure)
  - [Server configuration](#server-configuration)
<!-- END doctoc -->


### Overview

This guide covers the initial launch, management, and maintenance of CloudBeaver and DBeaver Team Edition in cloud
environments, including server configuration, updates, and backups.

### Launch your instance

After launching your cloud instance, follow these steps to access the product:

1. In your browser, go to `http://<Instance_IP>/`, where `<Instance_IP>` is the public IP address of your cloud
   instance.

> **Tip:** If you're unsure how to find your instance's public IP, refer to the relevant cloud provider's documentation.

2. You’ll be redirected to the product’s initial configuration wizard, which will guide you through the setup process.

> For more detailed instructions on configuring the product, see [Administration guide](Administration).

### Managing your server with the server manager utility

**CloudBeaver** and **Team Edition** provide a server manager utility to help you manage your server. You can use it to
start, stop, update, configure, and back up the server.

For **CloudBeaver** and **Team Edition** the manager utility is available by default in cloud deployments. 

> **Tip:** If you're using Docker Compose, the manager utility needs to be installed separately.
> See [Team Edition deployment repository](https://github.com/dbeaver/team-edition-deploy/blob/main/manager/README) for
> more details.

#### Using the server manager

To see available commands and options, enter the relevant command for your product:

```bash
product help
```

> **Note:** Replace `product` with either `cloudbeaver` or `dbeaver-te`.

#### Managing the server state

To start or stop the server, use the `start` and `stop` commands:

- **Start the server**:
  ```bash
  product start
  ```

- **Stop the server**:
  ```bash
  product stop
  ```

> **Note:** Replace `product` with either `cloudbeaver` or `dbeaver-te`.

#### Version update procedure

To update your product version, follow these steps:

1. Connect to your server via SSH.
2. Check available versions:
   ```bash
   product update list
   ```
3. Choose the version you want to update.
4. Run the update command:
   ```bash
   product update %version%
   ```

> **Note:** Replace `product` with either `cloudbeaver` or `dbeaver-te`.

#### Backup and restore procedure

You can easily make backups of your cluster’s state, which includes service volumes, database dumps, and internal
certificates.

- **Create a backup**:
  ```bash
  product createBackup
  ```

  Additional options:
    - `--include-certs`: Includes internal certificates in the backup (disabled by default for security).
    - `--skip-db-service`: Skips the database dump if you are using an external database.

- **Restore from backup**:
  ```bash
  product restoreBackup
  ```

  Ensure your cluster is running before restoring from backup.

> **Note:** Replace `product` with either `cloudbeaver` or `dbeaver-te`.

#### Server configuration

You can change the configuration of the server through the server manager. To update the `.env` file, run the following
command:

```bash
product configure
```

Once you've made changes, press <kbd>Ctrl+S</kbd> to save and <kbd>Ctrl+X</kbd> to exit the editor.

> **Note:** Replace `product` with either `cloudbeaver` or `dbeaver-te`.