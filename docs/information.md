# Key information
> [!CAUTION] NOTICE
> You will need extensive reading knowledge.
> 
> If you ever ask for help in the communities linked down below, they can't really help you if you don't read the guide.

In this *very professional* tutorial, we'll go over how to install Linux on your PS4.

This guide was originally made because the PS4Linux.com's guide was old, hard to understand, incomplete and with tons of ads. It was updated recently, but the guide section hasn't really changed.

Still, thanks to noob404 for their website, as this is a better-put-together version of their work. This guide wouldn't exist without it.

::: details Is it reversible? Will it delete all my games and saves?
All your data will stay intact. Whether you install it on the internal HDD or an external drive, you will keep your data as you first need to exploit your console at every boot.

The internal drive method actually creates a file as big as you want it to be, which is going to be mounted as its own virtual hard disk whenever you launch Linux, so it won't overwrite any data you have on your console.
For the external drive method your Internal HDD isn't even touched at all.

TLDR: yes it is reversible, and no you won't lose any data.
:::

::: details What consoles are compatible? <Badge type="tip" text="Up to 14.02" />
All consoles that can run a homebrew enabler (like GoldHEN or ps4hen) are able to run Linux.

Every console has a different southbridge, and all three are supported since the 7.3.x kernel.

<!-- @include: /_includes/min-firm-ver.md -->
:::

## Video guide (optional)

> [!TIP]
> If you prefer a video guide, I recommend Modded Warfare's on YT.
> 
> As is the nature with videos, it may not be up to date with the content here.

<iframe width="560" height="315" src="https://www.youtube.com/embed/KW_lRyXQcb8" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

## Important places
Here are some links you'll probably find useful. You can come back to them if needed.
1. Discord
	1. [Linux for PS4 Community](https://discord.gg/fZQScGvRQb)
		1. For general help regarding things not working, chatting, and a overall nice community :)
	2. [PS4 Linux Fluxer](https://fluxer.gg/b7fFDGsY)
		1. A Fluxer server, in case Discord were to become unavailable
2. Mental Health Institute of your choice (optional, if you feel overwhelmed)

## What is next
I (rmux) am getting a PS4 Pro to fix the remaining Pro and Slim display issues and more.

After the display work, the plan is:
- suspend
- Vulkan on Pro
- closer to stock OrbisOS performance, and better where possible
- reworked kernel configs. Server kernels will get GPU and CPU clock control, plus CPU idle states (P-states and C-states), so the console can stay on for a long time without wasting power. General kernels keep maximum performance.

## Warning before you proceed

> [!CAUTION] 
> Read the guide carefully to avoid any mistakes. It is recommended to read it fully at least once, as it may be a little bit overwhelming at first.
> 
> This guide is offered as is, with no warranty whatsoever. The writers are not responsible if you screw something up.

> [!TIP]
> If you do share this tutorial, remember to mention the source and that things are subject to change.

## Before you patch anything

The kernel source is on [GitLab](https://gitlab.com/rmuxnet/linux). Check the latest release before you write a patch. The change may already be there.

Do not use AI to write kernel patches or tools against old source. An AI agent does not understand the PS4, even with a kernel dump in front of it. It cannot test on the console. You will duplicate work that is already done, or ship something that does not boot.

Most of the AI patch sets we see are useless. They add thousands of lines for a feature that fits in a few hundred, copy old code without credit, and the author clearly does not know how to integrate the change. A 4K build that offers one mode is not 4K support. The linux-psx series is 63 patches, compile-tested only, and its UVD experiment is 3601 lines against 197 in the official kernel. I have 5 years of coding experience across different hardware and scopes, and that is how I can tell.

If you cannot test on real hardware, do not send the slop.

If you build a project on top of this kernel, credit the kernel developers. They did almost all of the work. Do not rename the kernel and call it your own.

Bug reports need your CUH model, your southbridge and dmesg. Without them, nobody can help.

## To the Revisions and Southbridges section
In the next section, we'll figure out what are the differences between all consoles and southbridges, as well as additional terms for Linux and general computing.
