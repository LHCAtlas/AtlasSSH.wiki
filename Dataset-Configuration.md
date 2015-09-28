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

## Local Configuration

## Remote with Windows Visible Configuration
