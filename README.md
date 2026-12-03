# PartsHub – Computer Spare Parts Management System

A full-stack web-based management system designed to streamline the operations of a computer spare parts business, including inventory management, supplier management, procurement, sales, returns, warranty claims, and business reporting.

## Overview

**PartsHub** is a web-based Computer Spare Parts Management System developed to simplify and centralize the day-to-day operations of a computer hardware and spare parts business.

Managing a computer spare parts business involves coordinating multiple activities, such as maintaining product inventory, managing supplier relationships, purchasing stock, processing customer sales, handling product returns, and monitoring business performance.

When these activities are managed separately or manually, businesses may experience inventory inconsistencies, inefficient procurement processes, difficulties tracking supplier performance, and limited visibility into operational performance.

PartsHub addresses these challenges by bringing essential business operations together in a centralized web application.

The system provides dedicated modules for different business functions, allowing users to manage operational activities, monitor business information, and maintain organized records through a unified interface.

## Project Objectives

- Centralize computer spare parts business operations within one web-based platform.
- Improve inventory visibility and stock management.
- Organize supplier information and procurement activities.
- Streamline purchase order creation and goods receiving.
- Manage customer sales and invoice records.
- Track product returns and warranty claims.
- Monitor supplier performance and purchasing relationships.
- Provide dashboards, reports, and data export capabilities.
- Improve operational efficiency through role-based access and structured workflows.

## Key Features and Modules

### 1. Inventory Management

Provides centralized management of computer spare parts and inventory records.

Key functionalities:
- Add, view, update, and manage inventory items.
- Organize products by categories.
- Monitor available stock and inventory statistics.
- Track stock quantities and perform stock updates.
- Submit restock requests.
- Review pending inventory items.
- Approve or reject inventory items through an approval workflow.
- View approved inventory records.

### 2. Supplier Management

Manages supplier information and supplier-related activities.

Key functionalities:
- Register new suppliers.
- View and update supplier information.
- Activate and deactivate supplier records.
- Maintain supplier-related action records.
- Manage spare parts associated with suppliers.
- Maintain supplier-specific part pricing information.
- Compare supplier pricing and delivery reliability.
- View supplier performance and rankings.

### 3. Purchase and Receiving Management

Handles procurement activities and the receiving of purchased computer spare parts.

Key functionalities:
- Create and manage purchase orders.
- Add purchase order items and quantities.
- Track purchase order information and status.
- Update purchase orders.
- Cancel purchase orders.
- Record received goods.
- Support receiving workflows for inbound purchases.
- Monitor purchase statistics and purchasing activities.

The purchase lifecycle is designed to represent different procurement stages, including:

`DRAFT → SUBMITTED → ORDERED → SHIPPED → PARTIALLY_RECEIVED → RECEIVED`

Cancelled purchase orders are also supported.

### 4. Sales and Billing Management

Provides functionality for managing customer sales and billing operations.

Key functionalities:
- Create customer sales invoices.
- Manage invoice items and quantities.
- View sales records.
- Update sales information.
- Track invoice and sales statuses.
- Cancel sales transactions.
- View individual sales details.
- Maintain organized sales records.

### 5. Returns and Warranty Management

Handles customer returns and warranty-related claims.

Key functionalities:
- Register return and warranty claims.
- Retrieve sales information for return processing.
- Associate return claims with relevant sales records.
- View and manage return records.
- Update return information and claim statuses.
- Manage supplier-related claim resolution.
- Track the return and warranty management process.

### 6. Dashboard and Reporting

Provides a centralized dashboard for accessing business-related information and reporting functionality.

Key functionalities:
- View dashboard statistics.
- Access business summary information.
- View reporting information and data visualizations.
- Filter reports using available report criteria.
- Generate PDF reports.
- Export reports to Excel spreadsheets.
- Create and manage saved report templates.
- Reuse saved report configurations.

**Implementation note:** The project includes mock data providers for certain dashboard and reporting information. These should not be interpreted as fully integrated live analytics for every business module.

### 7. Promotional Campaign Management

Supports the management of promotional campaigns within the system.

Key functionalities:
- Create promotional campaigns.
- View campaign listings and details.
- Update campaign information.
- Manage campaign statuses.
- Cancel and delete campaigns.
- Access campaign-related API endpoints.

### 8. Authentication and Security

Includes authentication and access-control functionality to protect system operations.

Key functionalities:
- Login functionality.
- Spring Security integration.
- Role-based access-control structure.
- Module-level access restrictions.
- Account settings functionality.
- Session and application security configuration.

## Technology Stack

### Backend
- Java 21
- Spring Boot 3.3.4
- Spring MVC
- Spring Data JPA
- Hibernate ORM
- Spring Security
- Maven

### Frontend
- HTML5
- CSS3
- JavaScript
- Thymeleaf

### Database
- MySQL
- H2 Database (alternative development/fallback profile)
- SQL

### Reporting and Document Generation
- Apache POI – Excel spreadsheet generation
- OpenPDF – PDF document generation

### Development Tools
- IntelliJ IDEA
- Maven
- MySQL / H2 Database

## System Architecture

PartsHub follows a layered application architecture using Spring Boot.

The main application layers include:

**1. Presentation Layer**
- Thymeleaf templates
- HTML and CSS interfaces
- JavaScript functionality
- User interaction and form handling

**2. Controller Layer**
- Handles HTTP requests.
- Processes user interactions.
- Communicates with application services.
- Returns views and API responses.

