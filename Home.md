# Introduction

# General System Description

The IE Bank account management program provides a user-friendly interface and enhanced capabilities for banking customers from IE University. The upgrades include the necessary extra additional features as requested by the business analytics team. These include the improvement of the current account management, the support for new fields (Country), and finally create a welcome page:

The key features and capabilities include:
* A home page to access the accounts page using a button
* Being able to add the country to bank account data
* Integration into the existing infrastructure for the User Acceptance Tests (UAT)

# System Context

The product will be integrated into the IE Bank infrastructure by combining the current backend services for account management. It will operate as a web application through standard web browsers (Chrome, Edge, etc.). In the front end, there should be Vue.js components that serve as the interface for users. On the backend, a REST API should be integrated to communicate with the banking database. Finally, the database should use Azure PostgreSQL to store user data, transactions, and account details.

# Infrastructure Architecture Design

![image](https://github.com/user-attachments/assets/36cd8d63-b13a-4528-9dd0-f530a67ec8ce)

![image](https://github.com/user-attachments/assets/9375c3cd-81e6-408f-8e1c-917ac7523e6f)

## Assumptions

* Availability of Node.js and npm across environments.
* The deployment platform is Azure App Services, which hosts an Azure Database for data.
* Personnel for testing and developing are experienced with CI/CD pipelines to test and deploy the system in the UAT.

## Constraints

* Compliance with Azure App Service standards and Azure Database for PostgreSQL.
* The application expects some technologies to be supported by the IT department, such as Azure, Github flow, etc.
* Due to system vulnerabilities, Github-based secrets and environments are vulnerable to external agents' access.
* Python is used for the backend, which would be better if other more specialized languages were used, such as Java or C.

# Software requirements

## Functional Requirements

1. The system should show the user a home page in the root URL.
2. Users should be able to register, see, edit, and delete accounts.
3. Users should be able to get all the details using their ID.
4. Users should be able to include their country of origin.
5. Users should be able to change and view the currency their account supports on the account page.
6. Users should be able to check the balance on their account through the webpage.
7. Users should be able to check whether their account is active or inactive.
8. Users should be able to edit their name within the account.
9. Users should be able to delete their accounts.
10. Users creating and editing their accounts should be able to verify their creation within three seconds of creating it.
11. Users should not be able to perform unauthorized operations and should receive an error message when trying to execute the prohibited actions.
12. The database should store the account details, ID, currency, and country and be able to send them when required.
13. Backend functions should be tested using unit and functional tests.
14. Backend should only be able to be deployed once the tests are passed.
15. Azure resources should be created automatically when the deployment is completed.
16. The deployment should be automatically made only when the code is pushed.
17. The repository should have the necessary branch security protection rules to ensure restricted modification to the code. 

## Non-functional Requirements

* Security
> * Multi-factor authentication for all user logins.
> * Encryption of all data in transit using HTTPS.
> * Regular security audits for vulnerabilities.
> * Compliance with GDPR and PCI DSS.

* Availability and Reliability
> * The app must maintain 99% uptime.
> * Scheduled maintenance should occur weekly during off-peak hours.
> * System reliability must ensure at most 5 minutes of downtime per month.

* Recoverability
> * Backups must occur daily, with retention for 30 days.
> * Disaster recovery time should be at most 30 minutes.
> * All database backups must occur daily with point-in-time restore capabilities for up to 30 days.
> * Backups must be automatically validated for integrity after every backup session.
> * In the event of a failure, the system must automatically return to a standby environment to minimize downtime.
> * The system should support the restoration of specific essential data sets, such as user records, without requiring full system recovery.
> * Tests for disaster recovery should be conducted regularly to ensure systems can be recovered in under 30 minutes.

* Business Continuity
> * The app should have support secondary instances in other regions in case of primary region failure.
> * There should be redundancy in availability across multiple Azure regions for critical components in case of failure in the primary region.
> * The core banking operations must be available in a backup environment and a backup database within 15 minutes of primary failure.
> * Continuous system health monitoring should be in place to detect and alert in case of regional outages or disruptions.

* Cost Management
> * There should be monitoring of resource usage utilizing the Azure Cost Management service.
> * The app Service plans should be optimized based on real-time usage data.
> * The system must support budget alerts to notify the team and make sure that monthly spending does not go over the predefined thresholds.
> * The app must automatically scale down services during low-traffic periods to minimize costs.

* System Maintenance and Support
> * The Azure Monitor service should be configured to be able to detect performance issues.
> * The system should send administrators real-time alerts to ensure performance degradation and resource shortages are handled effectively.
> * Scheduled maintenance windows should be defined to allow for updates and patching with minimal user disruption.
> * Logs from all components should be stored and managed within Azure Monitor Log Analytics to ensure centralized monitoring and debugging.
> * The system should be able to automatically scale based on traffic demands to maintain performance and availability without manual intervention.

# Software Modeling

## Use Case Example: Register User
Summary: Users can register a new account.

![image](https://github.com/user-attachments/assets/5538e839-b3b0-4fda-8755-4100d7b7aaad)

## Entity Relationship Diagram
![image](https://github.com/user-attachments/assets/e01008b8-7a99-4881-aa01-507c7b64dfaf)

Description: The ERD includes the following entities:

* User: Represents the user interacting with the system.
* Account: Represents a bank account with new details such as account number, balance, currency, country, status, and creation date.
Relationships:

* A User can create multiple Accounts.

# Software Quality Assurance (SQA) Requirements
Testing Approach: The main idea is to test the whole system using both functional and non-functional tests. Functional tests cover account operations such as create, view, and delete, while non-functional tests validate performance, security, and reliability. Unit tests test the backend logic, and integration tests verify API interactions with the database.

Tests to be Performed: The functional tests performed cover input validation, account CRUD operations, and access control, depending on the user's roles. The non-functional tests will test response times, service uptime, and load handling. The results will always aim for the highest possible traceability, depending on the tests.