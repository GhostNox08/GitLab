> [Learning](../README.md)>[Nuts'n Bolts](./README.md)> JDBC

# Java Database Connectivity

JDBC (Java Database Connectivity) is a Java based API that provides to Java applications the interaction with databases thorugh the execution of SQL queries.

JDBC provides a standard method for connecting to relational databases. It allows Java applications to execute SQL statements, retrieve results, and propagate changes back to the database. 

## Java Application using JDBC Architecture


```plantuml
@startuml

[Application] as App
[JDBC API] as API
[JDBC Driver Manager] as Man
[MySQL-JDBC Driver] as dmysql
[MariaDB - JDBC Driver] as dmdbsql


database "MySQL"{
}

database "MariaDB"{
}

App-(0-API

API-(0-Man

Man-(0-dmysql
Man-(0-dmdbsql


dmysql-(0-MySQL
dmdbsql-(0-MariaDB



@enduml
```

## JDBC API interfaces

```plantuml
@startuml

left to right direction
hide circle

package JDBC {
    interface Driver
    interface Connection
    interface Statement
    interface PreparedStatement
    interface CallableStatement
    interface ResultSet
    interface ResultSetMetaData
    interface DatabaseMetaData
    interface RowSet
}


@enduml
```

## Key Components of JDBC

JDBC API: This is the core of JDBC, providing the necessary interfaces and classes to connect to databases and execute SQL commands. 

Key components include:

DriverManager: Manages the different database drivers and establishes connections to the database.
Connection: Represents a connection to a specific database.
Statement: Used to execute SQL queries against the database.
ResultSet: Represents the result set of a query, allowing you to retrieve data from the database.

JDBC Drivers: These are specific implementations that enable JDBC to communicate with different databases. There are four types of JDBC drivers:
Type 1: JDBC-ODBC bridge driver (not commonly used today).
Type 2: Native-API driver (requires native database libraries).
Type 3: Network Protocol driver (uses a middleware server).
Type 4: Thin driver (pure Java driver that communicates directly with the database)

## Features of JDBC

Platform Independent: Write once, run anywhere (Java-based).
Database Independent: Works with any relational database using drivers.
Standard API: Provides a standard set of interfaces (Connection, Statement, ResultSet, etc.).
Secure: Uses Java security model and exception handling.
Easy to Use: Simplifies database connectivity with simple method calls.
Supports SQL: Can execute SQL queries directly from Java code.