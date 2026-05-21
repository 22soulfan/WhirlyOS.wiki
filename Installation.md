# Installation of WhirlyOS

So if you have a pre-built ISO of WhirlyOS, you can install that to either a virtual machine or install on bare metal.

## How to install 

## Linux:

- A linux distro (any linux distro work)
- BalenaEtcher or DD command

## Windows:

- Windows 10/11 (or any version. Make sure they are compatible)
- Rufus, BalenaEtcher, or Win32Imager

## MacOS:

- macOS 10.15 or newer
- BalenaEtcher

## To install WhirlyOS on Windows:

> [!WARNING]
> Install at your own risk, as improper installation may result in warranty void. The owner of this operating system is not responsible for any damage done to the computer. Make sure in case of emergency to do a clean install of the original operating system.

If you use dual boot, you have to shrink your drive and create a partition with it. Be careful as you may break your device. The creator and WhirlyOS are not responsible for any damage.

On Windows:

1. Download your bootable usb creator from its official website.
2. Download WhirlyOS official iso disk image from the repository releases
3. Open the bootable usb creator
4. On Rufus: select your USB drive, select ISO disk image, and click Start. On Etcher: Select your USB drive, select ISO disk image, and click Flash.
5. After writing WhirlyOS to USB, restart your computer.
6. Enter Boot Manager (e.g. Del, F10, F12)
7. If Secure Boot is enabled, you may need to disable it. Otherwise, you will have a security violation.
8. Follow the onscreen instructions to setup WhirlyOS.

On Linux:

> You can use Etcher or dd, but it is recommended to use Etcher, because dd is advanced.

1. Download Etcher from its official website and install it.
2. Install WhirlyOS disk image
3. Follow steps 3 to 4 in the Windows section.
4. Follow steps 5 to 8.

To write WhirlyOS using the dd command, type this:

```bash

sudo dd if=path/to/your/whirlyOS.iso of=/dev/sdx bs=4M status=progress conv=fsync

```

> Note: The disk image name may vary. Also, be careful as your flash drive might be sda or something. Type lsblk to check.

## On Virtualbox:

If you don't want to break your own computer, you can create a virtual machine of WhirlyOS as a test bench. Make sure you use the sufficient amout of memory that is enough for both the virtual machine and the host system to use.

Here's how to do it:

1. If you have Virtualbox preinstalled, just skip this step. But if you don't have it, here's how to do it
   - **On Windows**: Head to the Virtualbox website, and download the latest version of Virtualbox; afterwards, follow the instructions to install.
   - **On Linux**: You might have to download a package or go to the terminal to install.
2. Click New, then fill the info for the WhirlyOS virtual machine, then use the ISO of WhirlyOS if you have it already or download it to use.
3. Allocate the memory to the correct amount to prevent hiccups.
4. You can allocate the storage to any amount but not below the WhirlyOS system requirements.
5. After creating the VM, follow the instructions to setup.
   

---