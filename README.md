# AzureActiveDirectoryLabActive Directory Lab in Microsoft Azure
Overview

This lab shows how to create a Windows Active Directory environment using Microsoft Azure. You will build a domain with two domain controllers to simulate a real business setup.

This lab is useful if your personal computer cannot run virtual machines. Everything runs in the cloud, and you connect using Remote Desktop (RDP).

After completing this lab, you can continue practicing by creating users, resetting passwords, managing permissions, and learning more about Active Directory features.

Requirements

Microsoft Azure account

Remote Desktop Connection

Lab Instructions
Step 1: Create a Resource Group

Log in to the Azure portal.

Select Resource Groups.

Click Create.

Name the resource group ADLAB.

Create the resource group.

Step 2: Create a Virtual Network

Create a new Virtual Network.

Name it OnSite.

Edit the default subnet and set the address range to:
10.0.1.0/24

Disable all security options.

Review and create the virtual network.

Step 3: Create Domain Controller 1 (DC1)

Go to Virtual Machines and click Create.

Use the ADLAB resource group.

Name the VM DC1.

Create an availability set named ADLAB.

Choose Windows Server 2019.

Select a VM size with 2 CPUs and 8 GB RAM.

Create a username and password.

Set the OS disk to Standard HDD.

Attach a 10 GB disk.

Confirm the network is OnSite.

Allow RDP (3389).

Disable boot diagnostics.

Create the VM.

Step 4: Set Up DC1

Connect to DC1 using Remote Desktop.

Format the F: drive.

Open Server Manager.

Install Active Directory Domain Services.

Promote the server to a domain controller.

Create a new domain named myazurelab.com.

Use the F: drive for AD files.

Restart the server.

Step 5: Create Domain Controller 2 (DC2)

Create a second VM named DC2.

Use the same resource group and availability set.

Attach a 10 GB disk.

Use the same network settings as DC1.

Deploy the VM.

Step 6: Set DNS on DC1

Set DC1’s IP address to Static.

Copy the IP address.

Open the OnSite virtual network.

Set DC1 as the DNS server.

Restart DC1 and DC2.

Step 7: Join DC2 to the Domain

Connect to DC2 using Remote Desktop.

Format the F: drive.

Join DC2 to the domain myazurelab.com.

Use DC1 credentials.

Restart DC2.

Install Active Directory Domain Services.

Promote DC2 as a domain controller.

Replicate from DC1.

Step 8: Set DNS on DC2

Set DC2’s IP address to Static.

Copy the IP address.

Add DC2 as a second DNS server in the virtual network.

Restart both servers.

Step 9: Add Subnets to Active Directory

Copy the subnet from the virtual network.

On DC1, open Active Directory Sites and Services.

Add the subnet and assign it to the OnSite site.

Step 10: Test Domain Replication

On DC1, create a test user.

Log in to DC2.

Confirm the test user appears.

Lab Finished

You now have a working Active Directory lab with two domain controllers running in Azure. This setup is ready for further practice and testing.

If you want, I can:

Make it even shorter

Add commands and screenshots

Create a portfolio summary for GitHub or LinkedIn
