# Hello World Servlet and JBoss EAP

A simple Java web application demonstrating how to create a servlet that connects to a database and displays data in an HTML table. This application is designed to be deployed on JBoss EAP (Enterprise Application Platform).

## Project Overview

This project provides a basic example of:
- Creating a Jakarta Servlet
- Connecting to a database using JNDI datasource
- Executing SQL queries and displaying results
- Deploying a web application on JBoss EAP

## Prerequisites

- Java Development Kit (JDK) 21
- Maven 3.6+
- JBoss EAP 8.0+ (compatible with Jakarta EE 10)
- A configured database with a JNDI name "java:/my-db"
- A database table named "tb_testing" with at least one record

## Project Structure

```
hello-world-servlet-and-jboss-eap/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/
│       │       └── edw/
│       │           └── HelloServlet.java
│       └── webapp/
│           └── WEB-INF/
│               └── jboss-web.xml
└── pom.xml
```

## Building the Application

To build the application, run:

```bash
mvn clean package
```

This will create a WAR file in the `target` directory.

## Database Configuration

The application expects a datasource with the JNDI name "java:/my-db" to be configured in JBoss EAP. The datasource should point to a database containing a table named "tb_testing".

Example table structure:
```sql
create table test_db.tb_testing
(
    id       int auto_increment
        primary key,
    username varchar(60) null
);
```

## Deployment

1. Start your JBoss EAP server
2. Deploy the WAR file to JBoss EAP using one of these methods:
   - Copy the WAR file to the `deployments` folder of your JBoss EAP server
   - Use the JBoss CLI to deploy the application
   - Use the JBoss Management Console to upload and deploy the WAR file

## Usage

Once deployed, access the application at:

```
http://localhost:8080/
```

The application will display an HTML table containing all records from the "tb_testing" table in your database.

## Features

- Connects to a database using JNDI datasource
- Executes a SQL query to retrieve all records from the "tb_testing" table
- Dynamically generates an HTML table based on the database results
- Properly handles database resources with try-catch-finally blocks

## Author

Muhammad Edwin (edwin@redhat.com)