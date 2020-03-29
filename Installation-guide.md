# How-To Guide

**This is an Installation guide for installing MS Teams on linux using Chromium!**

Requirements:
* You need to have Chromium version 72 or later installed on your device!
  You can check by typing `chromium-browser --version` in your terminal.
## Installing on Raspbian

### Manual Installation 

**This is recommended for more advanced users who want to chose their Installation path and much more.**

1. Download or clone the files from the "code" section! 
   if you want to clone the files then install git via your command line and navigate in the terminal to your desktop.
   Then enter:
   `git clone https://github.com/elmiba/Teams.git`
2. Open a terminal window and enter following code to make the the files executeable and to install the programm:
      `sudo chmod a+x /home/pi/Desktop/Teams/Teams/Install.sh && sudo /home/pi/Desktop/Teams/Teams/Install.sh&`
3. After that you should see a Desktop icon called teams!

**When you encounter problems with the installtion, please review the troubleshooting guide in the wiki.**

### Automatic installation (installer)

**Recommended when you just want to install the WebApp!**

Go to the the release page on GitHub and chose the version best suited for you! 
In this case use _`vX.XRPi`_  where the _X_ is the newest stable version.

