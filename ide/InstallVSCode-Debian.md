> [Learning](../README.md)>[IDE](./README.md)>Install Visual Studio Code in Debian Linux


# ![logo](../logo/codeLogo.png) Install Visual Studio Code in Debian Linux ![logo](../logo/debianLogo.png)


> **IMPORTANT** to follow the instructions presented here your user must have permissions to run comands as sudo. 

To install Visual Studio Code in Debian linux execute the following commands

Add the microsoft package repository to the package manager update list. 

```bash
sudo echo "code code/add-microsoft-repo boolean true" | sudo debconf-set-selections
sudo wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -D -o root -g root -m 644 packages.microsoft.gpg /etc/apt/keyrings/packages.microsoft.gpg
sudo echo "deb [arch=amd64,arm64,armhf signed-by=/etc/apt/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" |sudo tee /etc/apt/sources.list.d/vscode.list > /dev/null
sudo rm -f packages.microsoft.gpg
```

Update package manager repository list

```bash
sudo apt update -y
```

Install vscode with package manager.

```bash
sudo apt install -y code
```

To test the install execute the command in terminal window:

```bash
code
```
