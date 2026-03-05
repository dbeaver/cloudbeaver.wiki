<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Open the Log Viewer](#open-the-log-viewer)
- [View log details](#view-log-details)
- [Disable log viewer for users](#disable-log-viewer-for-users)
<!-- END doctoc -->


CloudBeaver supports viewing and analyzing user logs through the built-in **Log Viewer** tool. You can use it
to quickly identify issues and get detailed error information.

## Open the Log Viewer

1. Go to the **Tools** menu on the top [toolbar](CloudBeaver-overview#toolbar).
2. Select **Log Viewer**.

## View log details

Logs appear with timestamps and brief descriptions. To get detailed info on a specific error:

1. Click the error link in the log.
2. View the detailed information in the panel displayed on the right.

![](images/logs/log_viewer.png)

> **Tip**: You can customize the default logging settings for your server. For information on configuring logs,
> see [Product settings parameters](Product-configuration-parameters#log-viewer).

## Disable log viewer for users

To prevent users from viewing logs:

1. Open **Settings -> Administration -> Settings**.
2. Under **Tools**, select **Disable log viewer**.
3. Save your changes.

> When this option is enabled, the **Log viewer** tab is hidden for all users, including administrators.  
> Administrators can still access logs through other ways - on the server, in audit logs, or in the [Query Manager database](How-to-access-query-history-database).