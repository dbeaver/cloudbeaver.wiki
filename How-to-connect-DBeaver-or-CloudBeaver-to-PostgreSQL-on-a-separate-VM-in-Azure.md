<!-- frontmatter client=Web -->
<!-- META products: [CE, EE] -->
<!-- START doctoc -->
#### Table of contents
- [Connect your VM with CloudBeaver to PostgreSQL](#connect-your-vm-with-cloudbeaver-to-postgresql)
  - [Configure a peering for your networks](#configure-a-peering-for-your-networks)
  - [Run CloudBeaver on the Linux VM and connect it to PostgreSQL](#run-cloudbeaver-on-the-linux-vm-and-connect-it-to-postgresql)
    - [Step 1. Running CloudBeaver](#step-1.-running-cloudbeaver)
    - [Step 2. Configure your network to access CloudBeaver](#step-2.-configure-your-network-to-access-cloudbeaver)
    - [Step 3. Configure CloudBeaver and connect to PostgreSQL](#step-3.-configure-cloudbeaver-and-connect-to-postgresql)
  - [Connect DBeaver from Win VM to PostgreSQL](#connect-dbeaver-from-win-vm-to-postgresql)
<!-- END doctoc -->

## Connect your VM with CloudBeaver to PostgreSQL

### Configure a peering for your networks

1. Log in to your account in [Microsoft Azure](https://azure.microsoft.com/) and go to `Virtual networks`.

    ![Alt text](images/cloud_deployment/connect_vm_to_db_in_azure/image.png)

2. Select the network that you created during the VM startup process.

    ![Alt text](images/cloud_deployment/connect_vm_to_db_in_azure/image-1.png)

3. Select `Overview` -> `Capabilities` -> `Peerings` and click `Add peering`.

    ![Alt text](images/cloud_deployment/connect_vm_to_db_in_azure/image-2.png)

4. The `Add peering` window will be opened.

   - In the `Peering link name` field add the name for the new peering.

   - In the `Virtual network` field select the network where your database is located (`SQL-vpc` in this case).

    ![Alt text](images/cloud_deployment/connect_vm_to_db_in_azure/image-3.png)

5. Click `Create`. The peering is configured.

### Run CloudBeaver on the Linux VM and connect it to PostgreSQL

#### Step 1. Running CloudBeaver

1. Connect to your Linux VM via SSH:

    `ssh -i ~/.ssh/<your_pub_key> <username>@<your_ip>`
    
    ![Alt text](images/cloud_deployment/connect_vm_to_db_in_azure/image-4.png)

2. Check that your Linux VM has access to your SQL DB private IP.

   - Copy the private IP address of your database in `Virtual machines` -> `Your SQL DB` -> `Properties` -> `Networking`.

    ![Alt text](images/cloud_deployment/connect_vm_to_db_in_azure/image-5.png)

    - Ping this IP in the terminal:

    ![Alt text](images/cloud_deployment/connect_vm_to_db_in_azure/image-6.png)

    If everything was done correctly in the previous steps, you will get the result as in the screenshot above. All that remains is to connect our CloudBeaver server to your database.

3. Install Docker if it is not installed. Check this [documentation](https://docs.docker.com/engine/install/) for details.

4. Run CloudBeaver with this command:

    `docker run -d --name cloudbeaver-ee --rm -ti -p 8978:8978 -v /var/cloudbeaver/workspace:/opt/cloudbeaver/workspace dbeaver/cloudbeaver-ee:latest`

    ![Alt text](images/cloud_deployment/connect_vm_to_db_in_azure/image-7.png)

You can learn more about CloudBeaver deployment in our [documentation](CloudBeaver-Deployment).

#### Step 2. Configure your network to access CloudBeaver

You need to make small changes to the network configuration so that you can access CloudBeaver UI.

1. Go to `Virtual machines` -> `Networking` -> `Inbound port rules` -> `Add inbound port rule`

    ![Alt text](images/cloud_deployment/connect_vm_to_db_in_azure/image-8.png)

2. Add access to port `8080`. For security reasons, we recommend specifying your IP or the IP of your proxy in the resource to avoid third-party access.

    ![Alt text](images/cloud_deployment/connect_vm_to_db_in_azure/image-9.png)

3. Open in browser `http://<your_vm_ip>:8080`

That's all done! You are in the CloudBeaver interface.

#### Step 3. Configure CloudBeaver and connect to PostgreSQL

1. Enter your license key and configure your server.

    ![Alt text](images/cloud_deployment/connect_vm_to_db_in_azure/image-10.png)

2. Go to `Connection Templates`, click `Add`, and type your database name  (PostgreSQL for example).

3. In the `Host` field enter the IP address of your database you received earlier and indicate the authorization data for your database.

    ![Alt text](images/cloud_deployment/connect_vm_to_db_in_azure/image-11.png)

4. Click `TEST` to check that your configuration works.

    ![Alt text](images/cloud_deployment/connect_vm_to_db_in_azure/image-12.png)

5. Perfect! Now click `CREATE` in the top right. Connection to your database is added to CloudBeaver.

    ![Alt text](images/cloud_deployment/connect_vm_to_db_in_azure/image-13.png)

### Connect DBeaver from Win VM to PostgreSQL

1. Connect to your Windows VM by using RDP.

2. Check that your Linux VM has access to your SQL DB private IP.

    - Copy the private IP address of your database in `Virtual machines` -> `Your SQL DB` -> `Properties` -> `Networking`.

    ![Alt text](images/cloud_deployment/connect_vm_to_db_in_azure/image-14.png)

    - Ping this IP in the terminal:

    ![Alt text](images/cloud_deployment/connect_vm_to_db_in_azure/image-15.png)

    If everything was done correctly in the previous steps, you will get the result as in the screenshot above. All that remains is to connect our DBeaver to your database.

3. Add your license when starting the application.

4. Create a new connection and choose your database (for example, PostgreSQL).

    ![Alt text](images/cloud_deployment/connect_vm_to_db_in_azure/image-16.png)

5. In the `Host` field, specify the Private IP address of your database and fill in other fields.

    ![Alt text](images/cloud_deployment/connect_vm_to_db_in_azure/image-17.png)

Perfect! Your connection is ready.

![Alt text](images/cloud_deployment/connect_vm_to_db_in_azure/image-18.png)