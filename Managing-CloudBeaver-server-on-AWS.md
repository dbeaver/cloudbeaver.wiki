<!-- META products: [CE, AWS] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Launch your AWS instance](#launch-your-aws-instance)
- [Managing CloudBeaver with the server manager utility](#managing-cloudbeaver-with-the-server-manager-utility)
- [Using the server manager](#using-the-server-manager)
- [Managing server state](#managing-server-state)
- [Version update procedure](#version-update-procedure)
- [Backup and restore procedure](#backup-and-restore-procedure)
- [Server configuration](#server-configuration)
<!-- END doctoc -->


#### Overview

This guide explains the initial launch, management, and maintenance of CloudBeaver on AWS, including server
configuration, updates, and backups.

#### Launch your AWS instance

After launching your AWS instance, follow these steps to access CloudBeaver:

1. In your browser, go to `http://<Instance_IP>/`, where `<Instance_IP>` is the public IP address of your AWS instance.

2. You’ll be redirected to CloudBeaver’s initial configuration wizard to complete the setup.

> **Tip:** For guidance on locating your instance's public IP address,
> see [Finding the Public IP Address of Your Instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-instance-addressing.html)
> in the AWS documentation.

> For detailed configuration steps, see [CloudBeaver Administration guide](Administration).

#### Managing CloudBeaver with the server manager utility

CloudBeaver provides a built-in server manager utility in AWS deployments for starting, stopping, updating, configuring,
and backing up the server.

#### Using the server manager

To list available commands and options, enter:

```bash
cloudbeaver help
```

#### Managing server state

To start or stop the CloudBeaver server, use:

- **Start the server**:
  ```bash
  cloudbeaver start
  ```

- **Stop the server**:
  ```bash
  cloudbeaver stop
  ```

#### Version update procedure

To update CloudBeaver, follow these steps:

1. Connect to your AWS instance via SSH.
2. Check available versions:
   ```bash
   cloudbeaver update list
   ```
3. Run the update command:
   ```bash
   cloudbeaver update 24.2.0
   ```

> **Note:** Replace `24.2.0` with the desired version number.

#### Backup and restore procedure

Create backups for service volumes, database dumps, and internal certificates:

- **Create a backup**:
  ```bash
  cloudbeaver createBackup
  ```
  Options include:
    - `--include-certs`: Include certificates in the backup.
    - `--skip-db-service`: Skip database dump for external databases.

- **Restore from backup**:
  ```bash
  cloudbeaver restoreBackup
  ```

#### Server configuration

To configure the CloudBeaver server, update the `.env` file:

```bash
cloudbeaver configure
```
