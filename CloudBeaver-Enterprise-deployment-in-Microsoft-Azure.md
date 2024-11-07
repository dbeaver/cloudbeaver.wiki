<!-- META products: [EE] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Deployment](#deployment)
  - [Select the CloudBeaver Enterprise image](#select-the-cloudbeaver-enterprise-image)
  - [Configure the virtual machine](#configure-the-virtual-machine)
  - [Start with CloudBeaver server setup](#start-with-cloudbeaver-server-setup)
<!-- END doctoc -->


### Overview

This guide explains how to deploy CloudBeaver Enterprise on Microsoft Azure using the Azure Portal.

### Prerequisites

Before you begin, ensure you have a **Microsoft Azure account** for accessing Azure services.

> **Tip:** If you don’t have an Azure account, sign up on
> the [Azure signup page](https://azure.microsoft.com/en-us/free/).

### Deployment

#### Select the CloudBeaver Enterprise image

1. Log in to the [Azure Portal](https://portal.azure.com/) and search for **Community images** in the search bar.
2. In the search bar on the left side under **Community images**, enter `cloudbeaver-ee`. Select the image for your
   region from the list and click **Create VM**.

#### Configure the virtual machine

1. **Project details**:
   - **Subscription**: Choose your Azure subscription.
   - **Resource group**: Create a new group or select an existing one.
   
2. **Instance details**:
   - **Virtual machine name**: Set a unique name for the VM.
   - **Size**: Choose a VM with at least 2 vCPUs and 4 GiB RAM.

3. **Administrator account**:
   - **Username**: Set to `ubuntu`.
   - **SSH public key source**: Generate a new key pair or use an existing one.

4. **Inbound port rules**:
   - **Select inbound ports**: Enable ports **SSH (22), HTTP (80), and HTTPS (443)**.

5. Double-check your configuration and click **Review + Create** to finalize.

#### Start with CloudBeaver server setup

1. After the virtual machine is created, retrieve its public IP address:
    - In the **Azure Portal**, go to **Virtual Machines**.
    - Select your virtual machine.
    - In the **Overview** section, find the **Public IP address**.
2. Use this public IP address to start configuring and accessing the CloudBeaver interface.

3. In your browser, go to `http://public-IP>/`, where `<public-IP>` is the public IP address of your Azure instance.

4. You’ll be redirected to CloudBeaver’s initial configuration wizard to complete the setup.

> **Tip:** For guidance on locating your instance's public IP address,
> see [Azure: Find IP Address of a VM](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/virtual-network-public-ip-address).