# Troubleshooting guide

## For Manual Installation

## For Automatic Installation

## For The Application
### Popup: This isn't a correct .desktop file
1. Rightclick the desktop shortcut
2. Go to preferences 
3. Select the last Tab called "permissions"
4. check if the permission to execute is set to everybody/any
5. If it has a different value than described in number 4 go ahead with this guide
6. Open a terminal window by pressing the shortcut "CTRL+T"
7. enter this command: `_sudo chmod a+x /YOUR/PATH/HERE/Desktop/Teams.desktop_`
   This will probably look something like this when you are using a Pi: `_sudo chmod a+x /home/pi/Desktop/Teams.desktop_` 