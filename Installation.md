## Installing SphereOS
It is not recommended to use real hardware, so this tutorial will show how to install it in a virtual machine.
### Step 1. Install VMware
First, you will need to install either version of VMware:
- [VMware Player (free)](https://www.vmware.com/products/workstation-player.html)
- [VMware Workstation (paid)](https://www.vmware.com/products/workstation-pro.html)
### Step 2. Download files
Download the [ISO file](https://github.com/Jspa2/SphereOS/releases/download/latest/SphereOS.iso) from the [releases page](https://github.com/Jspa2/SphereOS/releases/latest).

Also, download the [disk image.](https://github.com/CosmosOS/Cosmos/blob/master/Build/VMWare/Workstation/Filesystem.vmdk?raw=true)
### Step 3. Set up the Virtual Machine
Stay with the default options unless it says otherwise in the instructions.
- Create a new virtual machine **(Ctrl+N)**
- If using VMware Workstation, select Typical (Recommended)
- Select **SphereOS.iso** when it asks you to choose an operating system

Once you've created your VM, head to its settings. **(Edit virtual machine settings)**

Remove the existing hard drive, as SphereOS can't use it. Then, add a new Hard Disk, and choose the disk image you downloaded, **Filesystem.vmdk**.

Change the memory of the VM. If you are using the GUI, the recommended value is 2 GB. Otherwise, the recommended value is 128 MB. See [Hardware Requirements.](https://github.com/Jspa2/SphereOS/wiki/Hardware-Requirements)

### Step 4. Start SphereOS!
Power on the virtual machine and get going! 

If you are using the console, the default username is **admin**, and the password is **password**.