**3. Service Layer**
- Implements business logic.
- Processes inventory and purchasing operations.
- Manages sales, supplier, and return workflows.
- Handles reporting and campaign operations.

**4. Repository Layer**
- Uses Spring Data JPA.
- Handles database operations.
- Provides data access and persistence.

**5. Database Layer**
- Stores application records.
- Maintains relationships between business entities.
- Supports MySQL and H2 configurations.

## Project Structure

```text
partshub-management-system/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/partshub/
│       │       ├── auth/
│       │       ├── common/
│       │       ├── config/
│       │       ├── controller/
│       │       ├── inventory/
│       │       ├── notification/
│       │       ├── purchase/
│       │       ├── reporting/
│       │       ├── returns/
│       │       ├── sales/
│       │       ├── supplier/
│       │       └── PartsHubApplication.java
│       │
│       └── resources/
│           ├── static/
│           │   ├── css/
│           │   ├── images/
│           │   └── js/
│           ├── templates/
│           ├── application.properties
│           ├── application-h2.properties
│           ├── data.sql
│           └── schema.sql
│
├── database/
│   ├── 01_create_database.sql
│   ├── 02_create_tables.sql
│   ├── 03_create_constraints.sql
│   ├── 04_create_indexes.sql
│   ├── 05_seed_data.sql
│   └── 06_verify_database.sql
│
├── pom.xml
└── README.md
```

## Getting Started

Follow these steps to set up and run the project locally.

### Prerequisites

Make sure the following tools are installed:

- Java Development Kit (JDK) 21
- IntelliJ IDEA or another Java IDE
- Maven (or use the Maven Wrapper if added)
- MySQL Server (if using the MySQL configuration)

### 1. Clone the Repository

```bash
git clone https://github.com/akeshiidesilva/partshub-management-system.git
```

### 2. Open the Project

Open the cloned project in IntelliJ IDEA and allow Maven to download the required dependencies.

### 3. Configure the Database

**Option A: MySQL**

1. Start your MySQL Server.
2. Create the database using the SQL scripts provided in the `database/` directory, or configure the application to create the database automatically.
3. Configure your database connection details in `application.properties`.
4. Use environment variables for database credentials rather than committing passwords to GitHub.

Configure the following environment variables as appropriate:

```text
SPRING_DATASOURCE_URL
SPRING_DATASOURCE_USERNAME
SPRING_DATASOURCE_PASSWORD
```

**Option B: H2 Database**

The project also includes an H2 database configuration for an alternative local development setup.

Run the application with the H2 profile:

```bash
mvn spring-boot:run -Dspring-boot.run.profiles=h2
```

The H2 profile uses a file-persisted database configuration and includes schema and seed-data initialization.

### 4. Run the Application

Run the following command from the project root:

```bash
mvn spring-boot:run
```

Alternatively, run `PartsHubApplication.java` directly from IntelliJ IDEA with the appropriate database configuration.

### 5. Access the Application

Open your browser and navigate to:

```text
http://localhost:8080
```

The application should load on the configured local server port.

Authentication may be required to access protected modules. Use an appropriately configured account for your local setup.

## Database Scripts

The `database/` directory contains SQL scripts organized by database setup activities:

| File | Purpose |
|---|---|
| `01_create_database.sql` | Database creation |
| `02_create_tables.sql` | Table creation |
| `03_create_constraints.sql` | Database constraints |
| `04_create_indexes.sql` | Database indexes |
| `05_seed_data.sql` | Initial sample data |
| `06_verify_database.sql` | Database verification |

## API and Backend Functionality

The application includes REST-style endpoints for managing major business operations.

Examples of API route groups include:

| Module | Base route |
|---|---|
| Inventory | `/api/inventory` |
| Suppliers | `/api/suppliers` |
| Purchases | `/api/purchases` |
| Sales | `/api/sales` |
| Returns | `/api/returns` |
| Notifications | `/api/notifications` |
| Campaigns | `/api/campaigns` |
| Dashboard | `/api/dashboard` |

These endpoints support the corresponding application operations, including retrieving records, creating and updating information, and managing relevant statuses.

## Learning Outcomes

This project provides practical experience in:

- Full-stack web application development.
- Java programming and object-oriented principles.
- Spring Boot application development.
- MVC architecture and layered design.
- REST API development.
- Database design and relational data management.
- Object-relational mapping using Hibernate and JPA.
- Authentication and authorization using Spring Security.
- Frontend development using HTML, CSS, JavaScript, and Thymeleaf.
- Implementing real-world business workflows.
- Generating PDF and Excel reports.
- Integrating multiple business modules into one application.

## Future Enhancements

Potential improvements that could extend the system include:

- Integration of real-time analytics across all business modules.
- Advanced inventory forecasting and low-stock notifications.
- Automated purchase recommendations.
- Enhanced sales and inventory visualization.
- Email notifications for important business events.
- Comprehensive automated unit and integration testing.
- Cloud deployment and production database configuration.
- More advanced audit logs and activity tracking.

## Project Information

**Project Name:** PartsHub – Computer Spare Parts Management System

**Project Type:** Full-Stack Web Application

**Primary Technologies:** Java, Spring Boot, Thymeleaf, MySQL

**Development Environment:** IntelliJ IDEA

---

*Developed as a software engineering project to demonstrate the design and implementation of an integrated computer spare parts business management application.*
