> [Learning](../README.md)>[Java](./README.md)>Create a Spring Boot Java project


# ![logo](../logo/javaLogo.png) Create a Spring Boot Java Project ![logo](../logo/springbootLogo.png)

In this tutorial you will create a Spring Boot Java project.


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


# Create the Spring Boot Java Project

To create a Spring Boot Java project we will also use Spring Initializr, an online tool that will generate the initial structure of the project.

#### To create the base project

- Open the URL: https://start.spring.io
- Configure the project:
    - Select Maven as the package manager
    - Select Java as the programming language
    - Define and set the following parameters:
        - Group: use your domain
        - Artifact: the module name
        - Name: name of the project
        - Description: free text description of the project
        - Package name: root package of the project
    - Packaging: jar
    - Configuration: properties
    - Java: 21
- Click in ADD DEPENDENCIES and select Spring Web

![Spring Initializr](images/springboot-create-img01.png)



- Click on "GENERATE" and save the `.zip` file in the folder `C:/wks`

- Extract the file in `C:/wks`. In this folder, you can see the initial structure of the project.

![arquivos](images/springboot-create-img02.png)


