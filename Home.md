Welcome to the ie-bank-fe wiki!
# Software Requirements Specification (SRS) for the Front-End
**1. Introduction**
Purpose: The purpose of this document is to outline the software requirements for the front-end component of the IE Bank Corp application.
Scope: This SRS covers the requirements for the web-based front-end of the application.
Audience: Developers, testers, and stakeholders involved in the development and testing of the front-end.

**2. Constraints**
The front-end application must be developed using Vue.js and Node.js.
Compatibility constraints: The application must work with Node v18.17.1 and npm 9.6.7.

**3. General System Description**
The front-end is a web-based user interface that allows users to interact with the IE Bank application. It serves as the primary gateway for users to access and manage their accounts.

> 3a. System:
> * The front-end system includes the following components:
> * User interface components developed with Vue.js.
> * Dependencies managed using npm.

> 3b. System Architecture Design
> * The front-end follows a client-server architecture.
> * The Vue.js framework is used to create a responsive and interactive user interface.

> 3c. Release Strategy & Environments Design**
> * The front-end will be deployed to different environments, including development, testing, and production.
> * GitHub Actions will be used for continuous integration and continuous deployment (CI/CD).

**4. Functional Requirements**
The front-end must provide the following functionality:
Display a homepage when users access the root URL.
Allow users to view accounts, including account name, account number, account balance, account currency, and country.
Provide a test connection feature to display environment information from the back-end.

**5. Interface Requirements**
The front-end will interact with the back-end via HTTP requests to retrieve and display account information.
User interfaces must be responsive and user-friendly.

**6. Non-Functional Requirements**
Performance: The front-end must load quickly and respond to user actions promptly.
Security: Ensure secure communication with the back-end and protect sensitive user data.
Scalability: The application should be scalable to accommodate future growth.
Usability: The front-end should have an intuitive and user-friendly design.

> 6a. System Maintenance and Support
> * Regular maintenance and updates will be required to keep the application secure and up to date.

**7. Software Modelling**
> 7a. Use Case and Sequential Model
> Use cases may include "View Accounts," "Test Connection," etc. Sequential models outline the flow of actions for each use case.
> 7b. Class Model
> State Management Class for managing the application state, including user date, session information, and global application variables.
> API Service Class: interacts with the back-end services via HTTP requests, fetching and sending data to and from the server. 
> 7c.Database Modelling
> User Data: may include username, email, user Id etc.
> Account Information: tt contains details such as account name, account number, balance, currency, and country.
> Local Cache: the front-end employs a local data cache to store temporary data or improve application performance.

8. Software Quality Assurance (SQA) Requirements
Conduct thorough testing to ensure the front-end functions as expected.
Perform unit testing, integration testing, and user acceptance testing.
> 8a. Test Plan
> Unit Testing: to validate individual components of the application, ensuring they perform as expected
> Integration Testing: to validate the interaction between various components within the front-end.
> User Acceptance Testing (UAT): evaluates the front-end application's functionality from an end-user perspective.
> Test cases: homepage display, view accounts functionality, test connection feature.