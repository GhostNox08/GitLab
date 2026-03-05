> [Learning](../README.md)>[Virtualization](./README.md)>Docker on Debian Linux

# ![logo](../logo/dockerLogo.png) Install Docker on Debian Linux 

This tutorial teaches you how to install Docker on Linux (Debian).

## Update/Upgrade Linux

```bash
sudo apt update
sudo apt upgrade
```

## Remove previous docker installations

```bash
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-doc podman-docker containerd runc | cut -f1)
```

## Include Docker package repo in Debian package manager

### Install needed tools

```bash
sudo apt install ca-certificates apt-transport-https curl gpg
```

### Add Docker repo in Debian package manager

Add Docker´s official GPG key

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Add the docker repository to apt sources:

```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

Reload repository listing.

```bash
sudo apt update
```

Check if the following Docker repo are present

* https://download.docker.com/linux/debian bookworm InRelease
* https://download.docker.com/linux/debian bookworm/stable amd64 Packages

## Install Docker

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin 
```

Check docker installation

```bash
sudo systemctl is-active docker
```

Allow current user to run Docker commands

```bash
sudo usermod -aG docker ${USER} 
```

Log in to the new docker group 

```bash 
newgrp docker
```

The user session must be **reinitiated** to load the new configuration

## Test Docker installation

```bash
sudo docker run hello-world
```
