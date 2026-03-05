> [Learning](../README.md)>[Java](./README.md)>Create a Java project using Maven

# ![logo](../logo/javaLogo.png) Create a Java project using Maven ![logo](../logo/mavenLogo.png)

In this tutorial you will create a Java project using Maven.


# Prerequisites

1. Java and Maven configured in your development environment.

    - [Install and configure Java and Maven in a Windows box.](./Preparing%20a%20Java%20development%20environment%20on%20Windows.md?ref_type=heads)
    - [Install and configure Java and Maven in a Debian Linux box.](./SettingUpDebianBoxForJavaDevelopment.md?ref_type=heads)
    - [Install and configure Java and Maven in a workstation in MackLEAPS facilities.](./java/SettingUpJavaDevelopmentEnvironmentInMackleapsWorkstations.md)

2. Visual Studio Code installed in your development enviromnment.

    - [Install Visual Studio Code in a Windows box.](../ide/InstallVSCodeInWindows.md)
    - [Install Visual Studio Code in a Debian Linux box.](../ide/InstallVSCode-Debian.md)
    - Install Visual Studio Code in a workstation in MackLEAPS facilities. (Not needed, VSCode already installed)
    
3. [Install Visual Studio Code extensions for Java development.](../ide/VSCodeExtensionsForJava.md)


# Create a project

To create a project using Maven, we must inform some data:

- application domain: e.g br.mackenzie.mackleaps.app-domain (groupId)
- project name: e.g. my-app (artifactId)

Open a terminal window (or command prompt, in Windows) and execute the command:

```bash
mvn archetype:generate -DgroupId=br.mackenzie.mackleaps.app-domain -DartifactId=my-app -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.5 -DinteractiveMode=false
```

This command will create a folder my-app with the pom.xml file (project object model) and the appropriate folder structure.

To open the project in VSCode, in the terminal window (or in the command prompt) navigate into the project folder and type:

```bash
code .
```