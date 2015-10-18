#AtlasSSH

The repo contains code to help with using and accessing GRID datasets in the Atlas experiment's GRID infrastructure (@CERN). Its basic goal is to trivially translate a GRID dataset name into a list of locally accessible files.

## Commands

This module includes a PowerShell Module with two commands. Make sure to understand [configuration](https://github.com/LHCAtlas/AtlasSSH/wiki/Dataset-Configuration) before you try to use these commands - they are useless without it!

### Installation

This is a one-time task on each machine. As windows 10 becomes more popular, this will get simpler. Detailed instructions can be found [here](https://github.com/LHCAtlas/AtlasSSH/wiki/Installation).

### Get-GRIDDatasetLocations

Run this command to check to see if your configuration file is working properly. It will report a list of the configurations that are valid for wherever your computer is currently located.

### Get-GRIDDataset

Use this command to fetch a dataset. There is one main argument, the dataset name. It will pull it down to the highest priority location (except for Local). Use the -nFiles argument to fetch only a subset of files.

If you have multiple locations active, you can force it to choose an active location using the -Location argument.

The "Local" location is special. If you use that location, then the files will be downloaded to your local computer. Note that a spot for the files must have already been created, or the fetch will fail.

## Library

This is coming soon - will give the same access to anyone running remotely.