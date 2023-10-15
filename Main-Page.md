# Table of Contents

1. [Introduction](#1-introduction)
2. [Constraints](#2-constraints)
3. [General System Description](#3-general-system-description)
   - a. [System](#a-system)
   - b. [System Architecture Design](#b-system-architecture-design)
   - c. [Release Strategy & Environments Design](#c-release-strategy--environments-design)
4. [Functional Requirements](#4-functional-requirements)
5. [Interface Requirements](#5-interface-requirements)
6. [Non-functional Requirements](#6-non-functional-requirements)
   - a. [System Maintenance and Support](#a-system-maintenance-and-support)
7. [Software Modelling](#7-software-modelling)
   - a. [Use Case and Sequential Model](#a-use-case-and-sequential-model)
   - b. [Class Model](#b-class-model)
   - c. [Database Modelling](#c-database-modelling)
8. [Software Quality Assurance (SQA) Requirements](#8-software-quality-assurance-sqa-requirements)
   - a. [Test Plan](#a-test-plan)

---

## 1. Introduction
### Product Description

- **Why is the software being developed?**
    - The development of the software was due to enhance IE Bank Corp's account management system. The current version lacks a few key features needed for a smoother, user-friendly banking experience. This development project is all about filling those gaps and ensuring the system can grow in the future.

- **Key Features and Capabilities**
   - **Command Support:**
  - The software supports five different commands:
    1. Get information relating to a user.
    2. Create a new user.
    3. Query for a specific user via their account ID.
    4. Update information relating to an account based on their account ID.
    5. Delete an account via its account ID.

  - **Additional User Information:**
    - The project includes the addition of a country field to the account, providing more comprehensive user information.

  - **User Acceptance Testing (UAT) Environment:**
    - The software now supports a dedicated testing environment replicating the production environment. This allows for thorough testing of new features before they are deployed to production.

  - **Application Monitoring with Azure App Monitor:**
    - The backend includes support for application monitoring using Azure App Monitor. 

  - **GitHub Workflows for Version Control:**
    - The application leverages GitHub workflows to streamline version control. This implementation ensures more efficient deployment processes.

- **Objectives of the Software Project**    
   1. Enhance the user experience by incorporating a user-friendly home page and introducing supplementary fields in the bank account information.

   2. Implement industry best practices in software development, including the implementation of comprehensive unit and functional tests, to rectify existing technical debt.

   3. Establish a resilient workflow and monitoring system to guarantee the application's stability and optimize its performance.

   4. Facilitate a smooth transition from the User Acceptance Testing (UAT) environment to the production environment, ensuring seamless deployment and operation.

---

## 2. Constraints

### Standards Imposed on the Solution

- The application's deployment is mandated on the Microsoft Azure cloud platform, introducing specific architectural requirements aligned with Azure's best practices for cloud-native applications. Furthermore, the project will leverage GitHub Actions for continuous integration and continuous deployment, aligning the development process with GitHub's recommended workflow.

### Schedule

- The project schedule is governed by a fixed deadline of October 15th, 2023, 23:59.

### Budget

- The project operates within predefined budgetary limits, considering resource allocation, licensing costs, and other expenses. (defined by instructor)

### Preferred Software Programming Language(s)

- The preferred programming languages for this project are Vue.js for the front end and Python for the backend, utilizing the Flask framework.

### Required Development Tools

- The development process requires specific tools including Vue.js for front-end development, Python with Flask for backend development, and GitHub actions for CI/CD workflows.

### Handling of Security Requirements

- Security measures include compliance with Azure's security protocols, ensuring secure data handling, access control, and encryption.

### Potential Risks

- Potential risks include technical challenges in integrating Azure services, potential budget overruns, and unforeseen issues with third-party libraries or services.

### Policy and Regulation

- The project must comply with all relevant policies and regulations governing data privacy, security, and other legal considerations.
---
## 3. General System Description

### a. System

The IE Bank System project involves the enhancement of an existing banking software. The software encompasses a front-end developed with Vue.js, a back-end utilizing Python's Flask framework, and it leverages PostgreSQL for data storage in Microsoft's Azure cloud platform. It is worth noting that the project is a component of a larger system, which integrates various technologies and services provided by Azure.

  1. **Front End:**
   - The user interface of the application, responsible for presenting information and facilitating user interactions. In this project, the front end is developed using Vue.js.

  2. **Back End:**
   - The server-side logic and functionality of the application. It handles requests from the front end, processes data, and interacts with the database. In this project, the back end is developed using Python, specifically using the Flask framework.

  3. **Azure Platform:**
   - The cloud computing platform provided by Microsoft, offering a wide range of services for deploying, managing, and scaling applications. In this project, Azure is used for hosting the application, deploying resources, and integrating various services.

  4. **Database:**
   - The storage system for storing and retrieving structured data. In this project, PostgreSQL is used for data storage in the Azure environment.

  5. **GitHub:**
   - A web-based platform for version control and collaboration. It allows developers to manage and track changes to the project's codebase. GitHub is used for version control, issue tracking, and collaboration in this project.

These components work together to form a comprehensive banking software system, ensuring seamless operation, data management, and user interaction.

### b. System Architecture Design

- Flask Application: The project utilizes Flask framework for the back end which handles incoming http requests.
- Resource Deployment: The project utilizes Infrastructure as Code (using Bicep) which deploys resources to Azure environment.
- Database: The project utilizes a PostgreSQL database, accessed through Flask-SQLAlchemy.
- Testing: The project utilizes pytest framework for testing. pytest-cov is utilized to see the coverage of tests, which is insightful.
![devops](https://github.com/KTsula/Banking-Software-Front-End/assets/64359365/1b180258-f1e6-4680-8b59-c0fa3a59d64b)

### c. Release Strategy & Environments Design
#### Release strategy

The program uses GitHub actions in a CI/CD (Continuous Integration / Continuous Deployment) methodology. This makes it easier to publish the most recent resources to the Azure cloud because any code updates submitted also update the azure resources. The release strategy has three basic components;
1. Phase of development: Code is created, new features are implemented, new branches are created for their work, and they are then submitted via a pull request.
2. Code Review: Before moving on to the next level, the code must pass several automated tests as well as a pull request review in which all modifications must be approved.
3. Merge and deploy: Once the necessary tests and procedures have passed the updated branch is merged with main and gets deployed.
#### Environment
- Local: the local environment is used for testing the program locally
- Development: the development environment includes deploying the program to cloud.
- User Acceptance Testing: the UAT environment includes deploying the program to cloud, where the environment will resemble the real-life production level scenario the most. It also utilizes more powerful resources than those delegated to development.

---

## 4. Functional Requirements

### Current Features
- Addition of new users
- Update of users name given their user ID
- Retrieval of user info given their user ID
- deletion of users given their user ID

### New Features
- Addition of a "Country" field during account creation
- Creation of a Welcome page to direct users
- App monitoring insights

### Sources of Input
User: using user interface users can submit requests
Backend API calls: backend API calls can be submitted directly to interact with the database

### Input Validation
- Only GET, PUT, POST, DELETE requests are accepted to HTTP
- Currency can only be $ or €

### Processing
Error handling: For invalid inputs or unsuccessful operations, appropriate error messages should be displayed.
Database Operations handling: Create, Read, Update, Get - These are the operations that the database handles.

### Output
 - Error message
 - Corresponding user interface upon a performed operation

---

## 5. Interface Requirements
### Main interfaces present in this project
1. **Frontend User Interface (Vue.js):**
   - This interface is responsible for presenting information to users and facilitating their interactions with the application. It includes components, pages, and views designed using Vue.js.

2. **RESTful API Interface (Flask):**
   - This interface defines the endpoints and methods (GET, POST, PUT, DELETE) for communication between the frontend and backend. It allows the frontend to send requests to the backend and receive responses.

3. **Database Interface (PostgreSQL via Flask-SQLAlchemy):**
   - This interface handles interactions between the backend and the PostgreSQL database. It includes queries, data retrieval, storage, and manipulation.

4. **Azure Cloud Interface:**
   - This interface encompasses the interaction between the application and the Azure cloud platform. It involves deploying resources, managing configurations, and leveraging various Azure services.

5. **GitHub Interface:**
   - This interface is used for version control and collaboration. It allows developers to interact with the codebase, create branches, submit pull requests, and merge changes.

6. **Testing Interface (Pytest):**
   - This interface facilitates unit testing and ensures that the code meets specified criteria. It includes test cases, fixtures, and assertions to validate the functionality of the application.

---

## 6. Non-functional Requirements

### a. System Maintenance, Support, and Availability
#### Maintenance
- A robust version control system will be employed (GitHub) to track and manage changes to the codebase. This ensures that updates and modifications are systematically documented and can be reverted if necessary.
- As the project evolves, new features and functionalities may be introduced to meet changing requirements or user demands. This may involve upgrading existing components or integrating additional modules to enhance the system's capabilities.
#### Support
- Comprehensive documentation will be maintained to serve as a reference for current and future development efforts.
#### Availability
- The app will be accessible from more than one region to ensure availability and low latency
---

## 7. Software Modelling

### a. Use Case and Sequential Model
**Use Case 1**
| Attribute       | Description                                                                                                                                                                                                                                       |
|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case        | Access home page                                                                                                                                                                                                                                  |
| Summary         | The user accesses account home page of IE bank web app and checks skull and account managemenet components                                                                                                                                        |
| Basic Flow      |  1 The user opens home page<br> 2. The user clicks Skull button<br> 2.1 Information about the database is loaded<br> <br> 3. The user clicks account management button<br> 3.1 A request for viewing accounts is sent (Use case 2 gets triggered) |
| Post-conditions | The user can navigate on home page                                                                                                                                                                                                                |
<br>
<br>
**Use Case 2**

| Attribute       | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case        | Access account through management page                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Summary         | The user accesses account management page of IE bank web app to view and update account                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Basic Flow      | 1 The user views their account<br> 1.1 The frontend requests access to account data from backend<br> 1.2 The backend request data from database<br> 1.3 The database return data to backend<br> 1.4 The backend sends the data to frontend<br> 1.5 The frontend displays the received data on the page<br> 2. The user updates their account<br> 2.1 The user clicks update button and inputs new name to update<br> 2.2 PUT request is made<br> 2.3 Backend sends this request to database<br> 2.4 Database input is updated<br> 2.5 New input is displayed on account management page |
| Post-conditions | The user can view and update account information                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |

### b. Class Model


The class model offers a deeper understanding of the singular class presently employed in the application, specifically the Account class.
The Account class has 6 attributes as listed below.
| account_name     | String |
|------------------|--------|
| account_country  | String |
| account_number   | Int    |
| account_balance  | float  |
| account_currency | Char   |
| account_status   | String |

### c. Database Modelling

Database only stores the one class mentioned above, therefore it is extremely simple, containing only data regarding the Account class containing the same details. `account_name`, `account_country`, `account_number`, `account_balance`, `account_currency `, `account_status`,

---

## 8. Software Quality Assurance (SQA) Requirements

### a. Test Plan

The testing strategy being used is in line with the demands made above for the creation of the application. The purpose of the tests is to guarantee the quality and dependability of the new features created for the application. Unit tests and functional tests were the two main testing strategies used on this project. While functional tests refer to our ability to test based on the various routes that our system offers, making sure that they correctly execute and return the corresponding codes, unit tests refer to our ability to test the various properties inside of our Account class. The tests run automatically upon run of the backend workflow to ensure that everything runs accordingly. The workflow doesn't complete successfully unless all the tests pass with success.

#### New tests
### Functional Tests
 - Retrieving an account by ID (check for success message in response)
   - Steps
      - GIVEN a Flask application
      - WHEN the '/accounts' page is requested (GET)
      - THEN check the response is valid
 - Deleting account (check for success message in response)
   - Steps
     - GIVEN a Flask application
     - WHEN the '/accounts' page posted to delete (DELETE)
     - THEN check the response is valid
 - Update account (check for success message in response)
   - Steps
      - GIVEN a Flask application
      - WHEN the '/accounts' page is posted to (PUT) with an name
      - THEN check the response is valid

### Unit Tests
 - Representation test (checks the string representation of an account object, often useful for debugging purposes)
    - Steps
      - GIVEN a Account model
      - WHEN a new Account is created
      - THEN check the __repr__ method is defined correctly
 - Account deactivation test (checks that account actually gets deactivated upon changing that attribute)
   - Steps
     - GIVEN a Account model
     - WHEN a new Account is created
     - THEN check the __deactivate__ method is defined correctly

---
