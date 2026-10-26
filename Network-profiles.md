<!-- frontmatter client=Web -->
<!-- META products: [EE, AWS, TE] -->
> **Note**: This feature is available in [Enterprise](CloudBeaver-Enterprise), [AWS](AWS-Overview), and [GCP](CloudBeaver-GCP) editions only.
<!-- version 26.2 -->
<!-- START doctoc -->
#### Table of contents
- [Manage local profiles](#manage-local-profiles)
  - [Create a profile](#create-a-profile)
  - [Manage existing profiles](#manage-existing-profiles)
- [Manage global profiles](#manage-global-profiles)
- [Apply a profile to a connection](#apply-a-profile-to-a-connection)
<!-- END doctoc -->

Network profiles keep your connection SSH settings in one place, so you can reuse them across connections instead of
setting them up on each one.

There are two types of profiles:

- **Global** - available for both shared and private connections. Managed by administrators in
  **Administration -> Connections**.
- **Local** - available only in the same connection project (Shared or Private). Learn more about [projects](Create-Connection#manage-access-permissions).

    > **Note**: A local profile created for private connections is available only for private connections. A local profile created for
    > shared connections is available only for shared connections.

## Manage local profiles

Manage your local profiles on the project's **Profiles** page:

1. In the connections, right-click the project and select **Project Info**.
2. Go to the **Profiles** tab.

You can also open the profiles list from the connection form. Select **Edit profiles**. If you select a private
project, the private profiles open. If you select a shared project, the shared profiles open.

![](images/network/network-profiles/project-profiles-tab.png#generic-only)
<!--![](images/network/network-profiles/project-profiles-team-edition-tab.png#team-edition-only)-->

### Create a profile

1. On the **Profiles** page, click **Create new profile**.
2. Enter a name for the profile.
3. Configure the [SSH](SSH-Configuration) settings.
4. Save the profile.

> Alternatively, open the project's context menu in **Connections** tree, then select **Create -> New profile**.
> The form opens for the selected project. The profile is private in a private project and shared in a shared project.
> 
> ![](images/network/network-profiles/new-profile.png)

### Manage existing profiles

![](images/network/network-profiles/edit-project-profile.png)

- To edit a profile, select it, update the SSH settings, and save the profile.
- To clone a profile, select it, open the profile actions, select **Clone**, rename the copy, adjust its SSH settings,
  and save the profile.
- To delete a profile, select it, click **Delete selected profiles**, and confirm the deletion.

  > **Important**: Connections using a deleted profile may need to be reconfigured to work properly.

## Manage global profiles

Global profiles are available in every project and can only be managed by administrators.

1. Go to **Settings -> Administration -> Connections**.
2. Open the **Global Profiles** tab.

From here you can create, clone, and delete global profiles the same way as local ones.

## Apply a profile to a connection

1. Start [creating a connection](Create-Connection).
2. In the connection form, click **No network profile**.
3. Select a profile from the dropdown list.

![](images/network/network-profiles/connection-network-profile-selector.png)

The list shows global and local profiles together. Global profiles are marked with a **Global profile** icon
(![](images/icons/global-profile-icon.png)).