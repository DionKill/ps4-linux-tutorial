# Getting the warez

## Kernels
Let's start with the kernels: they are very important as they have the software that controls all of the PS4's hardware. This is, by definition, Linux.

This is the section for recommended kernels. There are both vanilla kernels and performance kernels. Ordered by newest to oldest, the top ones are recommended.

[Credits for all of these kernels](/ending#credits).

::: details Read this if you're confused!
### Do kernel versions matter?
Newer kernels generally offer newer features, security patches, better performance and compatibility with newer devices. The PS4 also gets newer features as the kernel updates, and the higher the version the better.

### What about more performance?
The newest kernels are already built with all the necessary patches to make the console work as good as it can, so there's no need to modify anything anymore.
LTO is a topic of debate, but both ThinLTO and FullLTO are good options.
:::

> [!TIP]
> Check the [GitLab releases](https://gitlab.com/rmuxnet/linux/-/releases) before you build or patch a kernel. The change may already be in the latest release. Do not base work on an old fork.

| Kernel Download                                                                                           | Compatible Southbridges | Source Code                                         | Extra info                                                                                                                                              |
| --------------------------------------------------------------------------------------------------------- | ----------------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [7.3.4](https://gitlab.com/rmuxnet/linux/-/releases)<br>*Recommended*                                     | Aeolia, Belize, Baikal  | [GitLab](https://gitlab.com/rmuxnet/linux)          | All 4 profiles, FullLTO.<br>**General**: desktop/gaming, default.<br>**Server**: headless.<br>**SlopMax**: General + KVM.<br>**Slopium**: Server + KVM. |
| [7.3.3](https://gitlab.com/rmuxnet/linux/-/releases/v7.3.3)<br>*Fallback* | Aeolia, Belize, Baikal | [GitLab](https://gitlab.com/rmuxnet/linux) | Use if 7.3.4 somehow is problematic for you. |
| [6.15.4](https://github.com/feeRnt/ps4-linux-12xx/releases/tag/v6.15.4__crashnt-4.8.3)                    | Aeolia, Belize          | [GitHub](https://github.com/feeRnt/ps4-linux-12xx/) | The base layer that Strawberry was built on. Still updated, and recommended for users experiencing issues with newer kernels.                           |
| [5.15.15](https://github.com/feeRnt/ps4-linux-12xx/releases/tag/v5.15.15__obsidianx-4.0) <br> Belize Ver. | Belize                  | [GitHub](https://github.com/feeRnt/ps4-linux-12xx/) | Same as above. Might provide better performance than 6.15.4.                                                                                            |

::: details Server kernels
### Server kernels
If you are using the PS4 as a server, use these instead of the normal desktop-oriented builds when available.

> [!TIP]
> Pair server kernels with the `512MB` VRAM payload. Kernel 7.3.4 manages VRAM dynamically, so the payload size no longer caps what the system can allocate.

| Kernel Download                                                       | Compatible Southbridges | Source Code                                | Extra info                                                     |
| --------------------------------------------------------------------- | ----------------------- | ------------------------------------------ | -------------------------------------------------------------- |
| [7.3.4](https://gitlab.com/rmuxnet/linux/-/releases)<br>*Recommended* | Aeolia, Belize, Baikal  | [GitLab](https://gitlab.com/rmuxnet/linux) | Use **Server** edition, or **Slopium** if you need VM support. |

:::

> [!NOTE]
> Some people repackage these kernels into closed-source "packs" with "custom patches". Real fixes are public, people who hide them do so for a reason.
>
> <img src="/closed-source-pack.jpg" alt="Is this a pigeon meme. Kernel pack dev, pointing at someone else's public commit: is this my custom patch?" width="33%">

If you have issues, remember to check the [Issues page](/issues). If you want more help, check out [Discord servers](/information#important-places).

## Distros next!
This will be your actual bootable operating system of choice, we'll pick it right away!
