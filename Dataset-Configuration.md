# Dataset Configuration File

In order to translate a dataset name into a list of locally accessible files, a configuration file is required. The configuration file tells the library the following things:

* Where on the local machine to store cached files that have been downloaded (useful for offline running!)
* What remote Linux machine is available to use as a downloader to fetch the data from the GRID.
* If there are large local machines nearby that run Linux but have their data visible to Windows.

For example, I have my configuration file save downloaded datasets to a NAS for when I'm at CERN, and a large Linux cluster's disks when I'm back at UW. Sometimes I am in neither place, in that case I use the machines back at UW to fetch files, and then copy them to my laptop's local disk. All this information has to be included in the configuration file.

Passwords to access the remote machines and the GRID certificate must also be stored. In this case, the Windows password store is used, however. This is quite secure, as long as you don't let your account be compromised. :-)

## Location

The configuration file must be named AtlasSSHConfig.txt. The following locations are searched for it:

1. The current working directory
1. The Documents directory
1. The OneDrive root directory

I personally use the OneDrive directory - the configuration is designed to be re-used on multiple machines.

## Syntax

The file syntax is very simple.

Any text after the hash ("#") character is considered a comment.

Lines are a key-value pair, for example:

    Local.Name = Local
    Local.Paths = D:\GRIDDS
    Local.LocationType = LocalWindowsFilesystem
    Local.Priority = 100 # Definately use this if possible!

The key consists of two parts: <config-name>.<parameter>. Both are required. The config-name is arbitrary and you may choose as you like. The parameter names are discussed below.

Each configuration is a location that the tools can download files from the GRID - or access files on the GRID. There are several required parameters in each configuration.

* Name - The name to be used when interacting with the user. For example, it might be used when you want to specify using a specific location to drive the download (via the -Location flag on Get-GRIDDataset).

* Priority - When multiple configurations look like they will work, priority is used to decide which one to try first, then second, etc. For example, the "local" is rated with the highest. This means the system will look for files on the local system first. Failing that, it might look for files at the UW server if that was the next valid configuration.

## Local Configuration

## Remote with Windows Visible Configuration
