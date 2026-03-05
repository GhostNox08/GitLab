> [Learning](../README.md)>[Java](./README.md)>LeapsReport Back-end with Java and JPA

# LeapsReport Back-end with Java and JPA

This tutorial describes the backend development of the LeapsReport project using Spring Boot, JPA, and MariaDB.

Check the LeapsReport front-end development in: [My First Vue.js Frontend](./MyFirstVueFrontend.md).

## Prerequisites

Before starting, make sure the following tools are installed and properly configured in your environment:

- [Java and maven installed and configured in your environment](./java/README.md)
- [Docker installed](../docker/Docker%20on%20Ubuntu.md)

## Technologies Used

| Software/Hardware  | Operating System      |
| ------------------ | --------------------- |
| Java 21            | Windows, macOS, Linux |
| Command Line       | Windows, macOS, Linux |
| Visual Studio Code |                       |
| Docker             | macOS, Linux          |
| Thunder Client (extension VS code)   |      |

## Solution Achitecture

In this tutorial we will evolve the implementation of the Java REST API to persist information in a Database Management System (DBMS). A DBMS manages databases that are comprised by tables. Those tables has columns (fields) and each record is persisted as rows in those tables.

The DBMS we are goint to use is MariaDB, the open source fork from MySQL.
The backend application (the REST API) is a Java application developed using Spring Boot and Maven.
The frontend application (The SPA - Single Page Application) is a JavaScript application developed using Vue.js and runs in the client Browser.

In this tutorial, we will use container images to deploy the application.

```plantuml
@startuml
scale 0.7

node debianBox{
  node docker {
     node container1{
        [LeapsReport.jar] as LR
     }
     node container2{
        node MariaDB{
            artifact "DB_TEST" as DT
        }
     }
  }
}

LR -- DT

node Client {
    node browser{
       artifact "SPA" as SPA
    }
}

SPA -- LR

@enduml
```

## Creating the Java Backend Application using maven and Spring Boot

