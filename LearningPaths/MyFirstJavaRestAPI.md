> [Learning](../README.md)>[Learning Paths](./README.md)>My first Java REST API

# My first Java REST API

In this short tutorial we will build a very simple REST API using Spring Boot.

# Prerequisites

1. Java and Maven configured in your development environment.

    - [Install and configure Java and Maven in a Windows box.](../java/Preparing%20a%20Java%20development%20environment%20on%20Windows.md?ref_type=heads)
    - [Install and configure Java and Maven in a Debian Linux box.](../java/SettingUpDebianBoxForJavaDevelopment.md?ref_type=heads)
    - [Install and configure Java and Maven in a workstation in MackLEAPS facilities.](../java/SettingUpJavaDevelopmentEnvironmentInMackleapsWorkstations.md)

2. Visual Studio Code installed in your development enviromnment with Java and Spring Boot extensions configured.

    - [Install Visual Studio Code in a Windows box.](../ide/InstallVSCodeInWindows.md)
    - [Install Visual Studio Code in a Debian Linux box.](../ide/InstallVSCode-Debian.md)
    - Install Visual Studio Code in a workstation in MackLEAPS facilities. (Not needed, VSCode already installed)
    
3. [Install Visual Studio Code extensions for Java development.](../ide/VSCodeExtensionsForJava.md)


# Create the Java project for the API


To create an API with Java, let's use Spring Boot, a Java framework (a set of tools and libraries that simplifies the process of building software). We will also use Spring Initializr, an online tool that will generate the initial structure of the project.

Follow the [instructions to create a Simple Spring Boot JAVA REST API Application](/java/CreateASpringBootJavaProject.md).

Parameters to create the project: 
- Project: Maven
- Language: Java
- Spring Boot: 4.0.x

Project Metadata:
- Group: br.mackenzie.mackleaps
- Artifact: avatar
- Name: avatar
- Description: Sample Project
- Packaging: Jar
- Configuration: YAML
- Java: 21

In dependencies, add **Spring Web**  dependency.


## API Implementation

We will implement a simple REST API, starting with the simplest HTTP verb, GET (retrieval), and then moving on to the more complex verbs: POST (creation/insertion), PUT (update), and DELETE.

### Implementing the HTTP GET verb to list all avatars

To implement the GET verb, follow these steps:

- Open VSCode and open the `avatar` folder.  

![VSCode](LearningPaths/images/imgAPI3.png)

- Create the file `AvatarController.java` inside the folder `avatar/src/main/java/br/mackenzie/mackleaps/avatar` with the following content:

```java
package br.mackenzie.mackleaps.avatar;

import java.util.List;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RequestMapping("/avatar")
@RestController
public class AvatarController {

    @GetMapping
    public List<String> listAvatar() {
        return List.of("Obi wan", "Padawan", "Darth Vader");
    }

}
``` 

- Run the application using the Maven Spring Boot plugin. Click "play" in Maven, `M-avatar->plugins->spring-boot->run`

    Or type following command in the root project `bash`.

```bash
mvn spring-boot:run
```

![Maven](LearningPaths/images/imgAPI4.png)

![Spring run](LearningPaths/images/imgAPI5.png)

## Accessing the implemented GET method in the API

The simplest way to test the GET verb is by using a web browser.

- In your preferred browser, open the URL: http://localhost:8080/avatar. The expected output is the list of characters created in the method.

![Navegador](LearningPaths/images/imgAPI6.png)

Since we will work with other HTTP verbs, we will use the Thunder Client extension installed in your VSCode for testing (the icon is a small thunderbolt).

- In the icon bar on the left side of VSCode, click the Thunder Client icon.

- Click on New Request.

- Select the GET method and enter the URL: http://localhost:8080/avatar

![Method GET](LearningPaths/images/imgAPI7.png)

- Click Send. The expected result for this request is shown in the figure below:

![Result GET](LearningPaths/images/imgAPI8.png)

## Implementing the GET method to retrieve a specific avatar

We will implement a retrieval method that receives the avatar's name as a parameter.

- Edit the `AvatarController.java` file by adding the lines related to the new method:


```java
package br.mackenzie.mackleaps.avatar;

import java.util.List;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RequestMapping("/avatar")
@RestController
public class AvatarController {

    @GetMapping
    public List<String> listAvatar() {
        return List.of("Obi wan", "Padawan", "Darth Vader");
    }

    @GetMapping("/{name}")
    public String readAvatar(@PathVariable String name) {
        return name;
    }

}
```

