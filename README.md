# MySQL-DDL-and-Constraints
# Employee Database Management System using MySQL

## 1. Project Overview

The Employee Database Management System is designed to store and manage employee information, department details, and location information within an organization.

This project focuses on using MySQL Data Definition Language (DDL) commands to create, modify, rename, and manage database tables. It also implements various constraints to maintain data integrity, consistency, and accuracy.

## 2. Project Objectives

- To create an Employee Database using MySQL.
- To design and create tables for Employees, Departments, and Locations.
- To establish relationships between tables using Primary Keys and Foreign Keys.
- To perform table modifications using ALTER commands.
- To understand table renaming using RENAME commands.
- To remove all records using the TRUNCATE command.
- To manage database objects using DROP commands.
- To implement constraints to maintain data accuracy and integrity.
- To prevent duplicate and NULL values in important columns.

## 3. Database Description

The project consists of the following three tables:

### 3.1 Departments Table

Stores information about different departments in the organization.

| Column Name | Description | Constraint |
|---|---|---|
| department_id | Unique department identifier | Primary Key |
| department_name | Name of the department | NOT NULL, UNIQUE |

### 3.2 Locations Table

Stores information about the organization's different locations.

| Column Name | Description | Constraint |
|---|---|---|
| location_id | Unique location identifier | Primary Key, AUTO_INCREMENT |
| location_name | Name of the location | NOT NULL, UNIQUE |

### 3.3 Employees Table

Stores employee-related information.

| Column Name | Description | Constraint |
|---|---|---|
| employee_id | Unique employee identifier | Primary Key |
| employee_name | Name of the employee | NOT NULL |
| gender | Gender of the employee | CHECK ('M', 'F') |
| age | Age of the employee | CHECK (age >= 18) |
| hire_date | Employee joining date | DEFAULT CURRENT_DATE |
| designation | Employee job designation | VARCHAR |
| salary | Employee salary | DECIMAL |
| department_id | Department reference | Foreign Key |
| location_id | Location reference | Foreign Key |

## 4. SQL Concepts Covered

### DDL Commands

- CREATE – Creates a database and tables.
- ALTER – Adds, modifies, renames, and drops columns.
- RENAME – Renames existing tables.
- TRUNCATE – Deletes all records from a table.
- DROP – Deletes database tables and databases.

### Constraints

- PRIMARY KEY – Ensures each record has a unique identifier.
- FOREIGN KEY – Establishes relationships between tables.
- NOT NULL – Prevents NULL values.
- UNIQUE – Prevents duplicate values.
- CHECK – Restricts values based on specified conditions.
- DEFAULT – Assigns a default value when no value is provided.
- AUTO_INCREMENT – Automatically generates sequential identifiers.

## 5. Table Relationships

The Employees table is connected to the Departments and Locations tables through Foreign Keys.

- One department can have multiple employees.
- One location can have multiple employees.
- Each employee belongs to a department and a location.

**Relationship:**

<img width="904" height="640" alt="Screenshot 2026-12-28 132051" src="https://github.com/user-attachments/assets/b40367f6-9490-416b-b8d1-99a09ef43752" />

## 6. Data Integrity and Constraints

The following constraints are implemented:

- Department IDs and Employee IDs must be unique.
- Department names cannot contain duplicate or NULL values.
- Location IDs are automatically generated.
- Location names cannot contain duplicate or NULL values.
- Employee names cannot be NULL.
- Gender accepts only 'M' or 'F'.
- Employee age must be 18 or above.
- Hire date is automatically assigned the current date if not provided.
- Foreign Keys ensure valid department and location references.

## 7. Conclusion

This project helped me understand and implement MySQL DDL commands for database creation and management. I learned how to create tables, modify table structures, rename tables, truncate records, and drop database objects.

I also gained practical knowledge of implementing constraints such as Primary Key, Foreign Key, NOT NULL, UNIQUE, CHECK, DEFAULT, and AUTO_INCREMENT to maintain data integrity and consistency.

Overall, this project improved my understanding of relational database design and database management using MySQL.
