This is a one-time task, though you might want to update.

# Windows 10

The package is made available using the one-get system provided by win10.

## Setup new one-get feed

You have to tell win10 where to search for packages like this one. Run the following command from a PowerShell console window:

    Register-PSRepository -name "atlas-myget" -source https://www.myget.org/F/gwatts-powershell/api/v2

If you get an error claiming PSModule does not exist, that may be due to a bug. I've only seen this in windows insider builds... In that case, follow the instructions [here](http://jacobbenson.com/?p=731#sthash.A0VTrNMY.dpbs)... a few applications of this and it will work.

## Install

To make sure your system is setup to find the commands, use the find-module command:

    find-module PSAtlasDatasetCommands 

And to install it:

    find-module PSAtlasDatasetCommands | Install-Module -scope CurrentUser

## Update

Finally, the update-module command will update it if the remote has a newer version than your system:

    update-module PSAtlasDatasetCommands 

In my experience you will have to exit the powershell console and re-start it to pick up the new version.

# Windows 8/7

If one of my machines was still running this...