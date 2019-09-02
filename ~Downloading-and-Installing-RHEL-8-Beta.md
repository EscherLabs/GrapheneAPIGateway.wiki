# Pre-Installation Setup of RHEL 8 Beta

At this time we suggest that you install Graphene on the Red Hat Enterprise Linux 8 (beta release) operating system (commonly referred to as "RHEL 8 Beta").  There are several reasons for this:
* it supports the necessary versions of PHP and associated libraries required for Graphene
* it is readily available for download
* it is free (of monetary cost) -- _Note that the BETA release is free, but the Commercial release is not_
* it is a "mainstream" Linux distribution, similar to many other popular distributions

(In the future we hope to provide documentation for setting up and running Graphene on other Linux distributions, but for now we will focus on RHEL 8 Beta.)

## Getting the Software
The software is available for download from Red Hat through their "Red Hat Developers Subscription" program.  Here is the link:
[https://developers.redhat.com/rhel8/getrhel8/](https://developers.redhat.com/rhel8/getrhel8/)

Note very well that the Beta version is available for **development purposes only** -- commercial / production use will require that you use the commercial version, not the Beta version.  Fortunately, the instructions for RHEL 8 Beta should apply to the RHEL 8 commercial version.

To get the software, visit the webpage at the link above.

**If you do not already have a Red Hat Developer Subscription, you will need to get one.**  There should be a link for this purpose on the webpage.  The subscription is free of cost, but is required, both to download and to register RHEL 8 Beta after installation.

Select one of the two options for download, based on the computer that you plan to run RHEL 8 Beta on.  Both versions require a 64-bit architecture; you need to choose based on processor type -- Intel architecture (x86_64) or RISC (ARM 64) architecture.  Click on the appropriate download link to begin downloading an ISO image of the software.

The resulting ISO can be burned onto media for a physical install, or presented as a file for a VirtualBox install.

## Installing RHEL 8 Beta

Red Hat has already provided fairly good documentation for how to install RHEL 8 Beta on their site for installation on a physical computer ("bare metal") and on a VirtualBox virtual machine.  Here are the links:
* [RHEL 8 Bare Metal Quick Install](https://developers.redhat.com/rhel8/install-rhel8)
* [RHEL 8 VirtualBox Quick Install](https://developers.redhat.com/rhel8/install-rhel8-vbox)

Note well that the recommended type of base installation **Workstation**.  Other required software to support server functions can be added after the initial install.

Here is another useful link, describing how to do what RedHat considers a "standard" installation, though this is for the non-beta, licensed version of RHEL 8:
[PERFORMING A STANDARD RHEL INSTALLATION](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html-single/performing_a_standard_rhel_installation/index)


### Configuration during installation
The Red Hat instructions in the links above will allow you to set up a generic "plain vanilla" version of the software that should be adequate to get you started for development purposes.  For either a physical or VirtualBox installation, the suggested configuration options during installation are essentially the same.  Additional software packages can be added post-install.

These are the key configuration steps, per the recommendations.  All of these are done on the "Installation Summary" page: 
1. select the "Software Selection" icon to open the dialog page.  On that page, select "Workstation" from the Base Environment list, and select "Container Management", "Development Tools", and "Graphical Administration Tools" from the Add-Ons list.
2. select the "Installation Destination" icon to open the dialog page.  Make choices appropriate to your local conditions.
3. select the "KDUMP" icon to open the dialog page.  On that page, "Disable kdump to save memory" (obviously this is a recommendation, not a requirement)
4. select the "Network & Host Name" icon to open the dialog page.  Configure the network appropriately for your local conditions.  Be sure to ENABLE the network connection (disabled by default -- click on the slider switch so that it shows "ON").
5. After these steps, you may select "Begin Installation".  After the installation begins you will be moved to the "Configuration" page.
6. On the Configuration page select the "Root Password' icon to open the dialog page.  Set the root password.
7. On the Configuration page select the "User Creation" icon to open the dialog page.  Create a non-root (administrative) user, being sure to make that user an administrator by clicking on the select box.

After the installation has finished, you will need to reboot -- remember to remove the installation media (physical or virtual).  On initial boot you will need to accept the license agreement:
* During initial boot, you will probably see an "Initial Setup" page with a "License Information" icon on it.  If you have not yet accepted the license agreement, that icon will be commented with "License not accepted".  Click on the icon.
* You should be directed to a "License Information page with the actual License Agreement text and an "I accept" checkbox.  If you accept the terms of the License Agreement, click on the checkbox to mark it and then click on the "Done" button.
* Click on the "Finish Configuration" button to finish the initial boot process.

If you were not offered the option to register your software during this initial boot procedure, you can do so with a command-line tool after the system is running.


## System Registration
Red Hat offers its software on a subscription model.  This is why you need a "Red Hat Developer Subscription" to download RHEL 8 Beta.  You will also need to use developer subscription to register your new installation.  Only a registered installation can download updates or additional software from Red Hat.

You must register your new installation over the network, and will need to have administrator privileges on the new installation.  You use a command line tool named "subscription-manager" to actually do the registration.  Using the subscription-manager requires root privileges.

In a terminal window, using sudo (or as the root user), and where "your-username" and "your-password" are your Redhat Developer username and password, type the command: 
``
 sudo subscription-manager register --username your-username --password your-password
``
If all goes well you should see a success message, including something like "The system has been registered with ID..." and the registered system name (basically the hostname of your computer).

After having successfully registered, you will have to "attach" your developer subscription to the newly registered system (the "auto" action is the default):
``
  sudo subscription-manager attach --auto
``
If all goes well with this step, you should see a success message including something like "Status: Subscribed" within it.

At this point you should be able to update your system, using the dnf or yum command.
***



