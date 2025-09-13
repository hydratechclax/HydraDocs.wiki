RuneLite automatically enables hardware acceleration for Java 2D rendering. This can cause artifacting of the side panel, particularly on Windows, and can be fixed by doing one of the following:

## Removing external programs that interfere with RuneLite
Many GPU overlay programs cause this problem; usually, removing them is the best option. [Click here for a full list of flagged programs](https://github.com/runelite/runelite/wiki/Disable-Hardware-Acceleration#removing-external-programs-that-interfere-with-runelite).

## Disabling hardware acceleration
### Method 1: Using the Configuration window
Select **OFF** in the dropdown menu for Hardware acceleration inside the configuration window (refer to the image below) launched by using the `RuneLite (configure)` shortcut. For Windows, this can be quickly found by [searching for it in the Start menu](https://cdn.discordapp.com/attachments/1030773155033272400/1129053482993844254/image.png).

### Method 2: Passing a CLI argument (advanced users only)
`--mode=OFF` can be passed to the launcher to disable HW acceleration directly. This needs to be used in conjunction with a batch file.  

Example:`start javaw -jar hydra-launcher-3.1.0.jar --mode=OFF`

You can read more about client arguments [here](https://github.com/hydratechclax/HydraDocs/wiki/Client-Arguments).

## Anti Aliasing

If disabling HWA didn't resolve your issue, try disabling the 'Anti Aliasing' option within the GPU plugin.

![alt](https://cdn.discordapp.com/attachments/1030773155033272400/1129053727056220331/image.png?ex=68c62579&is=68c4d3f9&hm=bb4989e0a418a912f01a1490fd739873d85262b211eabceaf0d967b311ea4f81&)