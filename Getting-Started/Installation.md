# Pantheon Installation

>**Note**  If you have installed Pantheon from the [packaged binaries](https://pegasys.tech/) or are running the [Docker image](https://hub.docker.com/r/pegasyseng/pantheon/), the procedures in this section are not required. 
>
> You can proceed with the [Basic Quickstart](Quickstart) or [Starting Pantheon](Starting-Pantheon).

## Contents

### Running Locally

* [Installation on Linux / Unix / Mac OS X](#installation-on-linux--unix--mac-os-x)
* [Installation on Windows](#installation-on-windows)

### Running Virtually

* [Installation on VM](#installation-on-vm)


## Installation on Linux / Unix / Mac OS X

#### Prerequisites

* Disk space and RAM: Your computer should have at least 4 GB RAM. Disk space needed varies depending on the network on which you run nodes. A small test network might require 200 MB while a mainnet node might require 1.5TB. If syncing a node on mainnet, allow 1.5 TB to 2 TB for the full blockchain archive.

* [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

  > **IMPORTANT:** Pantheon requires Java 8+ to compile; earlier versions are not supported.

* [Git](https://git-scm.com/downloads) or [GitHub Desktop](https://desktop.github.com/)


#### Clone the Pantheon Repository

> Note: We recommend that you create and copy a personal access token (PAT) for your GitHub account (with all `repo` scopes enabled) in order to clone the Pantheon repo.

Clone the **PegaSysEng/pantheon** repo to your home directory (`/home/<user>`). When Git prompts you for your username and password, enter the PAT as the password. For example:

```
$ git clone --recursive https://github.com/PegaSysEng/pantheon.git
Cloning into 'pantheon'...
Username: <username>
Password: <personal-access-token>
```

#### Build Pantheon

After the cloning process completes, go to the `pantheon` repo directory and run `git branch` to make sure you're in the branch in which you cloned the Pantheon source code (by default this is the `master` branch).

Build the pantheon executable using `gradlew`. You can use the `-x test` option to exclude tests, which can take a long time to run and are not necessary for initial build:

```
./gradlew build -x test
```

Continue with [Basic Quickstart](Quickstart), [Docker Quickstart](Docker-Quickstart), or [Starting Pantheon](Starting-Pantheon).

## Installation on Windows

#### Prerequisites

* Disk space and RAM: Your computer should have at least 4 GB RAM. Disk space needed varies depending on the network on which you run nodes. A small test network might require 200 MB while a mainnet node might require 1.5TB. If syncing a node on mainnet, allow 1.5 TB to 2 TB for the full blockchain archive.

* [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

  > **IMPORTANT:** Pantheon requires Java 8+ to compile; earlier versions are not supported.

* [Git](https://git-scm.com/downloads) or [GitHub Desktop](https://desktop.github.com/)


#### Install Pantheon

Log in to your [GitHub](https://github.com) account and open **Settings > Developer Settings > Personal Access Token**. Create and copy a personal access token (PAT) for your GitHub account in order to clone the Pantheon repo. In **Scopes**, select **repo**, and click **Generate**. When GitHub lists the generated token, click the clipboard icon to copy its value. Save this value, as you can only view it once.

In Git bash, go to your working directory for repositories. Clone the **PegaSysEng/pantheon** repo into this directory. This will create a `pantheon` directory under Git revision control, and will contain the cloned PegaSysEng/pantheon repo contents.

When you invoke `git clone`, Git will prompt you for your username and password. Enter the PAT instead of your password. The command and response should look like the following:
```
$ git clone --recursive https://github.com/PegaSysEng/pantheon
Cloning into 'pantheon'...
Username: <username>
Password: <personal-access-token>
```

#### Build Pantheon

After the cloning process completes, navigate to the `pantheon` directory, which should contain the Gradle wrapper `gradlew`:

```
cd <repos-dir>\pantheon
```

Build the Pantheon JAR on Windows with `gradlew`:

```
gradlew build
```

Or build using `assembleDist`:
```
./gradlew assembleDist -x test
```

> NOTE: To run `gradlew`, you must have the **JAVA_HOME** system variable set to the Java installation location.
For example: `JAVA_HOME = C:\Program Files (x86)\Java\jdk1.8.0_181`.

Pantheon should begin to build and the output will be displayed in the console.


## Installation on VM

You can run Pantheon on a virtual machine (VM) on a cloud service such as AWS or Azure, or locally using a VM manager such as [VirtualBox](https://www.virtualbox.org/).

If you set up your own VM locally using a VM manager such as [VirtualBox](https://www.virtualbox.org/), there are a few considerations:

* Make sure that Intel Virtualization Technology (VTx) and Virtualization Technology for Directed I/O (VT-d) are enabled in BIOS settings.

* On Windows, you might need to disable Hyper-V in the Windows Feature list.

It is recommended that you create a VM with the following attributes:

* Memory Size: Set to 4096 (recommended)

* Create a virtual hard disk with at least 10 GB; 20 GB is recommended

* Virtual hard disk file type: VDI (if you need to share it with other apps, use VHD)

* (Optional) You can create a shared directory in order to copy block files or genesis files from the host computer to the VM. For details on how to create a shared directory, see "Share Folders" in [Install Ubuntu on Oracle VirtualBox](https://linus.nci.nih.gov/bdge/installUbuntu.html).
