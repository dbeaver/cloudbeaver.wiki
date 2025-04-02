<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [How to check driver version](#how-to-check-driver-version)
- [How to update driver version](#how-to-update-driver-version)
- [How to get logs](#how-to-get-logs)
<!-- END doctoc -->


### How to check driver version

The easiest way to check your driver version:

1. In [Database Navigator](Database-Navigator), right-click your connection.
2. Click **Edit Connection**.
3. In the window that opens, click **Test**.
4. In the summary pop-up, check the **Client version** — that’s your driver.

### How to update driver version

To update a driver version:

1. As an administrator, go to **Administration -> Driver Management**.
2. Open the driver.
3. Go to the **Libraries** tab.
4. Click **Add file** and upload the new version.
5. Delete the old file, then click **Save**.
> **Note**: In the Community edition, you can update drivers only on the server.  
> For details, see [Driver Management](Drivers-Management#adding-a-new-driver-through-server-configuration).

### How to get logs

To check logs for errors or connection issues navigate to **Tools -> Log Viewer**.

> For more details, see [our guide](Log-Viewer).