# Requirements and initial setup
In order to install Linux on the PS4, a lot of things are needed. You may have to buy some gear to make this work.
## Requirements
In a nutshell, you'll need:
- A PS4 (duh)
	- The console *must* have HEN (GoldHEN, ps4hen), modding is *not* covered by the guide
	- Extra mouse and keyboard
	- A USB hub to connect all the peripherals is recommended
- A computer
- An internet connection
- One or more USB drives (depends on installation method)
	- If you want to install to an external drive, you can use a USB pendrive or HDD
	- It's recommended to have a SATA SSD and a SATA to USB adapter. UAS is used on Aeolia and Belize. On Baikal, USB 3 drives run without UAS for now.
- Ability to read and follow instructions
	- You'll know this if you've read the [Key Information](/information) page.
- Patience
	- Installing Linux on the PS4 (or just, in general...) *can* take a while.
## Storage devices to install to
Before we talk about anything, you must now choose a method of installation.
You will need a device to store Linux, obviously.
### Internal HDD
- Veeery slow on the stock HDD, needs free space;

### External HDD/SSD
Some ways to install it externally:
1. External USB HDD or USB SSD. Use a USB 3.x capable disk and cable for the best performance;
2. External SATA-USB or NVMe-USB adapter (if using a SATA/NVMe drive);
3. You can use a pendrive, nobody's stopping you... But it's gonna be painful.

## PS4 system
Some configuration is necessary on the PS4's side before we load Linux.

<!-- @include: /_includes/min-firm-ver.md -->

### Things to note down
Note down what you see in "Settings -> System Information":
- System software version
- Southbridge
- Your GoldHEN or ps4hen version

<img src="/screenshots/system-info.png" width="75%">

### HEN
> [!WARNING]
> You mustn't use GoldHEN v2.4b18.8 as it doesn't boot!
> Always update to the latest version of [GoldHEN](https://ko-fi.com/s/407bb9c94a)!

You need a system that is already jailbroken and has a homebrew enabler (such as GoldHEN or ps4hen) running.

In order to input text on your PS4, you can't use the PS4 built in keyboard, as that is not available on Linux. You must have a keyboard and mouse combo ready to use with your PS4.

#### Payload server settings
Remember to check the GoldHEN "Server" settings (or ps4hen's equivalent if you're using that) so that these are enabled:
- Enable FTP server
- Enable BinLoader server

<img src="/screenshots/payload-server-conf.png" width="75%">

These are required to be able to move files and load Linux later into the guide.

### Settings
These need to be taken as a precaution, not as a necessity, as nowadays they aren't actually needed anymore.
However, as some issues may arise on certain consoles, you should still go and tweak these settings.

#### PSVR
Disconnect your PSVR before loading Linux.
#### "Audio and Display" settings
You need to change these settings to get a consistent video output at boot.
##### Resolution

<img src="/screenshots/settings-sound-and-screen.png" width="75%">
<img src="/screenshots/resolution.png" width="75%">

- Set your resolution
	- 720p may not work, so on Phat/Slim set 1080p.
	- 4K is only available on PS4 Pro since kernel 6.18.
	- Not always required? Sometimes Automatic breaks though.

##### RGB Range

<img src="/screenshots/rgb-range.png" width="75%">

- Set your RGB Range
	- It may be automatically set to "Limited" even if your display supports "Full" or vice versa.
	- "Full" may not work on some displays (even new ones). If the image looks really dark, set it to "Limited".
	- Limited sends the 16-235 range, Full sends 0-255. Both are 8 bit colors.
- HDR and Deep Color Output
	- Set both to Off, or you may not have any video output at all!
	- Linux only sends 8 bit RGB. HDR and deep color aren't currently supported.

#### "System" settings

<img src="/screenshots/settings-system.png" width="75%">
<img src="/screenshots/hdcp-and-device-link.png" width="75%">

- HDCP and HDMI Device Link
	- Many report that they must be disabled, but this isn't needed anymore. In fact, these need to be enabled for certain exploits, notably BD-JB and PSVue
- Check your internet connection
	- Some models have issues if they aren't already connected to internet.

## PC
You'll need a way to connect to your PS4 to transfer files. A PC is recommended. You will also need an internet connection.

You'll be accessing your PS4's filesystem from FTP. You can also transfer files with a USB drive if you feel so inclined.

### FTP connections
In order to do that, open up your FTP file manager of choice.

#### Windows
- Windows File Explorer
	- This one likes to crash the desktop if it can't connect, be careful
- WinSCP (recommended, using the simple interface)
- Filezilla

#### Linux
- Built in File explorer, if yours allows it (KDE, Gnome and Cinnamon should)
- Filezilla

> [!warning]
> Dolphin has a weird tendency to break the FTP server.
> You'll need to restart the FTP server from GoldHen Server settings.

#### MacOS
- Filezilla

### Filezilla note (all OS)
> [!note]
> If you use Filezilla, use "binary mode" to transfer files, as the FTP in GoldHen has issues when transferring files!
> <img src="/screenshots/binary-mode.png" width="75%">

### Necessary files
In the next step, you also will need to download the following:
- bzImage (the kernel)
- initramfs.cpio.gz (the rescueshell/terminal before the main distro)
- A distro of your choice, already preinstalled and modified to work on the PS4
	- You can also make your own. More on that later.

## To the files section
You can go now go to the files section, where we'll cover how to download the required data.
