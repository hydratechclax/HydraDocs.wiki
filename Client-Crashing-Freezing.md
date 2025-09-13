`/crashing`

### Hydra Tech︙Client Freezing + Crashing

When client is crashing, the first thing to identify is if this is occurring during client start, or during gameplay. There are different troubleshooting steps to follow based on this.

## Client crashes on startup
**1) I received an error message **
Read what the error message says:
- ``You do not have access to our launcher!`` 
 - Type **/noaccess** in any server for more info
- ``This version of RuneLite has not been checked by the Hydra Tech Team``
 - Type **/gameupdate** in any server for more info
- ``An unexpected error has occurred``
 - This error can occur for many reasons. Click on the button that says **'Open Logs Folder'** to the right of the error message, and DM your client.log file to one of the helpers to investigate further (DO NOT post this log in any public chat)
**2) I did not receive an error message**
- If you use proxies to connect, check your proxy configuration and ensure you are passing the correct credentials/IP. You can confirm if this is the issue by checking your client.log file for any Socket Connect errors (type **/logs** for information on getting your logs)
- If using any -Xmx args to increase memory allocation, it is important these be configured properly or will cause crashing. Check **/clientargs** if you're unsure about how to configure these
- The most common cause of crashing on startup with no error is due to outdated 3rd party plugins causing a conflict. Type **/3rdpartyplugins** in any server for more information on troubleshooting

## Client freezes/crashes during gameplay
**1) Crashing during a specific activity/plugin enabled**

This is caused by an outdated plugin. First, confirm if it is an issue with a 3rd party plugin from plugin hub. Launch RuneLite in safe mode.
- Using bat file, add the following launch argument:
``"%localappdata%\runelite\runelite.exe" --safe-mode``
- Using Runelite (Configure)
 -     Access the Runelite (Configure) GUI screen. For Windows, this can be quickly found by searching for it in the start menu. 
 - On the Configure GUI, check the box for **Safe Mode** and click Save
 - Launch RuneLite without any 3rd party plugins loading.

This temporarily disables all 3rd party plugins which will allow you to confirm if the issue is caused by a 3rd party plugin. If the issue is no longer occurring, you should isolate which plugin it is and then uninstall the plugin. We are unable to provide support for 3rd party plugins as they are not developed by Hydra.
**2) Crashing in general, teleporting, movement**
General crashing is typically caused by Out of Memory issues. By default, the Hydra client allocates 1GB of memory usage. If you're consistently running with a wide range of plugins enabled, to prevent this crashing, it is recommended to increase the amount of memory which can be allocated to the client. To do this you can pass a JVM argument.
- Using bat file
 - Add the following jvm launch argument BEFORE you specify the jar you're launching from: ``-Xmx2048m``
 - It's very important that this argument is passed as jvm arg, and not a client arg, or it will cause crashing. Here is an example of how your bat file should look:
 - ``start javaw -jar -Xmx2048m hydra-launcher-2.0.1.jar``
 - With proxy: ``start javaw -jar -Xmx2048m hydra-launcher-2.0.1.jar --proxy=123.456.789.10:PORT:USERNAME:PASSWORD``
- Using Runelite (Configure)
 -     Locate the 'JVM Arguments' field inside the configuration window launched by using the RuneLite (configure) shortcut. For Windows, this can be quickly found by searching for it in the start menu. 
 - Within the JVM arguments field, add the following launch argument: ``-Xmx2048m``
 - Click Save, then launch your client
- This allocates 2GB of memory instead of 1GB, which should prevent further crashing. If you're still having issues you can continue to increase this value to either 3GB (3076m), 4GB (4096m) , up to 8GB (8192m)