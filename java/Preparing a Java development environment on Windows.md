> [Learning](../README.md)>[Java](./README.md)>Preparing a Java development environment on Windows


# ![logo](../logo/javaLogo.png)  Preparing a Java development environment on Windows ![logo](../logo/windowsLogo.png)

## Java development environment

For backend development, the technologies and frameworks used will be from the Java ecosystem. At the time this tutorial was written, Java version 21 LTS was used. The preferred distribution is Temurin.

## Java SDK installation

#### JAVA SDK

The Java SDK (Software Development Kit) is a set of tools used to develop Java applications. In short, the JAVA SDK is required to create, compile, and run Java programs.

#### To install Java on your Windows machine

1. Download the installer for [Java SDK 21 LTS Temurin](https://adoptium.net/pt-BR/download?link=https%3A%2F%2Fgithub.com%2Fadoptium%2Ftemurin21-binaries%2Freleases%2Fdownload%2Fjdk-21.0.9%252B10%2FOpenJDK21U-jdk_x64_windows_hotspot_21.0.9_10.msi&vendor=Adoptium)

2. Run the installer. Accept the default settings.

#### To test the Java SDK installation on your Windows machine.

1. Open a new Command Prompt window

2. Run the command:

> java -verison

3. Run the command

> javac -version

#### The expected output after the installation and execution of the commands is shown in the figure below.

![figure](images/win-cmd1.png)

## Maven Installation

#### Maven

Maven is a widely used Java package manager and is required for any project of at least minimal size.

#### To install Maven

- **Create a folder `C:/Apps` on your hard drive.**

- **Download the Maven zip package from the [Apache website](https://dlcdn.apache.org/maven/maven-3/3.9.12/binaries/apache-maven-3.9.12-bin.zip) and save it in this folder `C:/Apps`**



![img1](images/win-img1.png)



- **Right-click and select "Extract All" from the menu.**

![img2](images/win-img2.png)

- **In the window that opens, set the folder where the extracted files will be placed and click Extract.**

![img3](images/win-img3.png)

- **The files will be extracted to the chosen folder.**

![img4](images/win-img4.png)

- **Click the Windows button, type “Edit the system environment variables,” and open the application.**

![img5](images/win-img5.png)

- **In the Advanced tab, click Environment Variables...**

![img6](images/win-img6.png)

- **In System variables, click New to create a new variable. Name the variable MAVEN_HOME and set its value to the path of the Maven directory, in this example: C:\Apps\apache-maven-3.9.12**

![img7](images/win-img7.png)

- **Still in the System variables area, select the Path variable and click Edit**

![img8](images/win-img8.png)

- **In the Path variable edit screen, click New and add %MAVEN_HOME%\bin to the list.**

![img9](images/win-img9.png)        

![img10](images/win-img10.png)

- **Click Ok to save the changes.**

#### To test the Maven installation:     

- **Open a new Command Prompt window.** 

- **Run the command:**

> mvn -version

**The expected output after the installation and execution of the command is shown in the figure below.**

![img11](images/win-img11.png)
