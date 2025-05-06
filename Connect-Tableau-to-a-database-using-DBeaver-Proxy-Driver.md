<!-- META products: [EE, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise) and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Prerequisites](#prerequisites)
- [Steps](#steps)
<!-- END doctoc -->

To connect [Tableau](https://www.tableau.com/) to a database via the [DBeaver Proxy Driver](DBeaver-Proxy-driver),
follow these steps:

#### Prerequisites

Before you start, ensure you have:

- A Tableau account.
- Tableau Desktop installed.
- DBeaver Proxy Driver enabled on your CloudBeaver server.
- An API access token generated. See [Token generation](Generate-API-access-token) for details.

#### Steps

1. In Tableau’s main menu, go to **To a Server -> More**.
2. In the window that opens, select **Other Databases (JDBC)**.

    ![](images/drivers_management/tableau-connection.png)

3. Enter the [JDBC URL](DBeaver-Proxy-driver#jdbc-url), choose the database **dialect**, and enter your database **username and password**.
   **Example JDBC URL:**  
   ```
   jdbc:dbeaver-upd:your-domain.com:443:Shared:postgres-jdbc-194f450b17f-63a1de2f34b44deb
   ```
4. To use the API access token, create a `.properties` file and add the following line:
   ```
   dbeaver.token=value
   ```
5. Place the `.properties` file and all Proxy Driver `.jar` files in the `Tableau/Drivers` folder.

    > **Note**: For more details on using JDBC drivers in Tableau,
    see [Tableau JDBC documentation](https://help.tableau.com/current/pro/desktop/en-us/examples_otherdatabases_jdbc.htm).

6. Click **Sign In** to establish the connection.