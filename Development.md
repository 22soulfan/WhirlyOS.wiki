# Developing WhirlyOS

If you want to create your own WhirlyOS, it can be hard. But with the help of Custom Ubuntu ISO Creator, you can easliy customize and use the build scripts in the chroot environment.

Let's start!

## Building the ISO or Image and turning a Linux distro into WhirlyOS

> **Note for building WhirlyOS**: We have only four build scripts for GNOME, XFCE, Openbox, and Pantheon. Please use only Linux distro isos that show either GNOME, XFCE, Openbox, or Pantheon desktop environments. Also, make sure your base ISO is based on either Debian or ubuntu, as we don't have an Arch or Alpine build script.
    
To build your own WhirlyOS ISO, you need the following tools:

- A Linux distribution (choose those based on Ubuntu or Debian) or Windows Subsystem for Linux and WSLg (if on Windows 10/11)
- Cubic (Custom Ubuntu ISO Creator)
- Any Linux ISO (use the latest version for security)

You can turn a Linux distro into WhirlyOS as well!

To build WhirlyOS:

For Windows:

1. Make sure you have WSL2 installed. If not, hold Windows Key + R, type "optionalfeatures", and it will redirect to the Optional Features program. Find Windows Subsystem for Linux and Virtual Machine Platform and select them all. Click OK then wait. You might have to restart your computer after. (Make sure you have WSLg.)
2. After restart, login and go to Microsoft Store. Find a Linux distro (Ubuntu or Debian) and install. You can setup this distro on WSL.
3. Now after you setup, go to your browser and download Cubic. You can follow its instructions in its GitHub repository: https://github.com/PJ-Singh-001/Cubic.
4. You also have to download a Linux ISO as well so you can use it to customize.
5. Open Cubic and then follow the instructions. Point the program to the location where you download the Linux ISO.
6. Fill the information needed (you can customize whatever you want.) When you click Next after filling everything, you will be be redirected to the terminal as root.
7. On the terminal, type this command to install Git so you can clone the WhirlyOS repository:
``` bash
apt install git -y
```
Then type this command:
``` bash
git clone "github.com/22soulfan/WhirlyOS.git"
```
8. Point the terminal to the clone repository by typing this:
``` bash
cd WhirlyOS/
```
9. To run the build script you want to use, you need to make it executable. Say you have an ISO which uses GNOME, and you want to turn it to WhirlyOS. To do so, type this:
``` bash
chmod +x build-gnome.sh
```
10. Then you just type this command to start the build:
``` bash
sudo ./build-gnome.sh
```
11. After everything has been done, click Next to exit the terminal and proceed to the compression settings.
12. It is recommended to select lz4, gzip, and zstd.
13. After the instructions, you now have a WhirlyOS based on any Linux distro!

For Linux, you can follow the same instructions which are in steps 3-13.

> **Note:** You can build AstraShell, but instead of a Debian disk image, use only an ElementaryOS disk image as it works better with Pantheon. Just follow steps 3-13 with an ElementaryOS ISO.
