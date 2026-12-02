<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [How to check driver version](#how-to-check-driver-version)
- [How to update driver version](#how-to-update-driver-version)
- [How to get logs](#how-to-get-logs)
  - [In the UI](#in-the-ui)
  - [In Docker](#in-docker)
  - [In Kubernetes](#in-kubernetes)
  - [In CloudBeaver AWS](#in-cloudbeaver-aws)
- [Why application-level access restrictions are not implemented](#why-application-level-access-restrictions-are-not-implemented)
- [UI freeze or SSO stuck](#ui-freeze-or-sso-stuck)
- [UI doesn’t load or render correctly](#ui-doesn’t-load-or-render-correctly)
<!-- END doctoc -->


## How to check driver version

The easiest way to check your driver version:

1. In [Connections](Database-Navigator), right-click your connection
2. Click **Edit Connection**
3. In the window that opens, click **Test**
4. In the summary pop-up, check the **Client version**-that’s your driver

## How to update driver version

<!-- PRO versions: [EE, AWS, GCP] -->
> For Maven libraries, choose a different version from the main library's version dropdown, then select **Download and apply**.
> For detailed instructions, see [Driver Management](Drivers-Management#download-binary-files).

To update a driver version by manually uploading a JAR file:

1. As an administrator, go to **Administration -> Driver Management**
2. Open the driver
3. Go to the **Libraries** tab
4. Click **Add file** and upload the new version. You need to download the JAR file manually. Sources vary depending on
   the driver:

    - **Official vendor site**-some drivers are only available on the database vendor’s site
    - **GitHub releases**-many open-source drivers publish binaries in the **Releases** section
    - **Maven Central**-some drivers are available at [search.maven.org](https://search.maven.org)
    - **Other public repositories**-some projects host drivers on project-specific sites or custom registries

5. Delete the old file, then click **Save**
<!-- PRO versions: [CE] start -->
<!--

> **Note**: In the Community edition, you can update drivers only on the server.  
> For details, see [Driver Management](Drivers-Management#adding-a-new-driver-through-server-configuration).

-->
<!-- PRO versions: [CE] end -->

## How to get logs

To check logs for errors or connection issues, use one of the methods below.

### In the UI

Go to **Tools -> [Log Viewer](Log-Viewer)**

### In Docker

```sh
docker compose ps  # find service name
docker logs <container_name> > container.log 2>&1
```

> **Tip**: If the server won’t start after an update, run `docker compose ps -a` to list all containers, including stopped ones.

### In Kubernetes

```sh
kubectl get pods  # list all pods
kubectl logs <pod_name> > pod.log 2>&1
```

> **Tip**: 
>
> - add `-n <namespace>` if your pods run in a custom namespace
> - use `kubectl logs <pod_name> -c <container_name>` if the pod has multiple containers

### In CloudBeaver AWS

If you deployed CloudBeaver on AWS, you can access logs through the AWS Console:

1. In the [EC2 Console](https://console.aws.amazon.com/), find your instance
2. Click **Connect**
3. Use **Session Manager** or **SSH**
4. Run:

    ```sh
    docker compose ps  # find service name
    docker logs <container_name> > container.log 2>&1
    ```

    > **Tip**: When you run `docker logs >> logs.txt`, the file is saved inside the instance, in the directory where the
    command was run.

## Why application-level access restrictions are not implemented

Database permissions control which databases, schemas, tables, views, and other objects a user can see or change. They
also control which SQL statements the user can run.

Application restrictions can broadly limit actions such as editing data or structure or [executing SQL
scripts](SQL-Editor#script-execution), but they don't grant, replace, or bypass database permissions.

To restrict access to specific objects or operations, configure permissions for the database account used by the
connection.

> For information on broad application restrictions, see [Global permissions](Global-Permissions#available-permissions).

## UI freeze or SSO stuck

If the UI looks normal but never updates, or SSO/login hangs, check if WebSockets are working:

1. In your browser, open **DevTools -> Network**
2. Filter by **ws**. You should see a `ws://<your-domain>/api/ws` or `wss://<your-domain>/api/ws` request 
   with status **101 Switching Protocols**
    
    > 
    > - if you see **101** and the connection stays open -> WebSockets are working
    > - if it’s missing, shows errors like 404/502/503, or closes quickly -> the proxy or firewall may be blocking WebSockets

3. If the connection closes quickly, increase proxy or load balancer timeouts

> For details, see [WebSockets](WebSockets).

> **Note**: If WebSockets are blocked, CloudBeaver may switch to Long-Polling mode. In this case, the UI usually
> loads and works, but updates, task progress, and metadata changes may be delivered with a short delay compared to
> WebSockets.

## UI doesn’t load or render correctly

This usually happens when you’re using an unsupported or outdated browser.

If the page doesn’t load, freezes, or parts of the UI are missing, try updating your browser or opening CloudBeaver
in another supported one.

> For more information, see [Supported browsers](Frontend-technical-overview).