> [Learning](../README.md)>[Java](./java/README.md)>Setting up a Debian Box for Java development


# ![logo](../logo/javaLogo.png) Setting Up a Debian Box For Java Development ![logo](../logo/debianLogo.png)

To develop in Java some tools are needed, and this tutorial will help you to set your development environment to work with Java.

It is suposed that you are with a functional Debian installation. If you are a Windows user, follow the tutorial that configure a Debian instance on WSL.

In this tutorial the Java Development Kit and the Maven dependency manager tool will be installed.

In order to keep control and easy management of many versions we will setup the SDKMan tool also.

## Update the Debian installation

```
sudo apt update
sudo apt upgrade -y
```

## Install SDKMan

```
curl -s "https://get.sdkman.io" | bash 
```

After the successful installation of SDKMan, the following command must be executed

```
source ~/.sdkman/bin/sdkman-init.sh
```

Test the SDKMan installation executing the commands

```
sdk help
sdk version
```

## JDK install

We will use the Java Development Kit supported by the Eclipse Foundation, the Temurin JDK.

To check the available versions of the JDK for use with SDKMan execute the command. Press 'Q' to exit.

```
sdk list java
```

To install Temurin version 21.0.9 execute the command:

```
sdk install java 21.0.9-tem
```

Running again the command
```
sdk list java
```
it shows that Temurin 21.0.9 is installed.

It is possible to install as many versions of the jdk as you want.

After the successful installation of the desired java jdk, the following command must be executed

```
source ~/.sdkman/bin/sdkman-init.sh
```

### Set the jdk version in use

To check the jdk version in use run the command below
```
sdk current java
```

To set a specific jdk version for use, run the command
```
sdk use java 21.0.9-tem
```

To set the default jdk version for use, run the command
```
sdk default java 21.0.9-tem
```

To check the jdk and jre version in use run the commands
```
javac --version
java --version
```

## Maven Install

To check the available versions of Maven for use with SDKMan execute the commands (Press 'Q' to exit):

```
sdk list maven
```
To install the version 3.9.12 

```
sdk install maven 3.9.12 
```

To check the installed versions of maven run the command

```
sdk list maven
```
It will show that maven version 3.9.12 is installed.

You may install as many versions of maven as you desire with SDKMan.

After the successful installation of the desired maven versions, the following command must be executed

```
source ~/.sdkman/bin/sdkman-init.sh
```

### Set the Maven version in use

To check the maven version in use run the command below
```
sdk current maven
```

To set a specific maven version for use, run the command
```
sdk use maven 3.9.12
```

To set the default maven version for use, run the command
```
sdk default maven 3.9.12
```


```
sdk current maven
```

To check the maven installation run the command
```
mvn --version
```

