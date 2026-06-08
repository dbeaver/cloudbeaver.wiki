<!-- frontmatter client=Web -->
<!-- META products: [CE, EE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Import from email](#import-from-email)
- [Import from the personal account](#import-from-the-personal-account)
- [Activate license](#activate-license)
  - [Install license during initial server configuration](#install-license-during-initial-server-configuration)
  - [Install license using environment variable](#install-license-using-environment-variable)
  - [Install license using CLI](#install-license-using-cli)
<!-- END doctoc -->


> **Important**: Licensing for [CloudBeaver AWS](AWS-Overview) is managed entirely through the AWS Marketplace.

To start using commercial versions of CloudBeaver you can:

- [buy](https://dbeaver.com/buy/) a subscription
- request a [Trial license](https://dbeaver.com/trial/) for 2 weeks
- request an [Academic license](https://dbeaver.com/academic-license/) if you are a student or a teacher

> You will receive a license text by email, and it will also be available in your personal account on our [website](https://dbeaver.com/).
> The license text contains your License ID (for example, `DB-841MRZHY-ZH54`), start date, and the license owner's name
> and company.

*For information on managing your license in the personal account, see [License management in the user portal](License-Management-in-the-User-Portal).*

## Import from email

1. Copy-paste the license key

    ![](images/license/mail.png)

    > **Note**: You need to copy-paste the full license text (not just the license ID). The license text starts with “–” and
    > ends with “==” characters.

2. [Insert the copied license key](#activate-license)

## Import from the personal account

1. [Sign in](https://dbeaver.com/signin/)

2. Open the **Licenses** tab, where you can find all your licenses

    ![](images/license/tab.png)

3. Click the license ID link. Here you can find your license status, type, maintenance period, and end support date

    ![](images/license/details.png)

4. At the bottom of the page you can find the license key required to start using CloudBeaver. There are two
   options how to copy your license key from the personal account:

    - press the **COPY TO CLIPBOARD** button, then press **OK**. The license text will be copied to the clipboard

        ![](images/license/lic-copy.png)

    - press the **DOWNLOAD LICENSE** button, then press **OK**. The `.txt` file with your license key will be downloaded
       to your download folder. The file name is License ID, e. g. `DB-841MRZHY-ZH54`.

        ![](images/license/lic-download.png)

5. [Insert the copied license key](#activate-license)

## Activate license

### Install license during initial server configuration

The license is added during [initial server configuration](Server-configuration-administration).

To install the license:

1. Open the license dialog.
2. Choose one of the import options:

    - Copy and paste the full license text (not just the ID). It starts with `–` and ends with `==`.
    - Use the file upload button to import the license from disk.

3. Click **Import** to apply the license.

![license](images/license/cloudbeaver-license-import.png#generic-only)
<!--![license](../images/te-license-import.png#team-edition-only)-->

### Install license using environment variable

You can install the license without using the UI.

> **Warning**: When you install the license using this method, it can't be changed from the UI. Any changes made in the
> UI will be ignored and overwritten by the mounted file after restart.

Set the `DBEAVER_LICENSE_CUSTOM_PATH` environment variable to the full path of the license file (including the file
name). The license file must be available **inside the container** (for example, mounted with a volume).

For more information on setting environment variables, see [CloudBeaver configuration variables](CloudBeaver-Enterprise-deployment-from-docker-compose#cloudbeaver-configuration-variables).

### Install license using CLI

You can also install the license from the command line using the built-in CLI tool (`cbvr.sh`).

> **Tip**: use this method when the UI isn’t available, for example, in automated setups, AWS instances, or headless
> servers.

Run the following command inside the service container:

```bash
docker compose exec <service_name> ./cbvr.sh import-license \
  -input-file /opt/cloudbeaver/<your_custom_directory>/CB-471MUZET-ZKLX.txt
```

This command installs the license file into the current workspace.
The path must point to a file that exists **inside the container**.

> **Note**: the `cbvr.sh import-license` command doesn’t require an API token and can be run before the server is
> fully initialized.