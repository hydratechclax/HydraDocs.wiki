/clientargs

### Hydra Tech ︙ Arguments
Arguments are optional values that can be passed to alter how your Hydra client launches. Mainly, this is used to add default Hydra profiles, RuneLite profiles, and Proxies that load on client startup. There are two types of arguments, JVM arguments, and more commonly used, client arguments. Below is a list of available command line arguments and where they can be added:

**JVM Arguments**
This is commonly used to increase the max heap size (the memory limit). This can be done via the -Xmx option, for example use ``-Xmx2048M`` to double the clients available heap size (Hydra launches with 1024M by default). You can continue to increase this as needed, specifically in cases dealing with client crashing. Common amounts:
- ``-Xmx2048m``
- ``-Xmx3072m``
- ``-Xmx4096m``

**Client Arguments**
- RuneLite Profile - ``--profile=RLProfileName`` Example: ``--profile=MyIron``
- Hydra Profile - ``--hydraprofile=HydraProfileName`` Example: ``--hydraprofile=Default``
- Proxy - ``--proxy=IP:PORT:USER:PASS`` Example: ``--proxy=123.45.67.89:13232:User1:Password1`` see **/proxysupport** for additional setup instructions
- Safe Mode - ``--safe-mode`` Only applicable to bat files as this is a default toggle in RuneLite (configure) GUI. This disables loading of plugins installed from Plugin-Hub and disables the core GPU plugin. Good for troubleshooting client crashing/plugin conflicts
- Scale - ``--scale=<Value>`` Used to override scaling from your operating system. Default value is 1.0. Pass 0.5 to half the size, or 2.0 to double the size, etc
- Hardware acceleration - ``--mode=OFF`` Used to disable Hardware acceleration when you notice artifacts/duplicated plugins lists
- Disable TLS verification - ``--insecure-skip-tls-verification`` Used to generate a credentials.properties file for multiple jagex accounts DO NOT use this unless you know exactly what you are doing!


**Batch file (.bat)**
- Can be created by opening up Notepad or Notepad++
- Go to File > Save As
- Set your 'Save as type' to All files
- You can name the file whatever you want, but IT MUST end in .bat! For example, launcher.bat
- The default format for bat file with no arguments is: ``start javaw -jar hydra-launcher-2.0.1.jar``
- IMPORTANT: Client arguments must always be passed after the jar file being launched. JVM arguments are passed before.
- This is an example of a fully formatted bat file using both JVM and Client arguments: ```start javaw -jar -Xmx2048m hydra-launcher-2.0.1.jar --proxy=IP:PORT:USER:PASS --hydraprofile=HydraProfileName --profile=RLProfileName```

**Runelite (configure)**
The Configuration Window allows all launcher and client arguments to be configured and saved for use on any subsequent launch. The configuration is also saved in such a way that when launching RuneLite through the Jagex Launcher they are also applied. This is the only option for JL accounts.

The Configure window can be opened by selecting the ``RuneLite (configure)`` start menu entry, on Windows, or if using Mac/Linux by passing the command line argument ``--configure`` to the launcher (e.g. on mac, run ``/Applications/RuneLite.app/Contents/MacOS/RuneLite --configure`` in Terminal).

In the GUI screen (see screenshot), you'll see Client Arguments and JVM Arguments are automatically separated. Client arguments are pass in New Line Format (one argument per line). See the example screenshot included for proper formatting.

![alt](https://cdn.discordapp.com/attachments/836681749714698240/1255502490447777812/Example1.png?ex=68c60e8f&is=68c4bd0f&hm=d6912ed9e15e07881bdedf900852ed63db3f6f892cbebcdb040362eb346a8072&)