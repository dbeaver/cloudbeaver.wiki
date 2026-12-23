<!-- frontmatter client=Web -->
<!-- META products: [CE] -->
<!-- START doctoc -->
#### Table of contents
- [Prepare the driver definition](#prepare-the-driver-definition)
  - [Add a driver definition in DBeaver](#add-a-driver-definition-in-dbeaver)
  - [Add a driver definition in the DBeaver UI](#add-a-driver-definition-in-the-dbeaver-ui)
  - [Configure the driver libraries](#configure-the-driver-libraries)
  - [Test the driver in DBeaver](#test-the-driver-in-dbeaver)
- [Add the driver to CloudBeaver](#add-the-driver-to-cloudbeaver)
  - [Add the Maven artifact](#add-the-maven-artifact)
  - [Include the driver in the server configuration](#include-the-driver-in-the-server-configuration)
- [Build and deploy the customized distribution](#build-and-deploy-the-customized-distribution)
<!-- END doctoc -->


In CloudBeaver Community Edition, adding a database driver is a build-time customization. You configure the driver in the
source code, build a customized CloudBeaver distribution, and deploy that distribution or package it into a Docker image.

> This article uses the PostgreSQL driver as an example. The same workflow applies to other drivers.

The paths in this article are relative to the CloudBeaver source repository unless stated otherwise. They are not paths to
editable configuration files in a published Docker image.

This procedure requires access to the build environment and deployment.

> For administration through the web interface, including creating custom drivers and managing their libraries,
> see [Driver Management](Drivers-Management), available in the listed PRO editions.

## Prepare the driver definition

CloudBeaver Community Edition reuses driver definitions from [DBeaver](https://github.com/dbeaver/dbeaver) plugins. Add the
driver definition to a DBeaver plugin before you configure it in CloudBeaver.

If a driver definition already exists in DBeaver, check the following details before you continue:

- The definition is available in DBeaver Community Edition.
- The definition is not a PRO-related placeholder.
- The provider ID and driver definition ID are correct.
- The definition includes the bundled-library entry required by this packaging approach.
- The provider plugin is included in the CloudBeaver build.

### Add a driver definition in DBeaver

Open the relevant DBeaver plugin's `plugin.xml` file and search for `<driver`. For example:

```xml
<datasource
    id="postgresql"
    label="PostgreSQL">
    <drivers managable="true">
        <driver
            id="postgres-jdbc"
            label="PostgreSQL"
            class="org.postgresql.Driver">
            <file type="jar"
                path="maven:/org.postgresql:postgresql:RELEASE[42.7.15]"
                bundle="!drivers.postgresql"/>
            <file type="jar"
                path="drivers/postgresql"
                bundle="drivers.postgresql"/>
        </driver>
    </drivers>
</datasource>
```

The CloudBeaver enabled-driver ID uses this syntax:

```text
<provider-id>:<driver-definition-id>
```

Find both parts in the DBeaver plugin:

- Find the provider ID in the `id` attribute of the `<datasource>` element.
- Find the driver definition ID in the `id` attribute of the `<driver>` element.
- Join the values with `:`.

> **Example**: The full driver ID is `postgresql:postgres-jdbc`. Use the provider ID from the actual
> driver definition. Do not infer it from the database name or assume it is `generic`.

For most non-standard drivers, add a new driver definition to the Generic plugin (`org.jkiss.dbeaver.ext.generic`) because
it uses the plain JDBC API.

### Add a driver definition in the DBeaver UI

You can add a driver configuration manually in `plugin.xml` or generate it in the DBeaver user interface.

> For information on adding custom driver configurations, see [Database Drivers](https://github.com/dbeaver/dbeaver/wiki/Database-drivers).

Copy the generated definition from `drivers.xml` into the appropriate `plugin.xml` file.

### Configure the driver libraries

CloudBeaver Community Edition must have all driver JAR files available in the directory set as `driversLocation` in the
[Server configuration](Server-configuration). By default, this directory is `drivers` in the CloudBeaver deployment root.

For CloudBeaver Community Edition, third-party `JAR` files must be available from a public Maven repository. Maven Central is
preferred. This entry refers to an external Maven artifact:

```xml
<file type="jar" path="maven:/org.postgresql:postgresql:RELEASE[42.7.15]" bundle="!drivers.postgresql"/>
```

The bundled-library entry identifies the directory that CloudBeaver packages with the server:

```xml
<file type="jar" path="drivers/postgresql" bundle="drivers.postgresql"/>
```

Keep the bundled-library entry when you use this packaging approach.

### Test the driver in DBeaver

After you add the driver to `plugin.xml`, test it in DBeaver:

1. Build the DBeaver desktop application with `mvn clean package` from the repository root.
2. Run the DBeaver executable from the generated `product/standalone/target/products/.../dbeaver` directory.
3. Open the new connection wizard, select the driver, configure the connection, and select **Test Connection**.

You can keep the changes in your local DBeaver repository or fork. In that case, update the CloudBeaver build script to use
your DBeaver repository as its platform source.

## Add the driver to CloudBeaver

Configure the driver in CloudBeaver separately because the CloudBeaver build includes only selected DBeaver drivers.

### Add the Maven artifact

The CloudBeaver server build downloads third-party `JAR` files from Maven Central by default.

1. Open the [server/drivers](https://github.com/dbeaver/cloudbeaver/tree/devel/server/drivers) directory.
2. Create a subfolder for the bundled driver libraries. For example, use `postgresql`.
3. Add a `pom.xml` file to the new directory. Use an existing driver directory as a template:

   ```xml
   <project xmlns="http://maven.apache.org/POM/4.0.0"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
       <modelVersion>4.0.0</modelVersion>
       <artifactId>drivers.postgresql</artifactId>
       <version>1.0.0</version>
       <parent>
           <groupId>io.cloudbeaver</groupId>
           <artifactId>drivers</artifactId>
           <version>1.0.0</version>
           <relativePath>../</relativePath>
       </parent>
       <properties>
           <deps.output.dir>postgresql</deps.output.dir>
       </properties>
       <dependencies>
           <dependency>
               <groupId>org.postgresql</groupId>
               <artifactId>postgresql</artifactId>
               <version>42.7.15</version>
           </dependency>
       </dependencies>
   </project>
   ```

4. Add the library directory name to the `<modules>` section of the main
   [server/drivers/pom.xml](https://github.com/dbeaver/cloudbeaver/blob/devel/server/drivers/pom.xml).

### Include the driver in the server configuration

Open [server/bundles/io.cloudbeaver.resources.drivers.base/plugin.xml](https://github.com/dbeaver/cloudbeaver/blob/devel/server/bundles/io.cloudbeaver.resources.drivers.base/plugin.xml)
and add the following entries:

```xml
<resource name="drivers/postgresql"/>
<bundle id="drivers.postgresql" label="PostgreSQL drivers"/>
<driver id="postgresql:postgres-jdbc"/>
```

Add the resource to the resource references, the bundle to the bundle list, and the driver to the enabled drivers list.
The resource name and bundle ID must match the library directory and bundle you configured. The enabled-driver ID must match
the provider and driver definition IDs from DBeaver.

## Build and deploy the customized distribution

1. Build the distribution from the CloudBeaver repository root:

   ```bash
   cd deploy
   ./build.sh
   ```

   The build creates the distribution in `deploy/cloudbeaver`. It includes the server, configuration, and `drivers`
   directory.

   > For more information, see [Build and deploy](Build-and-deploy).

2. Run the distribution locally:

   ```bash
   cd cloudbeaver
   ./run-cloudbeaver-server.sh
   ```

3. Package the distribution into a Docker image by copying `deploy/cloudbeaver` into the image and using
   `run-cloudbeaver-server.sh` as the container command. Mount the `drivers` directory when you need to replace bundled
   libraries without rebuilding the image.

4. [Connect to the database](Create-Connection) with the new driver and check the server log for warnings or errors.