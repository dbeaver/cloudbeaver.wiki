<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS] -->
<!-- START doctoc -->
#### Table of contents
- [Back up the database](#back-up-the-database)
- [Back up the workspace](#back-up-the-workspace)
- [Restore the database](#restore-the-database)
- [Restore the workspace](#restore-the-workspace)
<!-- END doctoc -->


This article covers the CloudBeaver workspace and the `cloudbeaver` PostgreSQL database. The workspace is stored in the
`/opt/cloudbeaver/workspace` directory, which is typically mounted to a folder on the host machine
(`/var/cloudbeaver/workspace` or `/var/cloudbeaver-ee/workspace`).

A complete server recovery may also require PostgreSQL roles and memberships, deployment configuration, certificates,
keys, proxy data, and other active mounts.

<!-- PRO versions: [EE] -->
> For the complete recovery workflow, see [Server backup and restore](Server-Backup-and-Rollback).

### Back up the database

> **Important**: A complete recovery set requires a consistent database and workspace state. Stop CloudBeaver, the
> proxy, jobs, integrations, and all other writers. Keep PostgreSQL running only while creating the logical dump, then
> stop PostgreSQL before finalizing the recovery set. Before creating either artifact, select a new, empty host backup
> directory for this recovery point. Don't reuse artifacts from an earlier recovery set.

1. Identify the configured PostgreSQL database and its owner. The CloudBeaver database is named `cloudbeaver` by
   default.
2. Create a logical backup of the `cloudbeaver` database before stopping PostgreSQL.

    > This workflow uses a logical dump to restore the individual application database into a fresh PostgreSQL cluster.
    > Physical backups capture the entire cluster. For information on these backup methods, see the PostgreSQL documentation
    > on [SQL dumps](https://www.postgresql.org/docs/current/backup-dump.html) and
    > [file system backups](https://www.postgresql.org/docs/current/backup-file.html).

3. Preserve PostgreSQL roles and memberships separately as part of a complete recovery set.
4. Store the database backup in the current recovery-point directory, and verify that the artifact is readable.

> For more details on an internal database, see [Server Database](Server-Database).

### Back up the workspace

1. Identify whether `/opt/cloudbeaver/workspace` maps to a host path or a named volume.
2. Stop CloudBeaver and all other writers. Stop PostgreSQL after the logical backup completes.
3. Archive the workspace from a read-only source. Preserve file ownership, permissions, and symbolic links.
4. Store the archive with the database backup in the current recovery-point directory, and verify that it is readable.

> For information on backing up and restoring Docker volumes, see
> [Back up, restore, or migrate data volumes](https://docs.docker.com/engine/storage/volumes/#back-up-restore-or-migrate-data-volumes).

If you're using CloudBeaver AWS, transfer the recovery-point artifacts from the EC2 instance to protected storage
outside the instance. Verify the transferred artifacts before relying on them for recovery.

### Restore the database

> **Important**: Restore the database and workspace into fresh, isolated targets. Keep the application stopped, and
> don't import the dump into the active production database or combine it with old PostgreSQL data files.

1. Prepare a fresh, isolated PostgreSQL target, and keep CloudBeaver stopped.
2. Restore roles and memberships first.
3. Restore the database with its recorded name and owner.
4. Verify that the database is ready, then authenticate with the database account configured for CloudBeaver.

### Restore the workspace

To restore the workspace data safely:

1. Prepare a fresh workspace target that isn't attached to a running CloudBeaver service.
2. Restore the workspace archive before CloudBeaver attaches to the target. Preserve ownership, permissions, and
   symbolic links.
3. Update the CloudBeaver service mapping to mount the fresh target at `/opt/cloudbeaver/workspace`.
4. Start CloudBeaver, and verify the service and restored workspace.

Don't extract the archive into active workspace storage while CloudBeaver is running.

<!-- PRO versions: [CE] start -->
<!--

## Troubleshooting

### Automatic PostgreSQL backup fails during upgrade

If you're upgrading CloudBeaver CE and using PostgreSQL as the management database, the container may fail to start
after the upgrade. The log will show that `pg_dump` was called but failed, and the schema migration was rolled back.

This happens because CloudBeaver automatically runs `pg_dump` before applying management database schema changes, but
the Community Edition image doesn't include the PostgreSQL client packages required to run it. Depending on the
environment, you may see one of these errors:

```
Cannot run program "pg_dump": error=2, No such file or directory
```

```
Can't locate PgCommon.pm in @INC
```

You have two options:

- **Include PostgreSQL client tools** - build a custom image based on the CE image that includes the PostgreSQL client
  tools required for automatic backup.

> **Important**: Disable automatic backup only after you establish a tested manual backup process. Create, verify, and
> retain a complete backup before every upgrade.

- **Disable automatic backup** - disable automatic database backup in the server configuration, and back up the database
  manually before every upgrade. For the manual process, see [Back up the database](#back-up-the-database) and
  [Server Database](Server-Database).

-->
<!-- PRO versions: [CE] end -->