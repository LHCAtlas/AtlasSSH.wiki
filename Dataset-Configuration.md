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
1. The ".AtlasSSH" directory under your OneDrive root directory

I personally use the OneDrive directory - the configuration file format is designed to be re-used on multiple machines.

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

* LocationType - Tells the infrastructure if this is a local or remote with windows visible configuration. See below. Basically, it translates into what kind of object is created to handle the GRID dataset fetch requests.

## What is a Linux Machine?

Below we refer to Linux machines - and using them to download ATLAS GRID datasets. Specifically, this machine:

* The command "setupATLAS" must do the same thing that it does in ATLAS
* Rucio clients must be available on that machine (via localSetupRucioClients after the setupATLAS).
* You must have a valid globus GRID cert installed such that the command "voms-proxy-init -voms ATLAS" works. The voms-proxy-init is expected to ask for a password as well.

## Passwords

Passwords for accounts and your GRID cert are not stored in this configuration file. Instead they are stored in the secure Windows password store. They should propagate to other machines where the same account is used to log in, but may not (for obvious (security) reasons, password propagation rules aren't trivial).

To add the required passwords:

1. Type "Network Passwords" into the windows search box, and open the "Manage Network Passwords" control panel.
2. Scroll down to the "Generic Credentials".
3. Click "Add a generic credential" as needed. See below for what information the credential must contain.

## Local Configuration

    Local.Name = Local
    Local.LocationType = LocalWindowsFilesystem
    Local.Priority = 100 # Definately use this if possible!
    Local.Paths = D:\GRIDDS
    
    # In case we aren't at either UW or CERN, pull datafiles we must have
    # from here.
    Local.LinuxFetcherType = LinuxFetcher
    Local.LinuxHost = mylinuxbox.phys.washington.edu
    Local.LinuxUserName = myusername
    Local.LinuxTempLocation = /tmp/mydownloadstash

A local configuration consists of two parts - the first part describes where to find datasets on the local computer. The second describes where to fetch datasets from if there are no other Remote locations available (see below).

* Name - See above
* LocationType - for a local location, this must be LocalWindowsFilesystem.
* Priority - Generally something high - so that the system looks here for files first, and across the network second.
* Paths - A ?? separated list of Paths where the system can look. Each one will be tried in turn (so it is best not to include network paths if you are on a portable that might move around). When data is to be written out, the first path that exists in the list will be used. This should support multiple laptops and desktop configurations. Note that you must create the path yourself - the system will not do it for you!! Once the root directory is created, the system will take care of everything else.

When you ask for a file to be loaded into the local store, the system will generally first see if the file is already there. If not, it will next search to see if some remote with windows access is available, and then copy from there. If none are available (e.g. you are in a hotel room), then it will use the following settings to download it and copy it.

* LinuxFetcherType = This must be LinuxFetcher.
* LinuxHost - the remote Linux machine that should be connected to.
* LinuxUserName - username to access the Linux box (and grid cert). You must create a generic password entry with the network name as the LinuxHost, the username as specified here, and the password for access.
* LinuxTempLocation - where on the Linux system the GRID download can be placed while it is copied to your local machine. If all goes well, the data should be deleted from this location.

## Remote with Windows Visible Configuration

This configuration is useful when you have a Linux machine that can download datasets to a disk that is visible to your windows computer. This is usually accomplished by sharing a disk via SAMBA or similar.

Here is a sample configuration:

    CERN.LocationType = LinuxWithWindowsReflector
    CERN.Priority = 10
    CERN.Name = CERN
    CERN.DNSEndString = .cern.ch
    CERN.WindowsPath = \\mynas.nas.me\LLPData\GRIDDS
    CERN.LinuxPath = /LLPData/GRIDDS
    CERN.LinuxHost = mycernpc.cern.ch
    CERN.LinuxUserName = gwatts
    CERN.LinuxFetcherType = LinuxFetcher

This example is for a NAS that is cross mounted for Windows and Linux. For Linux it is mounted on /LLPData on pcatuw4. BTW, since the NAS (and most things like it) are usually password protected, you should make sure your PC can open that directory before you use it - likely you will need to store some credentials in order to be able to see the NAS at will.

Parameters:

* LocationType - Must be "LinuxWithWindowsReflector"
* Priority - Should probably be low - like 10. Certainly lower than a Local configuration, that way files will be first grabbed locally and then from this location, which is likely more "remote".
* Name - see above
* DNSEndsWith - This configuration will only be active if the DNS name assigned to your machine ends with these characters. For example, everything here is firewalled, so if I am outside of CERN, I can't access it - so this is setup so the configuration becomes inactive outside the firewall.
* WindowsPath - Where, from the windows side, can the root of the datastore be found?
* LinuxPath - where, from the Linux side, can the root of the datastore be found?
* LinuxHost - the host to use to download the datafiles
* LinuxUserName - the username to access the host. You must have a generic credentials created for the password. The network name of the credential should be the host name, the username should be this, and the password should be the password you use to access the host.
* LinuxFetcherType - this must be LinuxFetcher.

Finally, you must also specify a GRID certificate password.
