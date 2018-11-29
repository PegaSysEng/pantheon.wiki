# Installation from Binary Distribution

## Contents
* [Mac OS](#mac-os)
* [Windows](#windows)
* [Linux / Unix](#linux--unix)

## Mac OS 

### Prerequsites

* [Homebrew](https://brew.sh/)

### Install Using Homebrew

```json
brew tap pegasyseng/pantheon
brew install pantheon
```
Display Pantheon command line help to confirm installation: 

```json
pantheon --help
```

## Windows

### Prerequsites

* [Chocolatey](Install-Chocolatey.md)

### Install Using Chocolatey

To install from [Chocolatey package](https://chocolatey.org/packages/pantheon/0.8.2): 

```json
choco install pantheon
``` 

Display Pantheon command line help to confirm installation: 

```json
pantheon --help
```

## Linux / Unix

### Install from Packaged Binaries

Download the Pantheon [packaged binaries](https://bintray.com/consensys/pegasys-repo/pantheon/_latestVersion#filesß).

Unpackage the downloaded files and change into the `pantheon-<release>` directory. 

Display Pantheon command line help to confirm installation: 

```json
bin/pantheon --help
```