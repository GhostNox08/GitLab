> [Learning](../README.md)>[Nuts'n Bolts](./README.md)> HTTP and REST
# Introdution 

This PoC Application demonstrates, through a Java implementation, how HTTP communication occurs between a client and a server. 

Understanding this communication allows us to understand how a REST API is implemented.

##

## Prerequesities 

1. Java and Maven configured in your development environment.

    - [Install and configure Java and Maven in a Windows box.](../java/Preparing%20a%20Java%20development%20environment%20on%20Windows.md?ref_type=heads)
    - [Install and configure Java and Maven in a Debian Linux box.](../java/SettingUpDebianBoxForJavaDevelopment.md?ref_type=heads)
    - [Install and configure Java and Maven in a workstation in MackLEAPS facilities.](../java/SettingUpJavaDevelopmentEnvironmentInMackleapsWorkstations.md)

2. Visual Studio Code installed in your development enviromnment with Java and Spring Boot extensions configured.

    - [Install Visual Studio Code in a Windows box.](../ide/InstallVSCodeInWindows.md)
    - [Install Visual Studio Code in a Debian Linux box.](../ide/InstallVSCode-Debian.md)
    - Install Visual Studio Code in a workstation in MackLEAPS facilities. (Not needed, VSCode already installed)
    
3. [Install Visual Studio Code extensions for Java development.](../ide/VSCodeExtensionsForJava.md)


## The HTTP protocol 

The HTTP protocol (HyperText Transfer Protocol) is the text protocol simple very simple.

A client sends a request in text format to a server, and the server returns a response in the same format to the client.

## HTTP Request

An HTTP request is sent by the client.

- Identify the location of a resource.

- Define the HTTP verb or method to be used when accessing the resource.

- Provide request headers (key-value pairs) with additional information that the server may need to process a request.

- Provide a request body with additional data for the server (form parameters, attachments, etc.).

*Structure of URL*

![](images/imgH1.png)

- Protocol: transport scheme used to process and respond to the request
- Host name: identifies the resource server
- Path and query string: identify and customize access to the resource

## HTTP Verbs

- GET – requests a resource at the specified URL
- POST – sends information to the service for processing
- PUT – adds a new resource at the specified URL
- DELETE – removes the resource at the specified URL
- OPTIONS – requests which methods are supported
- HEAD – requests metadata about the request URL

## HTTP Response

An HTTP response is sent by the server.
- It provides the status of the request processing.
- It provides response headers (key–value pairs) about the response.
- It provides a response body with additional data for the client (HTML, XML, JSON, binary data, etc.).
 

The HTTP protocol is a text-based protocol in which the client makes resource requests and the server delivers the requested resource in the response.

- *HTTP GET Request*

![](images/imgH2.png)

- *HTTP POST Request*

![](images/imgH3.png)


- *HTTP PUT Request*

![](images/imgH4.png)


- *HTTP DELETE Request*

![](images/imgH5.png)


- *HTTP 200 Response*

![](images/imgH6.png)


- *HTTP 500 Responde*

![](images/imgH7.png)


- *HTTP 201 Response*

![](images/imgH8.png)

## Creating a Java Project Using Maven

To implement a Java class, compile it, and run it is a simple process that requires only a text editor.

In this tutorial, we present how to create a basic Java project using the Maven dependency manager.

By creating a project with a standard folder structure and dependency management, we prepare the project for collaborative work.

To create the base project, we will use basic Maven features.

The domain of our project will be http.mackleaps.mackenzie.br

The project name (artifactId) will be http-project

- Open a terminal window. On Windows, make sure you are using the Command Prompt and not PowerShell (if you can run the `ls` command in the terminal, you are in PowerShell).

- Open your working directory.

- Run the command:

```
mvn archetype:generate -DgroupId=br.mackenzie.mackleaps.http -DartifactId=http-project -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.5 -DinteractiveMode=false 
```
- Go to the project folder.

```
cd http-project
```

- Run VS Code by opening the current folder.
```
code . 
```
- If the project creation was successful, VSCode will open the project as shown in the following figure.

![](images/imgH9.png)

- The folder structure created for the project is shown in the figure below.

![](images/imgH10.png)

- Note that VS Code displays in a collapsed form the folders that are inside other folders.

![](images/imgH11.png)

- the working directory will always be `src`.

- Only 3 files are created: `App.java`, `AppTest.java`, and the `pom.xml` file.

## The `pom.xml` file

The `pom.xml` file is where all project configuration is defined in Maven. This configuration file contains most of the information needed to compile the project. POM stands for Project Object Model.

If it is necessary to add libraries to the project, this is the file where we specify which libraries are part of the project.

The `pom.xml` file created for the project is the following:

´´´ 
<?xml version="1.0" encoding="UTF-8"?>

<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>br.mackenzie.mackleaps.http</groupId>
    <artifactId>http-project</artifactId>
    <version>1.0-SNAPSHOT</version>

    <name>http-project</name>
    <!-- FIXME change it to the project's website -->
    <url>http://www.example.com</url>

    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <maven.compiler.release>17</maven.compiler.release>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.junit</groupId>
                <artifactId>junit-bom</artifactId>
                <version>5.11.0</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter-api</artifactId>
            <scope>test</scope>
        </dependency>

        <!-- Optionally: parameterized tests support -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter-params</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <pluginManagement>
            <!-- lock down plugins versions to avoid using Maven defaults (may be moved to parent pom) -->
            <plugins>

                <!-- clean lifecycle -->
                <plugin>
                    <artifactId>maven-clean-plugin</artifactId>
                    <version>3.4.0</version>
                </plugin>

                <!-- default lifecycle, jar packaging -->
                <plugin>
                    <artifactId>maven-resources-plugin</artifactId>
                    <version>3.3.1</version>
                </plugin>

                <plugin>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <version>3.13.0</version>
                </plugin>

                <plugin>
                    <artifactId>maven-surefire-plugin</artifactId>
                    <version>3.3.0</version>
                </plugin>

                <plugin>
                    <artifactId>maven-jar-plugin</artifactId>
                    <version>3.4.2</version>
                </plugin>

                <plugin>
                    <artifactId>maven-install-plugin</artifactId>
                    <version>3.1.2</version>
                </plugin>

                <plugin>
                    <artifactId>maven-deploy-plugin</artifactId>
                    <version>3.1.2</version>
                </plugin>

                <!-- site lifecycle -->
                <plugin>
                    <artifactId>maven-site-plugin</artifactId>
                    <version>3.12.1</version>
                </plugin>

                <plugin>
                    <artifactId>maven-project-info-reports-plugin</artifactId>
                    <version>3.6.1</version>
                </plugin>

            </plugins>
        </pluginManagement>
    </build>

</project>

´´´
Since we are using Java 21, change the Java version from 17 to 21 by modifying the tag:

```
<maven.compiler.release>17</maven.compiler.release>
```

to

```
<maven.compiler.release>21</maven.compiler.release>
```

VS Code will compile the project. All artifacts generated during compilation will be placed in a folder called `target`.

## Running the Created Project

When creating the basic project, Maven generated a class called `App` in the package `br.mackenzie.mackleaps.http`. Note that this means an `App.java` file was created in the `http` folder, which is inside the `mackleaps` folder, which is inside the `mackenzie` folder, which is inside the `br` folder, located in the `java` folder within `src`.

This class only has the `main` method implemented. Because it has a `main` method, we can run this class.

In VS Code, simply right-click anywhere inside the class window and select Run Java.

![](images/imgH12.png)

VS Code will execute the class:

![](images/imgH13.png)

We can create another class in the `http` package called `App2` with the following content:

```
package br.mackenzie.mackleaps.http;

public class App2{
    public static void main(String[] args){
        System.out.println("Welcome to MackLeaps");
    }
}
```
By right-clicking and running the class, we get the following output:


![](images/imgH14.png)

## Implementing an HTTP Server

Create a class called `HttpServer` in the `http` package of the project with the following content:

```
package br.mackenzie.mackleaps.http;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.OutputStream;
import java.net.ServerSocket;
import java.net.Socket;
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.Locale;
import java.util.TimeZone;

public class HttpServer {

    public static void main(String[] args) {
        int port = 8080;
        try (ServerSocket serverSocket = new ServerSocket(port)) {
            System.out.println("Servidor está aguardando por conexões na porta " + port);
            while (true) {
                Socket clientSocket = serverSocket.accept();
                trataRequisicao(clientSocket);
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    private static void trataRequisicao(Socket clientSocket) throws IOException {
        System.out.println("###### REQUISIÇÃO RECEBIDA");

        BufferedReader reader = new BufferedReader(
                new InputStreamReader(clientSocket.getInputStream())
        );
        String line;
        while (!(line = reader.readLine()).isBlank()) {
            System.out.println(line);
        }

        String responseBody = "<!DOCTYPE html>"
                + "<html lang=\"en\">"
                + "<head><title>Java HTTP Server</title></head>"
                + "<body><h1>Uma mensagem do servidor Mackleaps para você.</h1></body>"
                + "</html>";

        String date = getServerTime();
        String serverName = "SimpleJavaHTTPServer/1.0";
        String contentType = "text/html; charset=UTF-8";
        String contentLength = String.valueOf(responseBody.length());

        String httpResponse = "HTTP/1.1 200 OK\r\n"
                + "Date: " + date + "\r\n"
                + "Server: " + serverName + "\r\n"
                + "Content-Type: " + contentType + "\r\n"
                + "Content-Length: " + contentLength + "\r\n"
                + "Connection: close\r\n\r\n"
                + responseBody;

        OutputStream outputStream = clientSocket.getOutputStream();
        outputStream.write(httpResponse.getBytes());
        outputStream.flush();
        clientSocket.close();
    }

    private static String getServerTime() {
        SimpleDateFormat dateFormat =
                new SimpleDateFormat("EEE, dd MMM yyyy HH:mm:ss z", Locale.US);
        dateFormat.setTimeZone(TimeZone.getTimeZone("GMT"));
        return dateFormat.format(new Date());
    }

}
```

When executed, this class will create a `ServerSocket` and will wait for connection requests on port 8080.

The call to the `serverSocket.accept()` method is blocking. When a connection request arrives on port 8080, the `ServerSocket` establishes a connection using a `clientSocket`, which must be passed to whoever will handle the request. Normally, the `clientSocket` connection uses high-numbered ports. Port 8080 is used only by the `ServerSocket` to receive connection requests.

In our server, the `clientSocket` (that is, the connection with the requesting client) is passed to the `handleRequest` method.

The `handleRequest` method opens an input byte stream and reads the received bytes line by line, printing their content.

Next, it prepares a text response that first indicates the protocol and version (HTTP/1.1), followed by the response code (200 OK). On the next line, it indicates the date, then the server name, followed by the response content type, and finally the length of the message body (number of bytes) and the indication that the connection will be closed. To this message header, we append the response body. In our example, the response body contains an HTML document; for this reason, the content type sent in the response header is `text/html`.

An output data stream is created on the `clientSocket`, and the response bytes are sent to the requester. Then the socket connection with the client is closed.

To test the created server, run the `HttpServer` class.

![](images/imgH15.png)

In a browser of your choice, open the URL: http://localhost:8080

![](images/imgH16.png)
The browser will make two GET requests to the server.

The server returns a simple HTML document to the browser.

![](images/imgH17.png)

## Implementing an HTTP Client

Create a class called `HttpClient` in the `http` package of the project with the following content:

```
package br.mackenzie.mackleaps.http;

import java.io.*;
import java.net.*;

public class HttpClient {

    public static void main(String[] args) {
        String host = "localhost";
        int port = 8080;
        String path = "/assets";

        try (Socket socket = new Socket(host, port)) {

            // build HTTP GET Request
            String getRequest = "GET " + path + " HTTP/1.1\n";
            getRequest = getRequest + "Host: " + host + "\n";
            getRequest = getRequest + "Accept:text/html,application/json,application/xml\n";
            getRequest = getRequest + "Connection:Close\n";
            getRequest = getRequest + "\n"; // indicate end of request header.

            // Send HTTP GET request
            PrintWriter out = new PrintWriter(socket.getOutputStream(), true);
            System.out.println("Request sent:");
            System.out.println(getRequest);
            out.println(getRequest);

            // Read the response
            System.out.println("Waiting for respponse.");

            BufferedReader in = new BufferedReader(
                    new InputStreamReader(socket.getInputStream())
            );
            String line;
            while ((line = in.readLine()) != null) {
                System.out.println(line);
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

}
```

Run the server and the client.

Server ready, waiting for connection.

![](images/imgH18.png)

The client requests a resource and receives a response.

![](images/imgH19.png)

The server receives the request.

![](images/imgH20.png)
