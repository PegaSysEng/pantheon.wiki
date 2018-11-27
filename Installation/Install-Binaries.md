# Installation from Binary Distribution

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

## Windows / Linux / Unix

### Prerequsites

* [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

  > **Important:** Pantheon requires Java 8+ to compile; earlier versions are not supported.
  > 
  >Pantheon is currently supported only on 64-bit versions of Windows, and requires a 64-bit version of JDK/JRE. We recommend that you also remove any 32-bit JDK/JRE installations.
### Install from Packaged Binaries

Download the Pantheon [packaged binaries](https://bintray.com/consensys/pegasys-repo/pantheon/_latestVersion#filesß).

Unpackage the downloaded files and change into the `pantheon-<release>` directory. 

Display Pantheon command line help to confirm installation: 

```json
bin/pantheon --help
```