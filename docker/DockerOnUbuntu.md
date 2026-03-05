
## Docker Installation

We will install the latest official version.

### Prerequisites:

```bash
sudo apt install apt-transport-https curl
```

### Add the official Docker GPG key

```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

### Configure the Docker Stable repository

This way, updates will be applied.

```
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu/ $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

NOTE: Command created to be executed on Ubuntu Server. Otherwise, edit the URL  
([https://download.docker.com/linux/ubunto](https://download.docker.com/linux/ubunto)) for the Debian distro.

Run the command

```
sudo apt update
```

The Docker repository should be updated

![](images/img1.png)


## Docker Engine Installation on Ubuntu

- Docker-ce: docker engine
- Docker-ce-cli: command line tool – interaction with the Docker Daemon.
- Containerd.io: container runtime that manages the container lifecycle
- Docker-buildx-plugin: docker extension for image builds, mainly for multi-platform builds.
- Docker-compose-plugin: plugin that helps manage applications with multiple containers using a YAML file

```
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## Verify if Docker is properly installed.

```
sudo systemctl is-active docker
```

![](images/img2.png)

## Final validation

```
sudo docker run hello-world
```

![](images/img3.png)



## Enabling non-root users to run Docker commands

To do this, just add the users to the docker group

```bash
sudo usermod -aG docker ${USER}
```

*For the permission change to take effect, it is necessary to log out and log back in to your user.*
