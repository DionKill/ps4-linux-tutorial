
# Finishing up
And you're done! If this guide was helpful, you can star it on GitHub and share it!

Now go forth, spread misinformation online.

<img src="/misinformation.jpg" width="33%">

> [!TIP]
> I highly recommend continuing to the ["Controller Pairing Fix"](/controller-pairing) and ["Post Installation" setup](/postinstall), to use your controller on Linux, download more RAM, change language, passwords and much more!
>
> For any problems, [check the issues page](/issues)!

## Credits
### Kernel developers
These are the original kernel developers, who did the hard work to port the kernels on which all of the modern kernels are based on. None of this would've been possible without them.
- 4.4  kernel
	- marcan, fail0verflow team
- 4.14 kernel
	- rancido, and psxitateam, eeply, valeryy for Baikal (based on fail0verflow)
- 4.19 and 5.3 kernel
	- mircoho, (based on fail0verflow, psxitateam, eeply, valeryy)
- 5.15 kernel
	- codedwrench (based on fail0verflow, psxitateam, eeply, valeryy, mircoho)
- 6.15 kernel
	- crashniels with 2 patches from mircoho (fastboot and ethernet kp fixes) (based on fail0verflow - psxitateam  - eeply - valeryy - mircoho - codedwrench)
- 6.18 and 7.x kernel
	- patches from rmux, help from everyone in the ps4 abuse club

If you want, you can check out their repos:
- [marcan (fail0verflow) ](https://github.com/fail0verflow/ps4-linux)
	- Without them nothing would've ever been possible.
- [rancido (psxitateam)](https://github.com/Ps3itaTeam/ps4-linux/)
	- Made the AMDGPU driver work.
- [eeply](https://github.com/eeply/ps4-linux)
	- Brought PS4 Pro to work for video output, in fact now all ps4 with new Panasonic HDMI chip work.
- valeryy (no GitHub, gave the code to rancido)
	- Brought the Baikal Southbridge support.
- [tihmstar](https://github.com/tihmstar/ps4-linux)
	- Brought the Internal SATA driver for PS4 Belize.
- [mircoho](https://github.com/ps4boot/ps4-linux) ([ps4gentoo](https://github.com/ps4gentoo/ps4-linux-5.3.7) and [ps4boot](https://github.com/ps4boot/))
	- Worked on the kernel (especially Gentoo), ported payloads to newer firmwares.
- [codedwrench](https://github.com/codedwrench/ps4-linux)
	- Made kernel patches.
- [crashniels](https://github.com/crashniels/linux)
	- Ported newer kernel versions.
- [feeRnt](https://github.com/feeRnt/ps4-linux-12xx) (Package)
	- Hosts and maintains the PS4 Linux kernel sources on GitHub.
- [rmux](https://gitlab.com/rmuxnet)
	- Kernel 6.18.x and 7.x
- leg
	- Helped with kernel updates, Mesa driver testing, and much more
- bzz
	- Working on updated and fixed Mesa drivers

### Additional credits
- [uar](https://uar.no/ps4/)
	- For their tutorial and fixes for baikal consoles and more.
- [centi07](https://github.com/centi07/)
	- For their help with up-to-date mesa package repos on Arch and more.

Thank you all so much for making this possible.

## What is next (from rmux)
I (rmux) am getting a PS4 Pro to fix the remaining Pro and Slim display issues and more.

After the display work, the plan is:
- suspend
- Vulkan on Pro
- closer to stock OrbisOS performance, and better where possible
- reworked kernel configs. Server kernels will get GPU and CPU clock control, plus CPU idle states (P-states and C-states), so the console can stay on for a long time without wasting power. General kernels keep maximum performance.

### Before you patch anything
The kernel source is on [GitLab](https://gitlab.com/rmuxnet/linux). Check the latest release before you write a patch. The change may already be there.

Do not use AI to write kernel patches or tools against old source. An AI agent does not understand the PS4, even with a kernel dump in front of it. It cannot test on the console. You will duplicate work that is already done, or ship something that does not boot.

Most of the AI patch sets we see are useless. They add thousands of lines for a feature that fits in a few hundred, copy old code without credit, and the author clearly does not know how to integrate the change. A 4K build that offers one mode is not 4K support. The linux-psx series is 63 patches, compile-tested only, and its UVD experiment is 3601 lines against 197 in the official kernel. I have 5 years of coding experience across different hardware and scopes, and that is how I can tell.

If you cannot test on real hardware, do not send the slop.

If you build a project on top of this kernel, credit the kernel developers. They did almost all of the work. Do not rename the kernel and call it your own.

Bug reports need your CUH model, your southbridge and dmesg. Without them, nobody can help.

### A final note
This scene only survives if we keep things **open and clean**. Everything you see here is free, open source, and battle-tested by the community. When you contribute to docs, kernels, distros, tools, keep it that way: public source code, no closed blobs, no bloated gatekeeping. If it's not open, the scene ends up shit, like it always did in the past.

If there is something this guide is missing or got wrong, [open an issue](https://github.com/DionKill/ps4-linux-tutorial/issues) and help make it better!
