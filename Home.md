#AtlasSSH

The repo contains code to help with using and accessing GRID datasets in the Atlas experiment's GRID infrastructure (@CERN). Its basic goal is to trivially translate a GRID dataset name into a list of locally accessible files.

## Commands

This module includes a PowerShell Module with two commands. Make sure to understand [configuration](https://github.com/LHCAtlas/AtlasSSH/wiki/Dataset-Configuration) before you try to use these commands - they are useless without it!

### Installation

This is a one-time task on each machine.

#### Windows 10

1. This package is exported on [myget](https://www.myget.org/feed/gwatts-powershell/package/nuget/PSAtlasDatasetCommands). You must declare the myget feed to your system so it knows where to look.

#### Other Windows Versions

I don't have any right now, so I've not tried it... but the above won't work unless you have the latest PowerShell and Windows Management Framework (WMF) installed (5.0).

### Get-GRIDDatasetLocations

### Get-GRIDDataset

## Library

This code can also be used in any .NET program that wishes to give a dataset name and return a list of locally accessible files.