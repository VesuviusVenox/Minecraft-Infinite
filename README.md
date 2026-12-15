# Minecraft Infinite
This repository is used to host an archive of "Minecraft Infinite" versions.
Below you will find some basic info and an install guide. Enjoy.

Common problems:
* It is recommended to allocate at least 3GB of memory to the mod to ensure it runs smoothly. Technically it should work with only 1GB, but you may experience slowdown or crashes.
* If sound doesnt work for you, it is 100% an issue with your setup. Get the sounds from the [repo](https://github.com/VesuviusVenox/Classic-Resources) and play in offline mode to avoid redownloading them. Also, make sure you are NOT using sound proxies like Betacraft, otherwise the mod will try to fetch the sounds from said proxy and fail, since it expects to connect to my own sounds repo.
* Mac and Linux may experience mouse-related issues or other oddities with input methods. This is due to the mod using LWJGL 2.9.3/2.9.4, which has such issues on Linux and Mac. The only fix I know if is to update the mod to LWJGL 3, which I am NOT doing.

How to install:
* For first time install, get the instance zip file ("Latest.zip) and drag-and-drop it (or import from zip) to your MultiMC/Prism launcher.
* For updating, get the latest version jar file from the archive, right-click your instance, go to the version tab, REMOVE the old jar and click "Add to jar", then select the downloaded jar file.
* IMPORTANT! Make sure you are using Java 8. Java version 21 and higher will cause the mod to crash due to some bullshit incompatability issues between newer Java versions and LWJGL 2.9

Important notes: 
* This project does not and will not support multiplayer. It is strictly a single-player experience.
* The mod is closed source as per Mojang EULA, but it is deobfuscated, so decompilation and modding is fairly straight-forward.
* Revisions will typically be released on Wednesdays (but not on a weekly basis, whenever I have something to show for), and contain early iterations of upcoming features. USE THEM AT YOUR OWN RISK! 
* It is encouraged you provide feedback via the dedicated discussion channels for each update. For general ideas and suggestions, please use either the Ideas discussion channel or make a new issue using the "Suggestions" template.
* Speaking of issues, please use and fill out the "bug report" template if reporting an issue! Be as descriptive as you can be, including replication steps. If there isn't enough information, your issue WILL be closed or even deleted with no action taken. You have been warned.
* If you have any direct questions, you can use the Q&A Discussion channel, but please note I may take a while to respond as I have a lot going on most the time.
* If you've made something (be it an addon, adventure map or texture/language pack), feel free to share it in the "Show and tell" discussions channel.
* I am working on a codebase documentation wiki in my spare time for anyone interested in making custom addons for the project. It will go over the basics, such as adding a new block or item, and how individual systems are designed to work. 

<img width="1694" height="769" alt="image" src="https://github.com/user-attachments/assets/55e932ac-f07a-4316-ba44-370ba41939ef" />

