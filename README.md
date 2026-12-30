# Hospital Management System

A desktop-based Hospital Management System developed using **C++20, Qt 6 Widgets, and MySQL**. The application provides a graphical interface for managing patient records, doctor information, and hospital appointments through database operations.

This project was developed as a second-year B.Tech CSE mini-project to demonstrate practical applications of Object-Oriented Programming, database management, SQL queries, and desktop application development.

## Overview

The Hospital Management System aims to simplify basic hospital administration by providing a centralized platform to manage patient information, doctor records, and appointments.

The application features a clean white and light-blue interface with a navigation sidebar and a dashboard displaying hospital statistics. Users can perform various operations through the graphical interface without directly interacting with the database.

The project uses Qt 6 for the user interface, C++20 for application logic, and MySQL for persistent data storage.

## Features

### 1. Dashboard

- Displays the total number of registered patients.
- Displays the total number of registered doctors.
- Shows the number of scheduled appointments.
- Retrieves statistics directly from the MySQL database using SQL aggregate queries.
- Provides a simple navigation interface for accessing different modules.

### 2. Patient Management

Supports complete CRUD (Create, Read, Update, Delete) operations.

- **Add Patient:** Register new patients with details such as name, age, gender, and contact information.
- **View Patients:** Display all registered patients in a structured table.
- **Search Patient:** Find a patient using their unique Patient ID.
- **Update Patient:** Select an existing patient and modify their information.
- **Delete Patient:** Remove patient records after confirmation.

The application uses parameterized SQL queries to perform database operations safely.

### 3. Doctor Management

Provides functionality to manage hospital doctor records.

- Register new doctors.
- Store doctor names, specializations, and contact information.
- Display all registered doctors.
- Search doctors using their unique Doctor ID.
- Delete doctor records with confirmation.

### 4. Appointment Management

Allows users to manage appointments between registered patients and doctors.

- Schedule appointments by selecting a patient and doctor from dynamically populated dropdown menus.
- Select appointment dates using a calendar date picker.
- Set appointment status as Booked or Cancelled.
- Search appointments using Patient ID.
- Cancel appointments by updating their status in the database.
- Delete appointment records when required.

### 5. Database Management

- MySQL integration using Qt SQL.
- Uses the QMYSQL database driver.
- Executes parameterized queries using `QSqlQuery`.
- Maintains relationships between patients, doctors, and appointments through foreign keys.
- Includes a dedicated Database Settings section to configure connection details such as host, port, username, and password.

## Technology Stack

| Technology | Purpose |
|---|---|
| C++20 | Core application development |
| Qt 6 Widgets | Graphical user interface |
| Qt SQL | Database connectivity |
| MySQL | Relational database |
| QMYSQL | Qt MySQL database driver |
| CMake | Build configuration |
| Visual Studio Code | Development environment |
| Git and GitHub | Version control |

## Project Structure

```text
Hospital-Management-System/
│
├── CMakeLists.txt
├── main.cpp
│
├── Database.h
├── Database.cpp
│
├── Patient.h
├── Patient.cpp
│
├── Doctor.h
├── Doctor.cpp
│
├── Appointment.h
├── Appointment.cpp
│
├── MainWindow.h
├── MainWindow.cpp
│
├── database.sql
├── README.md
│
└── .vscode/
    ├── settings.json
    ├── tasks.json
    └── c_cpp_properties.json
```

### File Description

| File | Description |
|---|---|
| `main.cpp` | Entry point of the application. |
| `Database.h/.cpp` | Handles database connections and dashboard statistics. |
| `Patient.h/.cpp` | Contains patient-related data and database operations. |
| `Doctor.h/.cpp` | Contains doctor-related data and database operations. |
| `Appointment.h/.cpp` | Handles appointment-related operations and booking logic. |
| `MainWindow.h/.cpp` | Implements the graphical interface and event handling. |
| `database.sql` | Contains SQL commands for database and table creation, along with sample data. |
| `CMakeLists.txt` | Defines project configuration and build dependencies. |

## Installation and Setup

The following instructions explain how to install and run the application on macOS.

### Prerequisites

Make sure the following software is installed:

- macOS
- C++20-compatible compiler
- Qt 6
- MySQL Server
- CMake
- Homebrew
- Visual Studio Code (optional)

### 1. Install Homebrew

If Homebrew is not already installed, open Terminal and execute:

```bash
/bin/bash -c "$(curl
