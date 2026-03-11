# hotel-management-using-jdbc
# Hotel Reservation System (Java + MySQL)

## Overview

The **Hotel Reservation System** is a console-based Java application that allows users to manage hotel room reservations. The system connects to a MySQL database using JDBC and provides functionality to create, view, update, and delete reservations.

This project demonstrates the use of:

* Java JDBC
* MySQL database integration
* CRUD operations
* Console-based user interaction

---

## Features

1. **Reserve a Room**

   * Add a new reservation with guest name, room number, and contact number.

2. **View Reservations**

   * Display all current reservations in a formatted table.

3. **Get Room Number**

   * Retrieve a room number using reservation ID and guest name.

4. **Update Reservation**

   * Modify guest name, room number, or contact number.

5. **Delete Reservation**

   * Remove an existing reservation using reservation ID.

6. **Exit System**

   * Gracefully exit the application with a countdown.

---

## Technologies Used

* **Java**
* **JDBC (Java Database Connectivity)**
* **MySQL**
* **SQL**
* **Console-based UI**

---

## Project Structure

```
HotelReservationSystem
│
├── HotelReservationSystem.java
└── README.md
```

---

## Database Setup

### 1. Create Database

```sql
CREATE DATABASE hotel_db;
```

### 2. Use Database

```sql
USE hotel_db;
```

### 3. Create Table

```sql
CREATE TABLE reservations (
    reservation_id INT AUTO_INCREMENT PRIMARY KEY,
    guest_name VARCHAR(100) NOT NULL,
    room_number INT NOT NULL,
    contact_number VARCHAR(15) NOT NULL,
    reservation_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## Database Configuration

Update the following credentials in the Java code if necessary:

```java
private static final String url = "jdbc:mysql://localhost:3306/hotel_db";
private static final String username = "root";
private static final String password = "Admin@123";
```

---

## MySQL JDBC Driver

Download and add **MySQL Connector/J** to your project.

Official download:
https://dev.mysql.com/downloads/connector/j/

Add the `.jar` file to your project's classpath.

---

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/your-username/hotel-reservation-system.git
```

### 2. Compile the program

```bash
javac HotelReservationSystem.java
```

### 3. Run the program

```bash
java HotelReservationSystem
```

---

## Application Menu

```
HOTEL MANAGEMENT SYSTEM

1. Reserve a room
2. View Reservations
3. Get Room Number
4. Update Reservations
5. Delete Reservations
0. Exit
```

---

## Example Output

```
Current Reservations:

+----------------+-----------------+---------------+----------------------+-------------------------+
| Reservation ID | Guest           | Room Number   | Contact Number      | Reservation Date        |
+----------------+-----------------+---------------+----------------------+-------------------------+
| 1              | John            | 101           | 9876543210          | 2026-03-10 18:23:10     |
+----------------+-----------------+---------------+----------------------+-------------------------+
```

---

## Key Concepts Demonstrated

* JDBC connection with MySQL
* SQL CRUD operations
* Prepared database queries
* Exception handling
* Console-based user interface
* Modular Java methods

---

## Possible Improvements

* Use **PreparedStatement** to prevent SQL Injection.
* Add **room availability checking**.
* Implement **login authentication for admin**.
* Convert the application into a **GUI using Java Swing or JavaFX**.
* Add **check-in / check-out functionality**.

---

## Author

Developed as a **Java JDBC project for learning database connectivity and CRUD operations**.

---

## License

This project is open-source and free to use for educational purposes.
