> [Learning](../README.md)>[Virtualization](./README.md)>Windows subsystem for linux

# ![logo](../logo/wslLogo.png) Windows Subsystem for Linux (WSL)

The Windows Subsystem for Linux (WSL) allows you to run a Linux distribution on your Windows system seamlessly. This guide walks you through installing, configuring, and managing Linux distros on a Windows machine.

## Steps to Install and Use a Linux Distro

1. Run **Windows PowerShell** as an Administrator.
2. Check available Linux distributions for installation.
3. Install your preferred Linux distribution.
4. Use the Linux distribution.

## Installing a Linux Distribution

Run the following command in PowerShell to see the available distros

```bash
wsl --list --online
```

For this tutorial, we will install **Debian**. Run

```bash
wsl --install -d Debian
```

After installation, you'll be prompted to set up a username and password. 

Check the installed version

```bash
cat /etc/os-release
```

At the time of writing, the default version is **Debian 12 (Bookworm)**.

Verify if your user can run `sudo`

```bash
sudo --version
```

If `sudo` is not installed or your user is not in the `sudoers` group, follow the steps below.

## Adding Sudo and Configuring User Access  

Install `sudo`

```bash
apt install sudo -y
```

Add Your User to the Sudoers Group

```bash
sudo usermod -aG sudo <yourUsername>
```

## Updating the System and Installed Packages  

Update the Package List

```bash
sudo apt update
```

Upgrade All Packages

```bash
sudo apt upgrade -y
```

## Installing Basic Packages  

```bash
sudo apt install curl wget zip unzip net-tools vim apt-transport-https gnupg2 -y
```

To log out of your Linux session

```bash
exit
```

### Check Running Linux Instances

In PowerShell, list all installed distributions and their statuses

```bash
wsl --list --verbose
```

### Terminate a Running Linux Instance

To stop a specific Linux distribution, replace `<instancename>` with the distro name

```bash
wsl --terminate <instancename>
```

For example

```bash
wsl --terminate Debian
```

### Start a Specific Linux Instance

To start a specific Linux instance, use:

```bash
wsl -d <instancename> -u <username>
```

---

## Creating and Managing Snapshots  

### Create a Snapshot of the Current Linux Instance

1. Terminate the Linux instance before creating the snapshot 
2. Export the instance to a `.tar` file. For example:

   ```bash
   wsl --export Debian c:\wsl\tarballs\Debian.tar
   ```

   Ensure the target folder (e.g., `C:\wsl\tarballs`) exists beforehand.

### Create a New Instance from an Exported Snapshot

To create a new instance named `DebianInstance` from the exported snapshot

```bash
wsl --import DebianInstance c:\wsl\installed\DebianInstance c:\wsl\tarballs\Debian.tar
```

You can replace `c:\wsl\installed\DebianInstance` with your desired folder.

## Removing a Linux Instance  

To completely remove a Linux distribution from WSL:

```bash
wsl --unregister <distro>
```