The first step to create a backend application using Java and Spring Boot is to generate the project. For this, we will use [Spring Initializr](https://start.spring.io/).

Parameters to create the project: 
- Project: Maven
- Language: Java
- Spring Boot: 4.0.1
Project Metadata:
- Group br.mackenzie.mackleaps
- Artifact: LeapsReport
- Name: LeapsReport
- Description: Janitor Project
- Packaging: Jar
- Configuration: Properties

Select the following dependencies:

- Spring Web
- Spring Data JPA
- MariaDB Driver

For more details about Spring project initialization, refer to: [Create a Spring Boot Java Project](../java/CreateASpringBootJavaProject.md).

After generating the project, a ZIP file will be downloaded to your machine. Unzip it and open the project in VS Code.

Make sure you have the required VS Code extensions for Java backend development by following this guide: [Install Visual Studio Code Extensions for Java Development](../ide/VSCodeExtensionsForJava.md).

### Project Structure

At this stage, the project contains the following files and folders:

- `pom.xml`: main configuration file, defining the project metadata, dependencies, and plugins.

- `mvnw.cmd` and `mvnw`: Maven wrapper scripts.

- `src`: main project folder, which contains:

    - `src/main/java/br/mackenzie/LeapsReport`: application source code.

    - `src/main/resources/`: contains configuration files (`application.properties`).

Inside `src/main/java/br/mackenzie/LeapsReport` directory, create the following package structure:

- `controller`: handles HTTP requests and application flow.

- `service`: contains the business logic.

- `entity`: JPA entities representing database tables.

- `repository`: interfaces for data persistence.

After creating these folders, the project structure will be similar to:

```
LeapsReport/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── br/mackenzie/mackleaps/LeapsReport/
│   │   │       ├── controller/
│   │   │       ├── entity/
│   │   │       ├── repository/
│   │   │       ├── service/
│   │   │       └── LeapsReportApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── .gitignore
└── pom.xml
```

The database will contain only two tables initially, following this model:

![](./images/spring-jpa-img14.png)

### Docker Configuration

The application uses two Docker containers:

- Java backend application
- MariaDB database

#### Dockerfile

Create a file with the exact name: `Dockerfile` in the project root: `LeapsReport/Dockerfile`.
> [!caution]
> Create the file without an extension.

```dockerfile
FROM maven:3.9.6-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean install -DskipTests

FROM eclipse-temurin:21-jdk-alpine
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "app.jar"]
```

This file defines the steps required to build and run the backend application as a Docker image.

#### Docker Compose

Create `docker-compose.yaml` file in the root: `LeapsReport/docker-compose.yaml`.

```yaml
services:
  mariadb:
    image: mariadb
    container_name: mariadb
    environment:
      MARIADB_ROOT_PASSWORD: passwd
      MARIADB_USER: mariadbuser
      MARIADB_PASSWORD: userpasswd
      MARIADB_DATABASE: db_test
    ports:
      - "3306:3306"
    restart: unless-stopped
    volumes:
      - /TEMP/julia/mariadb/volume/mariadb:/var/lib/mysql

  backend:
    image: backend
    build: .
    restart: unless-stopped
    ports:
      - "8081:8081"
    depends_on:
      - mariadb
```

The `docker-compose.yaml` file defines and manages a multi-container environment.

#### Running the Application

To start the containers, run in the command line:

```bash
docker compose up -d
```

To stop the containers:

```bash
docker compose down
```

If you need to rebuild the backend image, remove the old image and start again:

```bash
docker rmi backend
docker compose up -d
```

### Properties

When you create a Spring Boot project using Spring Initializr, it generates by default a file named `application.properties` or `application.yml` in the `src/main/resources/` directory. If your project uses `application.yml`, rename it to `application.properties`.

Add the following content to your `application.properties` file:

```
server.port=8081
spring.application.name=LeapsReport

spring.datasource.url=jdbc:mariadb://mariadb:3306/db_test
spring.datasource.username=mariadbuser
spring.datasource.password=userpasswd
spring.datasource.driver-class-name=org.mariadb.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update 
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MariaDBDialect
```

### User Management

#### Creating a User

To create a user, we need to send a POST request containing the user information. If you are not familiar with the HTTP methods, refer to the HTTP and REST tutorial: [HTTP and Rest](../nutsnbolts/HTTPandREST.md).

First, create a file named `UserController.java` in the `controller` folder:

```java
package br.mackenzie.mackleaps.LeapsReport.controller;

import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import br.mackenzie.mackleaps.LeapsReport.entity.User;
import br.mackenzie.mackleaps.LeapsReport.service.UserService;

@RestController
@RequestMapping("/user")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @PostMapping
    public User createUser(@RequestBody User newUser) {
        return userService.createUser(newUser);
    }
}
```

At this point, the code will not compile because the `UserService` has not been created. However, by analyzing the file content, we can observe the following:

- `@RestController` defines the class as a REST controller.
- `@RequestMapping("/user")` defines the base URL path.
- The service is injected through the constructor.

Next, create `UserService.java` file in the `service` package:

```java
package br.mackenzie.mackleaps.LeapsReport.service;

import org.springframework.stereotype.Service;

import br.mackenzie.mackleaps.LeapsReport.entity.User;
import br.mackenzie.mackleaps.LeapsReport.repository.UserRepository;

@Service
public class UserService {

    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public User createUser(User newUser) {
        return userRepository.save(newUser);
    }
}
```

The `save()` method provided by JPA handles the database insertion automatically, and the `@Service` annotation indicates that this class is a service component.

Now, create `User.java` in the `entity` folder:

```java
package br.mackenzie.mackleaps.LeapsReport.entity;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "TB_USER")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String avatarSrc;

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getAvatarSrc() {
        return avatarSrc;
    }

    public void setAvatarSrc(String avatarSrc) {
        this.avatarSrc = avatarSrc;
    }
}
```

This entity represents the `tb_user` table, with an auto-increment ID and its corresponding getters and setters.

Create `UserRepository.java` in the `repository` package:

```java
package br.mackenzie.mackleaps.LeapsReport.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import br.mackenzie.mackleaps.LeapsReport.entity.User;

@Repository
public interface UserRepository extends JpaRepository<User, Long> {

}
```

This interface provides built-in JPA methods such as save, findAll, and findById.

For a complete list, refer to the official documentation: [JPA Query methods](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html).

Rebuild and restart the Docker containers, then test the endpoint using Thunder Client extension. To create a new user, send the following request:

![](./images/spring-jpa-img01.png)

A 200 status code indicates that the user was successfully created.

#### Listing all Users

To retrieve all users, add the following method to `UserController`:

```java
@GetMapping("/")
public List<User> getUsers() {
    return userService.getUsers();
}
```

Next, add the corresponding method to `UserService`:

```java
public List<User> getUsers() {
    return userRepository.findAll();
}
```

Add the lib in both archives:
```java
import java.util.List;
```

In the service layer, the `findAll()` method is used to return a list containing all records from the corresponding database table.

No changes are required in the entity or repository layers.

Finally, `rebuild and restart the Docker containers` to apply the changes, then create a new request in Thunder Client to test the endpoint:

![](./images/spring-jpa-img02.png)

#### Updating a User

To update an existing user, add the following method to `UserController`:

```java
@PutMapping("/{id}")
public User updateUser(@PathVariable Long id, @RequestBody User updatedUser) {
    return userService.updateUser(id, updatedUser);
}
```

Next, add the corresponding method to `UserService`:

```java
public User updateUser(Long id, User updatedUser) {
    try {
        Optional<User> user = userRepository.findById(id);
        if(!user.isPresent()) {
            throw new RuntimeException("User not found with id: " + id);
        }

        user.get().setAvatarSrc(updatedUser.getAvatarSrc());
        user.get().setName(updatedUser.getName());

        return userRepository.save(user.get());
    } catch (Exception e) {
        throw new RuntimeException("Something went wrong while updating user");
    }
}
```

Add also lib `java.util.Optional` to `UserService`:
```java
import java.util.Optional;
```

In this method, the service first checks whether the user exists by calling the `findById()` method. This JPA method returns an Optional, indicating that the result may or may not be present. The `isPresent()` method is used to verify whether a user was found, and if so, the `get()` method is called to access the retrieved entity.

Finally,`rebuild and restart the Docker containers` to apply the changes, create a new request in Thunder Client to update the user:

![](./images/spring-jpa-img08.png)

#### Deleting a user

To delete a `User`, add the following method inside the `UserController` file:

```java
@DeleteMapping("/{id}")
public void deleteUser(@PathVariable Long id) {
    userService.deleteUser(id);
}
```

This endpoint receives the user ID as a path variable (a dynamic value that is part of the URL path) and delegates the deletion logic to the service layer.

Next, add the following method to `UserService`:

```java
public void deleteUser(Long id) {
    try {
        if(!userRepository.existsById(id)) {
            throw new RuntimeException("User not found with id: " + id);
        }
        userRepository.deleteById(id);
    } catch (Exception e) {
        throw new RuntimeException("Something went wrong while deleting user");
    }
}
```

The behavior of this method is similar to the update operation. First, it checks whether a user with the given ID exists in the database using the `existsById()` method. If the user does not exist, an exception is thrown. If the user exists, the `deleteById()` method is called to remove the user from the database.

To test the delete operation, first create a new user:

![](./images/spring-jpa-img05.png)

Then, delete the newly created user:

![](./images/spring-jpa-img06.png)

Finally, send the Get Users request again to verify that the user has been removed:

![](./images/spring-jpa-img07.png)

> [!TIP] :bulb: Tip
> In a real application, it is recommended not to delete records from database tables, as keeping historical data is often important.  
> Instead of deleting records, a common alternative is to add a column that indicates whether a row is active or inactive.

### Report Management

#### Creating a Report

When creating a new report, the front end only needs to send simple data, such as the report text and the ID of the user who created it.

```json
{
  "userId": 1,
  "report": "server out of service"
}
```

To handle this request, we create a Data Transfer Object (DTO) containing only the data required from the front end and then map the DTO content to an entity.

Create a folder called `dto` in the `/src/main/java/br/mackenzie/mackleaps/LeapsReport/` directory and add a `CreateReportDTO.java` file with the content:

```java
package br.mackenzie.mackleaps.LeapsReport.dto;

public class CreateReportDTO {
    private Long userId;
    private String report;

    public Long getUserId() {
        return userId;
    }
    public String getReport() {
        return report;
    }
}
```

> [!NOTE] :clipboard: Why use DTOs?
>
> - Transfer data between different layers of an application
> - Combine information from multiple entities
> - Prevent exposing internal entity structures directly to the client
> - Improve clarity and maintainability of API responses

Next, create `ReportController.java` in the controller package receiving the `CreateReportDTO`:

```java
package br.mackenzie.mackleaps.LeapsReport.controller;

import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import br.mackenzie.mackleaps.LeapsReport.entity.Report;
import br.mackenzie.mackleaps.LeapsReport.service.ReportService;
import br.mackenzie.mackleaps.LeapsReport.dto.CreateReportDTO;

@RestController
@RequestMapping("/report")
public class ReportController {

    private final ReportService reportService;

    public ReportController(ReportService reportService) {
        this.reportService = reportService;
    }

    @PostMapping
    public Report createReport(@RequestBody CreateReportDTO newReport) {
        return reportService.createReport(newReport);
    }

}
```

Then, create `ReportService.java` in the service package:

```java
package br.mackenzie.mackleaps.LeapsReport.service;
import java.util.Optional;

import org.springframework.stereotype.Service;

import br.mackenzie.mackleaps.LeapsReport.dto.CreateReportDTO;
import br.mackenzie.mackleaps.LeapsReport.entity.Report;
import br.mackenzie.mackleaps.LeapsReport.entity.User;
import br.mackenzie.mackleaps.LeapsReport.repository.ReportRepository;
import br.mackenzie.mackleaps.LeapsReport.repository.UserRepository;

@Service
public class ReportService{
    private final UserRepository userRepository;
    private final ReportRepository reportRepository;

    public ReportService(UserRepository userRepository, ReportRepository reportRepository) {
        this.userRepository = userRepository;
        this.reportRepository = reportRepository;
    }

    public Report createReport(CreateReportDTO dto){
        try {
            Optional<User> user = userRepository.findById(dto.getUserId());

            if (!user.isPresent()){
                throw new RuntimeException("User not found");
            }

            Report report = new Report();
            report.setReport(dto.getReport());
            report.setUser(user.get());

            return reportRepository.save(report);
        } catch (Exception e) {
            throw new RuntimeException("Something went wrong");
        }
    }
}
```

In this service method, the application searches for a user using the `userId` provided in the DTO. If the user exists, a new `Report` entity is created and associated with that user.

Create `Report.java` in the entity package:

```java
package br.mackenzie.mackleaps.LeapsReport.entity;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.Table;

@Entity
@Table(name = "TB_REPORT")
public class Report {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne
    @JoinColumn(name = "user_id")
    private User user;

    private String report;

    public Long getId() {
        return id;
    }

    public String getReport() {
        return report;
    }

    public void setReport(String report) {
        this.report = report;
    }

    public User getUser() {
        return this.user;
    }

    public void setUser(User user) {
        this.user = user;
    }

}
```

The `@ManyToOne` and `@JoinColumn` annotations define a foreign key relationship between the reports and the users.

Create `ReportRepository.java` in the repository package:

```java
package br.mackenzie.mackleaps.LeapsReport.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import br.mackenzie.mackleaps.LeapsReport.entity.Report;

@Repository
public interface ReportRepository extends JpaRepository<Report, Long> {

}
```

To create a new report, execute the request:

![](./images/spring-jpa-img03.png)

#### Getting a Report

To retrieve a report, add the following method to `ReportController`:

```java
@GetMapping("/{id}")
public Report getReportById(@PathVariable Long id) {
    return reportService.getReportById(id);
}
```

Next, add the corresponding method to `ReportService`:

```java
public Report getReportById(Long id) throws RuntimeException {
    try {
        return reportRepository.findById(id).get();
    } catch (Exception e) {
        throw new RuntimeException("Report not found with id: " + id);
    }
}
```

No changes are required in the entity or repository.

Re-start the Docker containers and create a new Thunder Client request to test the new method:

![](./images/spring-jpa-img09.png)

#### Listing all Reports

To retrieve all reports, add the following method to `ReportController`:

```java
@GetMapping
public List<Report> getAllReports() {
    return reportService.getAllReports();
}
```

Next, add the corresponding method to `ReportService`:

```java
public List<Report> getAllReports() {
    return reportRepository.findAll();
}
```

Add in both files the following `import`:
```java
import java.util.List;
```

No changes are required in the entity or repository.

Finally, rebuild and restart the Docker containers to apply the changes, then create a new request in Thunder Client to test the endpoint:

![](./images/spring-jpa-img04.png)

#### Updating a Report

To update a report, add the following method to `ReportController`

```java
@PutMapping("/{id}")
public Report updateReport(@PathVariable Long id, @RequestBody CreateReportDTO updatedReport) {
    return reportService.updateReport(id, updatedReport);
}
```

Next, add the following method in the `ReportService`:

```java
public Report updateReport(Long id, CreateReportDTO dto) {
    try {
        Optional<Report> report = reportRepository.findById(id);
        if(!report.isPresent()) {
            throw new RuntimeException("Report not found with id: " + id);
        }

        report.get().setReport(dto.getReport());

        Optional<User> user = userRepository.findById(dto.getUserId());
        if(user.isPresent()) {
            report.get().setUser(user.get());
        }

        return reportRepository.save(report.get());
    } catch (Exception e) {
        throw new RuntimeException("Something went wrong while updating report");
    }
}
```

In this method, the service first checks whether a report with the given ID exists. If the report is found, its content is updated using the data provided in the DTO. If a valid user ID is also provided, the report is reassigned to that user.

To test the implemented method, modify the content of an existing report:

![](./images/spring-jpa-img09.png)

Send a PUT request to update the report, the response will contain the report with the updated content.

![](./images/spring-jpa-img10.png)

#### Deleting a Report

To delete a report, add the method in the `ReportController` file:

```java
@DeleteMapping("/{id}")
public void deleteReport(@PathVariable Long id) {
    reportService.deleteReport(id);
}
```

Next, add the method inside the `ReportService`:

```java
public void deleteReport(Long id) {
    try {
        if(!reportRepository.existsById(id)) {
            throw new RuntimeException("Report not found with id: " + id);
        }
        reportRepository.deleteById(id);
    } catch (Exception e) {
        throw new RuntimeException("Something went wrong while deleting report");
    }
}
```

This method first checks whether a report with the given ID exists in the database. If the report does not exist, an exception is thrown. Otherwise, the `deleteById()` method is used to remove the report from the database.

Now, delete the report created earlier:

![](./images/spring-jpa-img11.png)

If you list all reports again, the deleted report will no longer appear:

![](./images/spring-jpa-img12.png)

### Retrieving Report Data for the Front-End

So far, we have built the basic structure of the project, including the essential entities, services, and controllers. Now, we will implement a method that returns the data required by the front end to properly display report information.

The front end expects the following data structure:

```js
const props = defineProps({
  reporterName: String,
  reporterId: String,
  avatarSrc: String,
  report: String,
});
```

To build this structure, we need to retrieve data from two different tables (`User` and `Report`), using the user ID as a foreign key.

First, add the following method to the `ReportController`:

```java
@GetMapping("/")
public List<ReportDTO> getAllReportsDTO() {
    return reportService.getAllReportsDTO();
}
```

Add following import in `ReportController`:
```java
import br.mackenzie.mackleaps.LeapsReport.dto.ReportDTO;
```

This endpoint returns a list of DTOs instead of entities. Since the response combines fields from multiple tables, using a DTO allows us to organize and expose only the data required by the front end.

Next, add the file `ReportDTO.java` inside `dto`:

```java
package br.mackenzie.mackleaps.LeapsReport.dto;

public class ReportDTO {

    private String reporterName;
    private Long reporterId;
    private String avatarSrc;
    private String report;

    public ReportDTO(String reporterName, Long reporterId, String avatarSrc, String report) {
        this.reporterName = reporterName;
        this.reporterId = reporterId;
        this.avatarSrc = avatarSrc;
        this.report = report;
    }

    public String getReporterName() {
        return reporterName;
    }

    public void setReporterName(String reporterName) {
        this.reporterName = reporterName;
    }

    public Long getReporterId() {
        return reporterId;
    }

    public void setReporterId(Long reporterId) {
        this.reporterId = reporterId;
    }

    public String getAvatarSrc() {
        return avatarSrc;
    }

    public void setAvatarSrc(String avatarSrc) {
        this.avatarSrc = avatarSrc;
    }

    public String getReport() {
        return report;
    }

    public void setReport(String report) {
        this.report = report;
    }
}
```

This DTO exactly matches the structure expected by the front end, making integration straightforward and reducing the need for additional data transformation.

Then, add the following method to `ReportService`:

```java
public List<ReportDTO> getAllReportsDTO() {
    return reportRepository.findReportsDTO();
}
```

This method delegates the responsibility of fetching and mapping the data to the repository layer.

Now, create the corresponding method in `ReportRepository`:

```java
@Query("""
    select new br.mackenzie.mackleaps.LeapsReport.dto.ReportDTO(
        u.name,
        u.id,
        u.avatarSrc,
        r.report
    )
    from Report r
    left join r.user u
""")
List<ReportDTO> findReportsDTO();
```

Add the following import in `ReportRepository`:

```java
import java.util.List;
```

This query selects fields from both the `Report` and `User` entities using `left join`. The `new ReportDTO(...)` syntax instruucts JPA to instantiate `ReportDTO` objects. As a result, the query returns a list of fully populated `ReportDTO` instances, ready to be sent to the front end.

This approach avoids unnecessary entity loading and ensures that the API response contains only the data required by the client.

With this implementation, the back end now provides a clean and efficient API endpoint that delivers exactly the data structure expected by the front end, improving performance, readability, and maintainability.

To test the new method, send the following request using Thunder Client:

![](./images/spring-jpa-img13.png)

## Challenge

We have now completed the core of our backend application, and we can begin implementing new features.

Next, reports will be able to receive actions, such as updates or comments. To support this, you will need to create a new table named `tb_actions`, containing the action ID, the report ID, and the action comment.

This table must have a foreign key referencing the `tb_report` table. The final table structure should look like the following:

![](./images/spring-jpa-img15.png)
