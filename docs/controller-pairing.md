# Pair your controller to work both on OrbisOS and Linux
Once you've installed Linux, you can pair your DualShock 4 controller automatically. This allows you to not have to deal with the awful pairing thing every time you change OS.

## Use Dualshock in both Linux and Orbis

To use Dualshock 4 without having to pair it again and again you have to copy BlueTooth pairing information from OrbisOS (PS4's dashboard) to Linux.

Latest payloads combined with latest thebe-initramfs do this automatically on each boot.

You'll have to create or modify the `bootargs.txt` file, [more info here](/legacy#bootargs).

1. Get the latest thebe-initramfs from [Recommended files](/initramfs).
2. Get the latest payloads from [here](https://github.com/ArabPixel/WebKitty/tree/main/includes/payloads/Linux) or, if you use WebKitty, update WebKitty's cache.
3. Boot into Linux, pair your controller via BlueTooth and make sure it works.
4. Boot back into OrbisOS (PS4's dashboard) and pair your controller using USB.
5. Create or update your bootargs:
   - If you don't have one, then create a file called `bootargs.txt` in the same folder as your kernel
   - Write `rd.btsync`.
6. Boot back into Linux. Make sure BlueTooth is discoverable in settings.
7. Press the `PS` button. Controller should successfully connect without needing to pair again. Now it should work in both PS4 and Linux.

## Post install setup
Next, we'll focus on additional post installation things. They are all optional but recommended.
