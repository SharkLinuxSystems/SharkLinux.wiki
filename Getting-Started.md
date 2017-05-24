# Installation

### 2 methods of installation; ISO install and bootstrap script.

**ISO** – Standard install procedure. ISO boots into a live environment with an icon on the desktop to begin the install. The installer will temporarily disable internet connection. Do NOT reconnect, this is by design and ensures the install will be successful.  After the process completes you will be prompted to reboot. On first boot the initial config program is initiated, with progress bar visible, and will perform setup tasks that are only possible on a completed installation. When the configurations are complete the Welcome Dashboard is presented. Further details will be covered in the First Steps section.

**Bootstrap** – Same as above, only initiated in a fresh Ubuntu cloud instance with downloaded script, thus no live preview.

# First steps

 On the first login after an install, the initial setup program will be activated. If a network connection isnt detected you will be prompted to connect before moving forward, This will ensure everything on the system is current and permform any updates/upgrades available. Also any configurations needed will be carried out such as plugins and specific settings that can only be performed on a target system and cannot be preloaded in the install media. Finally, a cleanup will occur. Depending on whether there were large packages to upgrade released after the ISO used was built, the clean-up will likely be the longest of the steps as it removes all the packages needed for the Live ISO and install the Ubiquity doesn't automatically remove. When the setup is complete you will be greeted by the Welcome Screen.

## **Welcome Screen-** Consists of 9 options:

(Order may not be reflected as it appears here)

1) Make Swap- This tool creates a swap file of a chosen size and adds entry to fstab to make the swap persistent between reboots. You can choose any size desired up to 8 GB. While initially included to allow swap space availabilty on cloud installations, you may use this tool on any installation in lieu of, or in addition to a swap partition. 

2) Shark Extras- Short cut to installers and other goodies. These are also available in the main menu and in your home folder.

3) Setup DropBox- Connect your dropbox account to sync your files. Other cloud storage providers are available in the main menu including pCloud, MEGA, and Google Drive.

4) Setup e-Mail- This will load the setup wizard to Thunderbird and allow you to connect your email accounts to the desktop.

5) System Update- This repeats the update/upgrade portion of the initial setup. This tool is useful in situations like if connection was lost during setup or in the event a period of time has passed since the setup has completed. (going out shopping or left overnight) 

6) Upgrade to Edge- SharkLinux Edge is a "version" intended for users who want to try new featrures before they are made availavble on the standard install. This is akin to enabling developer features or insider preview on Windows. Although not a common occurance, issues can arise and this is only recommended for Linux savvy users. Support will be provided but no gaurantees are made to the stability of an Edge install. 

7) System timezone- Sets the system time to a desired timezone. Mainly used in cloud environments where choosing a location/time zone isnt an option during the installation.

8) Visit SharkLinux website- Questions? Found a bug? Want to email us a death threat? This is the place to do so (hopefully not the 3rd option)

9) SharkLinux Expansion- This one was saved for last on purpose. It is HIGHLY recommended this be one of the very first things you do. The install sets up the base system and gets you started but at this point your really only have a xenial install with MATE desktop and a handful of standard desktop programs. For some this is sufficient but in order to make use of all of SharkLinux's features and really experience the OS as intended you'll inevitably need to install the expansion. It's best just to do this immediatly 

Close- Not really an option but it's a button. SPOILER ALERT - it closes the window. It also kicks off the wallpaper changing utility so you're not stuck looking at the stock SharkLinux branded background that persists in the LIVE system and up to this point in the full install. It could take up to 5 mins for the first change to occur but will likely happen quicker than that.
