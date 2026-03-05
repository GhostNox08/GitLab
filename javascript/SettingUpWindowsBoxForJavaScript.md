> [Learning](../README.md)>[JavaScript](./README.md)>Setting up a Windows Box for JavaScript development

# ![logo](../logo/javascriptLogo.png) Setting Up a Windows Box For JavaScript Development ![logo](../logo/debianLogo.png)

## Installing NVM for Windows

NVM (Node Version Manager) for Windows is a tool used to manage Node.js installations. Using NVM allows you to install and use different versions of Node.js without needing to install and uninstall them manually.

To use NVM, you must first uninstall any existing Node.js installation that may be present on your Windows machine.

- Download the NVM for Windows installer.
- Run the installer using the default settings.

To verify the NVM installation:

- Open a Command Prompt window.
- Run the command:

```bash
nvm -version
```

- The expected output of this command execution is:

![](./images/win-img01.png)

## Installing Node.js

Installing Node.js using NVM for Windows is very straightforward.

- Open a Command Prompt window.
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

- To verify the Node.js version currently in use, run:

```bash
node --version
```

![](./images/win-img02.png)