> [Learning](../README.md)>[JavaScript](./README.md)>Setting up a Debian Box for JavaScript development

# ![logo](../logo/javascriptLogo.png) Setting Up a Debian Box For JavaScript Development ![logo](../logo/debianLogo.png)

## Update the Debian installation

```bash
sudo apt update
sudo apt upgrade -y
```

## Installing NVM

NVM (Node Version Manager) is a tool used to manage Node.js installations. Using NVM allows you to install and use different versions of Node.js without needing to manually install and uninstall them.

To install NVM, run the following command:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

After the installation, close your session and log in again.

To verify that NVM was installed correctly, run:

```bash
nvm --version
```

## Installing Node.js

Installing Node.js using NVM is very straightforward.

- Open a command prompt or terminal window.

- Run the following command:

```bash
nvm install 24.12.0
```

- To check the Node.js versions available for use, run:

```bash
nvm list
```

- To set the Node.js version to be used, run:

```bash
nvm use 24.12.0
```

- To verify the Node.js version currently in use, run:

```bash
node --version
```