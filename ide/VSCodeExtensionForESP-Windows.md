# ![logo](../logo/espidfLogo.png){width=128px height=128px} Installing ESP-IDF Extension on VSCode 

> This guide explains how to install and use **ESP-IDF** on Windows.


## 📌 Prerequisites

- Visual Studio Code: Ensure you have VS Code installed.
    - [Install Visual Studio Code in a Windows box.](ide/InstallVSCodeInWindows.md)

## Installing Extension in VSCode

1. Open VSCode and go to the Extensions section (Ctrl + Shift + X).
2. Install the following extension: `ESP-IDF`

## Downloading ESP-IDF

Unlike the Debian setup, Windows does not require any additional prerequisites. The installation step handles everything automatically.

1. Press F1 (or Ctrl+Shift+P) to open the`Command Palette`.

2. Type and select: `ESP-IDF: Configure ESP-IDF extension.`

3. Select the option: `EXPRESS`

You will see this window:

![Image1](images/vscode-extensions-espidf-img04.png){width=800px height=800px}

### Fill the paths as follows:

- **Download Server:** 
    - Espressif: Faster speed in China using Espressif download servers.
    - Github: Using GitHub release links.

- **ESP-IDF Version:** Select a specific version to download or use the `Find ESP-IDF in your system` to search for an existing ESP-IDF directory.

- **ESP-IDF Directory Path:** This is where the framework code lives.

- **ESP-IDF Tool Path:** This is where the compilers and tools are, defaults to `%USERPROFILE%\.espressif` on Windows

Click "Install" to begin downloading and installing ESP-IDF and Tools.

## ✅ Verification
After the configuration is validated, a "Welcome" page will appear.

1. Open Command Palette.

2. Search for ESP-IDF: Open ESP-IDF Terminal.

3. A new terminal should appear. Type the command below:

```bash
idf.py --version
```

If the command returns v5.5.2 (or the installed version), the setup is complete.

## Next Steps
Now that your environment is ready, you can go to the project tutorial: [My First ESP32 Project](LearningPaths/MyFirstEspProject.md)
