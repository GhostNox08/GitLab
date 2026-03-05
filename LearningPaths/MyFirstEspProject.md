# My first Esp32 Project

In this tutorial we will build a very simple Esp32 project using Esp-Idf extension on VsCode.

# Prerequisites

1. VsCode installed ([Windows tutorial](ide/InstallVSCodeInWindows.md), [Debian tutorial](ide/InstallVSCode-Debian.md))
2. Esp-Idf Extension installed ([Windows tutorial](), [Debian tutorial](ide/VSCodeExtensionForESP.md))
3. Esp32 family device
4. Data USB Cable 


> [!Important] This guide continues from the previous ESP-IDF tutorial. 
> Before proceding with the paths below, make sure you followed all the steps presented on the [Esp-Idf setup tutorial]()
--- 
## Creating project

1. Open the Command Palette and select `ESP-IDF: New Project`.

It will lead you to this page:

![Image02](../ide/images/vscode-extensions-espidf-img02.png)


- Choose the appropriate configurations for your project, and click on `Choose Template`.

It will lead you to the window below:

![Image03](../ide/images/vscode-extensions-espidf-img03.png)

- Follow the same paths as the image above and click on `Create Project using the template...`

Now open Command Pallete and search for `ESP-IDF: Open ESP-IDF Terminal`
A new terminal should appear, type the command below on it.

```bash
idf.py --version
```

If the command is recognized, the environment for running the project is complete. If not, check the [Common Issue](#common-issue) section.

---

## Hardware setup 

Before we test our project, we need to ensure that our device is properly set up.
1. Check the port connection for your ESP (micro usb, usb-c...)
2. Find a cable for the respective port.
3. Plug the cable on your ESP and on your computer USB port. You should see an Led light up, that means its successfully connected.

> [!Caution] Attention
> Make sure your cable is a data cable and not a charging-only. In both cases, the Led will light up, but your computer will not recognize if it is a charging-only.

---

## Verifying Connection and Target

Even if you selected the Port and the Chip during project creation, you must ensure VS Code knows which USB Port the board is connected to:

> Connection:
1. Look at the bottom bar of VsCode and search for the Plug icon.
2. When you click, it will show you all the ports avaiable at that moment. 
3. You can either select the specific port you are using, or you can select the "detect" option so the extension auto-detect it.
> Chip Target
1. Look at the bottom blue bar. Click on the Chip icon (or search for ESP-IDF: Set Espressif Device Target on Command Palette
2. Select your specific board model (esp32, esp32s3, esp32c3).

---

## Understanding the Project Structure

Before flashing, it is important to understand the project structure and which files are commonly used during development. In the Explorer view (left side), you will see a folder layout similar to the following:

- `main/`: Directory where the application code is located.
  - `hello_world_main.c`: Main C file containing the application logic.
  - `CMakeLists.txt`: Build instructions for the `main` component.
- `sdkconfig`: Stores project-specific configuration (Wi-Fi credentials, chip frequency, etc.). You modify it through the **idf.py menuconfig**, which is a configuration interface for the project.

---

## Testing the Project

You can now run the following command to build the example project, flashing it into your device and monitoring the serial communication.
```bash
idf.py build flash monitor
```


- `build` -> Build the project dependencies (You dont need the ESP plugged in)
- `flash` -> Flash the project. (You need the ESP plugged in)
- `monitor` -> Display serial output. (You need the ESP plugged in)
> You can check other important commands and their description typing `idf.py`

### Expected Output

If everything is working correctly, you should see:
- The project compiling without errors
- The firmware being flashed to the ESP32
- Serial output appearing in the terminal (logs)

Press `Ctrl + ]` to exit the monitor.

---

## Next Steps

From here, you can:
- Modify the example code
- Enable Wi-Fi or Bluetooth
- Create your own components
- Create a custom Partition Table
- Explore `menuconfig` options

For more details, check the [official ESP-IDF extension documentation](https://docs.espressif.com/projects/vscode-esp-idf-extension/en/latest/index.html).

---

## Common Issue

When VS Code is opened from outside our python environment, the integrated terminal **does not inherit** the ESP-IDF settings.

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


