## Launching Linux Rescue Shell
After that, either launch your payload with a payload website to load them, or use GoldHEN's built-in payloader if the website doesn't work for you (GoldHEN v2.4b18.10).

> [!WARNING]
> Do not use GoldHEN version v2.4b18.8, [update it](https://ko-fi.com/s/407bb9c94a)!

> [!TIP]
> It's highly suggested to use the only payload shown (512MB), as since kernel 7.3.4, Dynamic VRAM Allocation (GTT) is enabled and there is no more reason to use any other payloads out there.
>
> <img src="/screenshots/trash-statement.png" width="33%">

### Payload website hosts

::: details Firmware <Badge type="tip" text="5.05 - 14.02" />

Follow these steps:
- Go to [http://webkitty.arabpixel.net](http://webkitty.arabpixel.net) on your PS4's browser
- Scroll down with your right thumbstick, mouse, or keyboard
- Select Linux tab at the top right
	- Wait for the cache to finish installing!
- Load the payload

<img src="/screenshots/webkitty-1.jpg" width="75%">
<img src="/screenshots/webkitty-2.jpg" width="75%">
:::

::: details Local payloads (if website doesn't work for you)
If you so desire, or you can't launch it from the web browser for some reason, it's possible to load these payloads locally.

In order to do that, you need to download them [here](https://github.com/ArabPixel/WebKitty/tree/main/includes/payloads/Linux). Alternatively you can get the source code [here](https://github.com/ArabPixel/ps4-linux-loader) and build payloads yourself.

> [!TIP]
> Use the payloader built into GoldHEN. We do not suggest Payload  or other methods.

#### Local payloads setup (GoldHEN payloader)
- Extract from the ELF folders
	- Using the `.elf` seems to lead to a higher success rate when launching
	- Enable "see file extensions" on Windows Explorer or what you're using
- Put the files in the `/data/payloads/` directory, create it if it does not exist
- Open the GoldHEN menu, then navigate to `Utilities>PayLoader>LaunchPad` and select your desired payload
- Remember to check here sometimes to see if there's any updates

:::
