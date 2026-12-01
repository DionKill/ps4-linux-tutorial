# Port your own distro
If you don't trust people on the internet (and rightfully so), you may want to port a distro of your liking on the PS4. If everything goes according to plan, you should be able to port your own distro without too many problems.

> [!CAUTION]
> This section is work in progress. For now I haven't figured out how to properly compile the drivers. If anyone is willing to help out, shoot a message at the [tux4orbis'](https://discord.gg/jebUjgBu6T) Discord server; PRs are also welcome.

> [!WARNING]
> This is meant for advanced users ONLY.
> 
> Some things may not work properly. If you encounter issues, chat on the [Discords](/information#important-places).

## Preamble - why is this necessary?
The community, as we've established before, is divided: there's the french (that nobody understands), there's people who want to work for real, but in the end none of them work together. So, even after almost 10 years, we still haven't seen these patches merged onto the original projects. Bruh.

> [!NOTE]
> A window manager uses less RAM and CPU than a full desktop. mangoWM is a good default on the PS4, and sway or labwc work too. Add only the apps you need.

## Requirements
In order to port a distro on the PS4, you will need the following:
- A distro of your choice
	- Don't go overboard with the ricing, remember that the GPU doesn't work fully
- A way to install said distro in a VM

### Drivers
To get the drivers, there's a couple of ways.
#### Arch based distros
On Arch based distros, there are precompiled packages that can be found at this pacman repo, forked and updated to latest stable ([source](https://github.com/DionKill/ps4-video-archlinux)):
```bash
[ps4-video]
SigLevel = Optional 
Server = https://dionkill.github.io/ps4-video-archlinux/repo/
```

To install the packages, you must first remove all `vulkan, lib32-vulkan, mesa, lib32-mesa` related packages. On Arch, use `sudo pacman -Rdd -insert name-` to remove them, then proceed to install the new ones with:
```bash
sudo pacman -S libdrm-ps4 lib32-libdrm-ps4 mesa-ps4 lib32-mesa-ps4 xf86-video-amdgpu-ps4
```

The `lib32-*` packages need the `[multilib]` repository enabled in `pacman.conf`.

#### Other distros / Compiling your own
> [!TIP]
> Check the [GitLab releases](https://gitlab.com/rmuxnet/linux/-/releases) before you build or patch a kernel. The change may already be in the latest release. Do not base work on an old fork.

- The `mesa`, `libdrm`, and `xf86-video-amdgpu` packages compiled with patches for the PS4.
	- It is necessary to compile 32-bit versions of the `mesa` and `libdrm` packages as well.
- Appropriate patch files can be found in: [ps4-video-archlinux](https://github.com/DionKill/ps4-video-archlinux)
	- For Arch and Arch-based distros, you can simply use the PKGBUILDs to build working packages. For non-Arch distros, you will need to apply the patches to that distro's mesa, libdrm and xf86-video-amdgpu sources.
- You will still need a PS4 compatible Linux kernel, and the initramfs.

## Porting
> [!TIP]
> From here on out is uncharted territory. Good luck.

Jokes aside, you would need to do something like so:
- Install your distro and possibly configure it to your liking
	- If you want to make it public... Please don't. Leave it with American English and move on. Don't put 90s renders of anime girls, we don't want them...

Uninstall the `mesa-git`, `libdrm`, and `xf86-video-amdgpu` packages, and install the ones that are required by the PS4.
To uninstall the mesa packages, use your package manager instructions. Do not remove the dependencies, as it could break your system. just remove `mesa` and `lib32-mesa`.
- DO NOT USE MESA 22 FFS, IF YOU DO YOU ARE LIKE ACTUALLY A MORON
- Hardware video decode and encode isn't locked behind DRM. The Strawberry 7.3.x kernel has it, see [Hardware video](/postinstall#hardware-video-decode-encode-streaming).

::: details Package management config (if you don't want to update Mesa)
After that you need to add these packages to the ignore section so they can't be updated. On Arch based distros, change your pacman config, and add these packages to the ignore section:
```bash
sudo nano /etc/pacman.conf
```

Then, add this inside your pacman config:
```bash
IgnorePkg = lib32-mesa lib32-opencl-mesa lib32-vulkan-dzn lib32-vulkan-freedreno lib32-vulkan-gfxstream lib32-vulkan-intel lib32-vulkan-mesa-device-select lib32-vulkan-mesa-layers lib32-vulkan-nouveau lib32-vulkan-radeon lib32-vulkan-swrast lib32-vulkan-virtio mesa mesa-docs opencl-mesa vulkan-asahi vulkan-dzn vulkan-freedreno vulkan-gfxstream vulkan-intel vulkan-mesa-device-select vulkan-mesa-layers vulkan-nouveau vulkan-radeon vulkan-swrast vulkan-virtio lib32-vulkan-asahi  
IgnoreGroup = mesa
```
:::

Before compressing the distro and publish it, you can clean your terminal history by running this in Bash:
```bash
history -c && history -w
```

Or if you are using Fish as your shell, run this:
```bash
rm ~/.local/share/fish/fish_history
exec fish
```

After that, you can compress your installation and move it over to your PS4 for installation. This next command skips all the useless folders and aims to be relatively fast at compression, using multiple cores. Compression levels higher than 6 are a waste of time.
```bash
cd / && sudo tar \
  --one-file-system \
  --acls \
  --xattrs \
  --numeric-owner \
  --exclude='/proc/*' \
  --exclude='/sys/*' \
  --exclude='/dev/*' \
  --exclude='/run/*' \
  --exclude='/tmp/*' \
  --exclude='/var/tmp/*' \
  --exclude='/var/cache/*' \
  --exclude='/var/log/*' \
  --exclude=/swapfile \
  --exclude=/lost+found \
  --exclude='/mnt/*' \
  --exclude='/media/*' \
  --exclude=/ps4linux.tar.xz \
  -cvpf /ps4linux.tar.xz / -I "xz -T0 -6"
```

Or, if you want a smaller command:
```bash
cd / && sudo tar -cvpf ps4linux.tar.xz --exclude=/ps4linux.tar.xz --exclude=/var/cache/* --one-file-system / -I "xz -T0 -6"
```

Then move the file over to the PS4. And... Follow the guide again...?

## Ending
I know it's a rough tutorial, but I'm lacking time and experience on Linux to be able to write a better one. PRs are welcome.
