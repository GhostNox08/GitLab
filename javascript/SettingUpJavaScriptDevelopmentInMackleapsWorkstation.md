> [Learning](../README.md)>[JavaScript](./README.md)>Installing NVM for Debian in Mackleaps Workstation

# ![logo](../logo/javascriptLogo.png) Install and configure JavaScript in Mackleaps workstations !![logo](../logo/mackleapsLogo.png)

## Installing NVM for Debian in Mackleaps Workstation

NVM (Node Version Manager) is a tool for managing Node.js installations. Using NVM allows you to select and use different versions of Node.js without needing to install and uninstall them.

To install NVM run the command:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash 
```

After the installation, close the session and log in again.

To verify the installation, run the command:

```bash
nvm -version
```

## Node.js installation

Installing Node.js using NVM is greatly simplified.

- Open a command prompt or terminal window.
- Run the command:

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

- To verify the Node.js version currently in use, run the command:

```bash
node --version
```
