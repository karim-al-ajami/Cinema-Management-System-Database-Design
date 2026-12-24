# Cinema Management System – Relational Database Design

**Prepared by:** Karim Al Ajami  
**Project Type:** Relational Database Design  
**Tools:** PowerDesigner, MySQL 8.0, SQL

## Project Overview

Cinema Management System is a relational database project designed to organize and manage the main operations of a cinema.

The system provides a structured database for managing movies, cinema halls, seats, screenings, customers, bookings, and payments.

The project demonstrates the database development process, starting from conceptual Entity-Relationship (ER) modelling using PowerDesigner and moving towards physical relational database implementation using MySQL.

## Project Objectives

- Design a structured relational database for cinema operations.
- Create a conceptual Entity-Relationship (ER) model.
- Translate conceptual entities and relationships into relational tables.
- Define primary keys and foreign keys.
- Apply database constraints to maintain data consistency.
- Implement SQL queries for common cinema management operations.
- Test the database using sample data.

## Main Database Modules

### 1. Movie Management
- Store movie titles and information.
- Manage movie duration, genre, and language.
- Record movie release dates and age ratings.

### 2. Cinema Hall Management
- Store cinema hall information.
- Define hall names and capacities.
- Organize seats within each hall.

### 3. Seat Management
- Assign seats to cinema halls.
- Store seat numbers and row labels.
- Define seat types such as Standard and Premium.

### 4. Screening Management
- Schedule movie screenings.
- Associate movies with cinema halls.
- Store screening dates, times, and ticket prices.
- Track screening status.

### 5. Customer Management
- Store customer information.
- Manage customer names and contact details.
- Maintain unique customer email addresses.

### 6. Booking Management
- Register customer bookings.
- Associate bookings with specific screenings.
- Track booking status.
- Assign seats to bookings.

### 7. Payment Management
- Record payment amounts.
- Store payment methods.
- Track payment status and transaction references.

## Database Relationships

The database includes the following relationships:

- One movie can have multiple screenings.
- One cinema hall can host multiple screenings.
- One cinema hall contains multiple seats.
- One customer can make multiple bookings.
- One screening can have multiple bookings.
- One booking can include multiple seats.
- One booking can have multiple payment records.

## Technologies Used

- **Data Modelling:** PowerDesigner
- **Database Management System:** MySQL 8.0+
- **Query Language:** SQL
- **Database Design:** Relational Database Model

## Project Structure

```text
Cinema_Management_System/
│
├── sql/
│   ├── 01_schema.sql
│   ├── 02_sample_data.sql
│   └── 03_queries.sql
│
├── docs/
│   ├── DATABASE_DESIGN.md
│   └── ER_DIAGRAM.md
│
└── README.md
```

## Installation and Setup

Follow these steps to create and test the database:

1. Install MySQL 8.0 or later.
2. Open MySQL Workbench or phpMyAdmin.
3. Open the SQL file:

   `sql/01_schema.sql`

4. Execute the script to create the database and its tables.
5. Open and execute:

   `sql/02_sample_data.sql`

6. This will insert sample records into the database.
7. Open:

   `sql/03_queries.sql`

8. Execute the queries to test the database operations.

The database created by the schema script is named:

`cinema_management`

## Database Design Concepts

The project applies important relational database concepts:

- **Primary Keys:** Uniquely identify records in each table.
- **Foreign Keys:** Establish relationships between tables.
- **Unique Constraints:** Prevent duplicate values where necessary.
- **Check Constraints:** Validate selected data values.
- **Indexes:** Improve query performance.
- **Referential Integrity:** Maintain consistency between related records.
- **Normalization:** Reduce unnecessary data duplication.

## SQL Query Examples

The project includes SQL queries to:

- Display scheduled screenings with movie and hall details.
- Find available seats for a selected screening.
- Display customer bookings.
- Calculate total revenue from successful payments.
- Count bookings for each screening.
- Display movies and their screening counts.

## PowerDesigner Design Process

The database design follows these main steps:

1. Identify the main entities and their attributes.
2. Define relationships between entities.
3. Create the conceptual ER model.
4. Define primary identifiers and relationship cardinalities.
5. Transform the conceptual model into a physical relational model.
6. Generate and implement the database schema in MySQL.
7. Test the database using SQL queries and sample data.

## Future Improvements

Possible future enhancements include:

- Developing a graphical cinema management application.
- Adding employee and administrator management.
- Implementing ticket categories and discounts.
- Adding advanced revenue reports.
- Supporting booking cancellation and refunds.
- Improving seat availability validation during simultaneous bookings.

## Conclusion

Cinema Management System demonstrates the process of designing and implementing a relational database for a real-world cinema environment.

The project applies conceptual ER modelling, relational database design, SQL implementation, primary and foreign keys, constraints, and database consistency principles.

## Author

**Karim Al Ajami**