## Access to the GET method to query a specific avatar

Reload your spring-boot application.

Since we are still using the GET method, we can test it using the browser or Thunder Client.

- In your preferred browser, open the URL: http://localhost:8080/avatar/mandalorian

![Mandalorian](LearningPaths/images/imgAPI9.png)

- In Thunder Client, create a new request using the GET verb with the URL http://localhost:8080/avatar/mandalorian

![GET Mandalorian](LearningPaths/images/imgAPI10.png)

## Implementation of the POST method to create a new avatar

We will implement a method using the HTTP POST verb to create a new avatar.

- Edit the file AvatarController.java by adding the lines related to the new method:

```java
package br.mackenzie.mackleaps.avatar;

import java.util.List;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RequestMapping("/avatar")
@RestController
public class AvatarController {

    @GetMapping
    public List<String> listAvatar() {
        return List.of("Obi wan", "Padawan", "Darth Vader");
    }

    @GetMapping("/{name}")
    public String readAvatar(@PathVariable String name) {
        return name;
    }

    @PostMapping
    public String createAvatar(@RequestBody String name) {
        return "Avatar " + name + " created.";
    }

}
```

## Access to the POST method for creating an avatar

The HTTP POST verb uses parameters that we send in the body of the HTTP request. To test the implemented method, we will use Thunder Client.

- Reload your spring-boot application.

- In Thunder Client, create a new request; the verb used must be POST and the URL: http://localhost:8080/avatar

- Select the Body tab and then the Text tab; in the content, add the name of the new avatar – in the example, han.

![Method POST](LearningPaths/images/imgAPI11.png)

- Click Send

![Result POST](LearningPaths/images/imgAPI12.png)

## Implementation of the PUT method to modify the avatar

We will implement a method using the HTTP PUT verb to update a given avatar.

- Edit the file `AvatarController.java` by adding the lines related to the new method:


```java
package br.mackenzie.mackleaps.avatar;

import java.util.List;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RequestMapping("/avatar")
@RestController
public class AvatarController {

    @GetMapping
    public List<String> listAvatar() {
        return List.of("Obi wan", "Padawan", "Darth Vader");
    }

    @GetMapping("/{name}")
    public String readAvatar(@PathVariable String name) {
        return name;
    }

    @PostMapping
    public String createAvatar(@RequestBody String name) {
        return "Avatar " + name + " created.";
    }

    @PutMapping("/{name}")
    public String updateAvatar(
            @PathVariable String name,
            @RequestBody String newName) {
        return "Avatar " + name + " updated to " + newName;
    }

}
```

## Access to the PUT method for modifying an avatar

The HTTP PUT verb uses parameters that we send in the body of the HTTP request. To test the implemented method, we will use Thunder Client.

- Reload your spring-boot application.

- In Thunder Client, create a new request; the verb used must be PUT and the URL: http://localhost:8080/avatar/padawan

- Select the Body tab and then the Text tab; in the content, add the new name of the avatar padawan – for example, luke.

![Method PUT](LearningPaths/images/imgAPI13.png)

- Click Send

![Result PUT](LearningPaths/images/imgAPI14.png)


## Implementation of the DELETE method to remove an avatar

We will now implement the DELETE method to remove a given avatar from our records.

- Edit the file `AvatarController.java` by adding the lines related to the new method:


```java
package br.mackenzie.mackleaps.avatar;

import java.util.List;

import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RequestMapping("/avatar")
@RestController
public class AvatarController {

    @GetMapping
    public List<String> listAvatar() {
        return List.of("Obi wan", "Padawan", "Darth Vader");
    }

    @GetMapping("/{name}")
    public String readAvatar(@PathVariable String name) {
        return name;
    }

    @PostMapping
    public String createAvatar(@RequestBody String name) {
        return "Avatar " + name + " created.";
    }

    @PutMapping("/{name}")
    public String updateAvatar(@PathVariable String name, @RequestBody String newName) {
        return "Avatar " + name + " updated to " + newName;
    }

    @DeleteMapping("/{name}")
    public String deleteAvatar(@PathVariable String name) {
        return "Avatar " + name + " removed.";
    }

}

```

## Access the DELETE method to remove an avatar

To test the implemented method, we will use Thunder Client.

- Reload your spring-boot application.

- In Thunder Client, create a new request; the DELETE verb must be used and the URL: http://localhost:8080/avatar/padawan

![Method DELETE](LearningPaths/images/imgAPI15.png)

- Click on Send

![Result DELETE](LearningPaths/images/imgAPI16.png)
