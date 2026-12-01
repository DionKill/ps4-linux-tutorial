# Installation issues
During the installation, things can fail. Most of this stuff is undocumented too. There's dozens of posts online where people don't even get a response. We will hopefully fix these problems. If not, write on the forums or on the PS4 Linux Discord.

## Known limitations

- Suspend and hibernate do not work yet. Suspend is planned after the Pro and Slim display work.
- On Pro, some rendering bugs remain and Vulkan is still being fixed.
- GPU and CPU clock control is planned for server kernels. General kernels stay at maximum performance.

::: details Root error `The "root" variable is empty, set to false or zero but shouldn't be`
It shows when booting up before installing, don't worry as it's normal because there is no installed system it can boot. You can proceed with the installation.
:::

::: details Newroot error - `mount -o ro /newroot failed`
If this happens, these are possible causes:

1. The initramfs you are using is not the correct one. Use the current initramfs-ps4 from the [initramfs page](/initramfs), it's one file for every install method and southbridge.
2. The installer can't find the `distro.tar.xz`file. Check that the name and location are correct.
3. You are using different payloads than the one mentioned on the guide. Those will not work on modern distros and are known to have issues, therefore they are incompatible with this guide.

If none of these help you, go to the Linux for PS4 Community Discord server.
:::

::: details Mounting error - `No valid USB device found`
If the installer can't find the USB device, you have two options:
1. Try to disconnect everything, and connect the drive first. If that doesn't work, try to reboot but only with the drive connected, only when you get to the rescue shell connect a keyboard and a mouse.
2. If that other method didn't work, you can try to scan for USB storage devices with `fdisk -l` or `lsblk`. It should show all the storage devices.
	- If it shows with the commands, but the installer fails to find it, try another drive or adapter, or use the [Method 2](/external-installation-manual) described.
	- Also, don't use USB hubs, the drive may not show up.

:::
# Post-install issues
There are a lot of undocumented issues. Or, if they are documented, I couldn't even find them because no search engine indexed those pages or they are in a foreign language.

::: details Black/gray screen or "no signal"
Since the 6.18 kernels, display issues should mostly be fixed, so if you can use a newer 7.x one instead, please do. Monitor hotplugging works on 7.3.x.

If you get a black screen right after running the Linux payload, try another TV first. If that doesn't help, try this trick: boot back into the game OS (you'll have to, to run the Linux payload again anyways), run the payload and wait for it to go fully black, then turn your TV or monitor off and back on quickly. You should get a signal in the end.

> [!TIP]
> The rest of this stuff is mostly for safekeeping, but shouldn't be necessary anymore. Keep on reading if you need to!

Once upon a time, these issues were caused by using old kernels that required bootargs, but they are not necessary anymore.

Rarely, a gray image can happen even with fixes like bootargs. Make sure that you try to reboot at least twice.

### Other possible fixes
If booting a display manager or your desktop environment results in a black screen, and the distro is using X11, try Wayland.

To do that, you can try a Wayland based distro, there's plenty out there, or you can also try to change window manager by running:

`dbus-run-session -- startplasma-x11` or `dbus-run-session -- startplasma-wayland` on another TTY (change by doing `CTRL+ALT+F3`).

This is a lot of stuff to cover on the guide so you will need to look it up yourselves.

Thanks to @kalaposfos and @package on Discord for mentioning this fix.
:::

::: details Stuck on a white LED / instant crash
Sometimes it fails, try to reboot. It could take you even three or more attempts. Do not leave any apps "suspended" while you launch the exploit.

However, if it keeps happening, and the console gets stuck on a white LED instead of launching Linux, make sure you are following all steps correctly, and that you are using the correct payloads. Also, if you are using FTP, wait for a while or move the data using a USB drive instead.

...If you uploaded the kernel and initramfs using FileZilla, re-upload them with "Binary" mode enabled.
:::

::: details Wi-Fi and/or Bluetooth don't work
Again this should be fixed, otherwise keep on reading.

Some consoles (for example Baikal) use a MediaTek MT7668 Wi-Fi and Bluetooth chip. It works on current kernels. If Wi-Fi or Bluetooth don't work, make sure you use a current kernel from the [kernels page](/kernels).

Try feeRnt's kernels, hopefully one of them will work for you.
:::

::: details Graphical glitches in games
This is caused by broken Mesa drivers. The community is working hard to fix this, but don't expect it all to work properly!

To solve Vulkan graphical issues you can try:
- Set `RADV_DEBUG=nocompute` in `/etc/environment` (use nano or similar)
- Use WineD3D (terrible performance)
:::

::: details DS4 must be paired again every time
This is because we would need to copy the Bluetooth information from the PS4's OS to Linux before booting.
Good news is that we already can do that.
Read the [postinstallation guide](/postinstall#use-dualshock-in-both-linux-and-orbis).
:::

::: details Rebooting goes to OrbisOS (the PS4 main menu)
I mean it was kind of expected. How else are you gonna go back to the main menu?
:::

# Other issues
::: details The scene is a complete mess
Previously I used this as a rant to pour all of my stress into figuring how the fuck this shit is supposed to work, but the more I got into it and the more I understood.

In a nutshell, the scene is a mess and a lot of stuff may be shared privately or on Discord servers because:
- It's in testing phase and therefore not public yet (very rare nowadays)
- It's not open sourced because there's a lot of people who steal the developer's work
- It hasn't been merged into main projects because it would be too difficult to maintain thereafter, and would require it to be in a perfect condition (kernel and mesa)

Especially the second reason is why the community is like this. The KHEOPS team has made a mess by stealing, lying and even pointing the finger at other developers claiming the work is all done by them instead. But I'm not gonna go into the details here.

Fortunately, the new ps4 abuse club team has been hard at work fixing this whole endeavour and I thank them for all of their work.
:::

::: details How can I improve the situation?
Join the Discord servers, share this tutorial, star it on GitHub (pretty please), also don't forget to like, comment and subscribe!
:::
