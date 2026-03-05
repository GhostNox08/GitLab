# ![logo](../logo/espidfLogo.png){width=128px height=128px} Installing ESP-IDF Extension on VSCode 

> This guide explains how to install and use **ESP-IDF** on Debian.
> For this tutorial, you wont need permissions to run commands as sudo.

---


## 📌 Prerequisites

You must have Visual Studio Code IDE installed in your development box.

> [!NOTE] 
> The Visual Studio Code is already installed in the workstations of the MackLEAPS facilities.


- [Install Visual Studio Code in a Debian box.](./InstallVSCode-Debian.md)
- [Install Visual Studio Code in a Windows box.](./InstallVSCodeInWindows.md)
- If you are using a Debian 12 (bookworm) box, you will have to [install Python >=3.12](../python/CondaOnDebian.md)

---
## Create directory for ESP project
On your home directory run the following command to create 
```bash
mkdir -p ~/esp
```

## Create the Conda Environment
Before running the commands below, make sure you have followed the [Conda Install tutorial](../python/CondaOnDebian.md)

```bash
conda create -n esp-idf python=3.12 pip cmake ninja git -y
conda activate esp-idf
```

This environment will be used by the ESP-IDF.

---

## Installing Extension in VSCode

1. Open VSCode and go to the Extensions section (`Ctrl + Shift + X`).
2. Install the following extension: ESP-IDF

> [!WARNING] :warning: Attention
> After installing, a setup window might appear. Close it or ignore it for now. Do not continue with the automatic configuration yet.


---


## Downloading ESP-IDF

> [!Important]  
> The command below installs the version that was the most recent at the time this tutorial was written. To ensure you have the newest version, check the [Espressif repository](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/versions.html) and update the version tag if needed.
```bash
cd ~/esp
git clone -b v5.5.2 --recursive https://github.com/espressif/esp-idf.git esp-idf-v5.5.2
cd esp-idf-v5.5.2
```

---

## Installing ESP-IDF Tools

```bash
./install.sh
```

This step installs all required toolchains and creates the internal ESP-IDF Python environment under `.espressif/`.

---

## Configuring the VSCode Extension

Now that everything is installed manually, we need to tell VS Code where to look.

1. Open VS Code.

2. Press F1 (or Ctrl+Shift+P) to open the Command Palette.

3. Type and select: `ESP-IDF: Configure ESP-IDF extension`.

4. Select the option: `USE EXISTING SETUP`.

5. Click "Select ESP-IDF in system."

You will see a window like this: 

![Image1](images/vscode-extensions-espidf-img01.png)


### Fill the paths as follows:

- ESP-IDF Version: You can leave as "Find in your system" or select the exact version.

- ESP-IDF Path: Select the folder where you downloaded esp-idf (if youre following the same paths, it should be here ~/esp/esp-idf-v5.5.2).

- ESP-IDF Tools directory: Path to the .espressif

- Python Path: Select the Python interpreter from your Conda environment.

---

## ✅ Verification
After the configuration is validated, a "Welcome" page will appear.

1. Open Command Palette.

2. Search for ESP-IDF: Open ESP-IDF Terminal.

3. A new terminal should appear. Type the command below:

```bash
idf.py --version
```

If the command is recognized, the setup is complete. If not, check the [Common Issue](#common-issue) section.

---

## Common Issue

When VS Code is opened from outside our conda environment, the integrated terminal **does not inherit** the ESP-IDF settings.

If you see:

```text
idf.py: command not found
```

Or:

```text
Please use idf.py only in an ESP-IDF shell environment.
```

Run the following **inside the VS Code terminal**:

```bash
source ~/esp/esp-idf-v5.5.2/export.sh
```
- Change the path of the `export.sh` file if needed.

---

## 5. Notes

* No system packages or sudo permissions are required
* Do **not** rely on internal `.espressif/python_env/...` paths in documentation

---

## Next Steps
Now that your environment is ready, you can go to the project tutorial: [My First ESP32 Project](LearningPaths/MyFirstEspProject.md)


