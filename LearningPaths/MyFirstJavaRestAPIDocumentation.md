> [Learning](../README.md)>[Learning Paths](./README.md)>Using OpenAPI

# Using OpenAPI to document the REST API

In this short tutorial we will improve our REST API taking steps to define the data model, document the API and provide error messages when things goes wrong.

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

4. [Build a simple REST API in Java using Spring Boot](./MyFirstJavaRestAPI.md)


# Using the OpenAPI

Including the OpenAPI is simple as adding a new dependency (springdoc-openapi-starter-webmvc-ui) in the pom.xml file of the project.

```bash
<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webmvc</artifactId>
		</dependency>

		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webmvc-test</artifactId>
			<scope>test</scope>
		</dependency>

		<dependency>
    		<groupId>org.springdoc</groupId>
    		<artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    		<version>2.8.5</version>
		</dependency>
		
	</dependencies>
```

Execute your spring-boot application and open in your browser [http://localhost:8080/v3/api-docs](http://localhost:8080/v3/api-docs).

You will see the description (documentation) of the published API in json format.

You can access the same documentation in YAML opening the url [http://localhost:8080/v3/api-docs.yaml](http://localhost:8080/v3/api-docs.yaml)


# Using Swagger

The package that installs the OpenAPI also make available Swagger. This resource is very usefull to test REST APIs. To access Swagger, open the URL [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html).

In this interface you can set parameters and call the API endpoints.



