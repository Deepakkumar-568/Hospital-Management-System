# Hospital Management System

A desktop-based Hospital Management System developed using C++20, Qt 6 Widgets, and MySQL. The application provides a graphical interface for managing patients, doctors, and hospital appointments through database operations.

This project was developed as a B.Tech CSE academic mini-project to demonstrate the practical implementation of Object-Oriented Programming, database management, SQL queries, and desktop application development.

## Overview

The Hospital Management System provides a centralized platform for handling basic hospital administration tasks. It allows users to register patients, manage doctor information, schedule appointments, and maintain records through an easy-to-use desktop interface.

The application uses Qt 6 Widgets for its graphical user interface, C++20 for application logic, and MySQL for storing and managing data.

The interface follows a clean white and light-blue medical theme with a sidebar for navigation and a dashboard displaying hospital statistics.

## Features

### 1. Dashboard

- Displays the total number of registered patients.
- Displays the total number of registered doctors.
- Shows the number of scheduled appointments.
- Retrieves statistics directly from the MySQL database using SQL COUNT queries.
- Provides navigation to different application modules.

### 2. Patient Management

Supports complete CRUD (Create, Read, Update, Delete) operations.

- Add new patients with details such as name, age, gender, and contact information.
- View all registered patients in a structured table.
- Search for patients using their unique Patient ID.
- Update existing patient information.
- Delete patient records with a confirmation dialog.

### 3. Doctor Management

Provides functionality to manage hospital doctor records.

- Register new doctors.
- Store doctor names, specializations, and contact information.
- Display all registered doctors.
- Search doctors using their unique Doctor ID.
- Delete doctor records with confirmation.

### 4. Appointment Management

Allows users to schedule and manage appointments between registered patients and doctors.

- Schedule appointments by selecting registered patients and doctors from dropdown menus.
- Select appointment dates using a calendar date picker.
- Set appointment status as Booked or Cancelled.
- Search appointments using Patient ID.
- Cancel appointments by updating their status in the database.
- Delete appointment records when required.

### 5. Database Management

- MySQL integration using Qt SQL.
- Uses the QMYSQL database driver.
- Executes parameterized SQL queries using QSqlQuery.
- Maintains relationships between patients, doctors, and appointments through foreign keys.
- Includes a Database Settings section for configuring connection details such as host, port, username, and password.

## Technology Stack

| Technology | Purpose |
|---|---|
| C++20 | Core application development |
| Qt 6 Widgets | Graphical user interface |
| Qt SQL | Database connectivity |
| MySQL | Relational database management |
| QMYSQL | Qt MySQL database driver |
| CMake | Build system and project configuration |
| Apple Clang / GCC | C++ compiler |
| Visual Studio Code | Development environment |
| Git and GitHub | Version control |

## Project Structure

```text
Hospital-Management-System/
│
├── README.md
│
└── Hospital Management System/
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
    │
    ├── README.md
    │
    └── .vscode/
        ├── settings.json
        ├── tasks.json
        └── c_cpp_properties.json
```

Note: The repository's main documentation is maintained in the root-level README.md. The inner README.md can be removed after transferring any required documentation to the root file.

### File Description

| File | Description |
|---|---|
| main.cpp | Entry point of the Qt application. |
| Database.h/.cpp | Manages database connectivity and dashboard statistics. |
| Patient.h/.cpp | Handles patient information and database operations. |
| Doctor.h/.cpp | Handles doctor information and database operations. |
| Appointment.h/.cpp | Handles appointment management and database operations. |
| MainWindow.h/.cpp | Implements the graphical interface and event handling. |
| database.sql | Contains database creation, table definitions, and sample data. |
| CMakeLists.txt | Configures the project and its build dependencies. |

## Installation and Setup

The following instructions explain how to download, configure, build, and run the application on macOS.

### Prerequisites

Before starting, make sure the following software is installed:

- macOS
- Homebrew
- C++20-compatible compiler
- CMake
- Qt 6
- MySQL Server
- Qt MySQL (QMYSQL) driver
- Visual Studio Code (optional)

### Step 1: Install Dependencies

If the required dependencies are not already installed, use Homebrew:

```bash
brew install cmake qt mysql
```

Verify the installations:

```bash
cmake --version
mysql --version
```

Check your C++ compiler:

```bash
clang++ --version
```

### Step 2: Clone the Repository

Clone the GitHub repository:

```bash
git clone https://github.com/Deepakkumar-568/Hospital-Management-System.git
```

Navigate to the downloaded repository:

```bash
cd Hospital-Management-System
```

### Step 3: Navigate to the Application Directory

The actual C++ project files and CMakeLists.txt are inside the `Hospital Management System` directory.

Navigate into it:

```bash
cd "Hospital Management System"
```

Verify that you are in the correct directory:

```bash
ls
```

You should see files such as:

```text
CMakeLists.txt
main.cpp
Database.cpp
Database.h
Patient.cpp
Patient.h
Doctor.cpp
Doctor.h
Appointment.cpp
Appointment.h
MainWindow.cpp
MainWindow.h
database.sql
```

Important: All subsequent build and database commands should be executed from this directory.

## Database Configuration

The application uses MySQL to store patient, doctor, and appointment information.

### Step 4: Start MySQL Server

Start the MySQL service:

```bash
brew services start mysql
```

To check whether MySQL is running:

```bash
brew services list
```

### Step 5: Import the Database

Make sure you are inside the `Hospital Management System` directory containing `database.sql`.

Import the database using:

```bash
mysql -u root < database.sql
```

If your MySQL root account requires a password:

```bash
mysql -u root -p < database.sql
```

This executes the SQL script to create the database, tables, and sample records.

### Step 6: Verify Database Creation

Run:

```bash
mysql -u root -e "USE hospital_management; SHOW TABLES;"
```

If your MySQL account requires a password:

```bash
mysql -u root -p -e "USE hospital_management; SHOW TABLES;"
```

The following tables should be available:

```text
appointments
doctors
patients
```

### Database Connection Settings

The application includes a Database Settings section for configuring the MySQL connection.

Typical local configuration:

| Setting | Value |
|---|---|
| Host | localhost |
| Port | 3306 |
| Database | hospital_management |
| Username | root |
| Password | Your MySQL password |

Make sure the MySQL service is running and the connection credentials are correct.

## Building and Running the Application

After completing the database setup, follow these steps to build and launch the application.

### Step 7: Configure the Project Using CMake

For Apple Silicon Macs (M1, M2, M3, M4 and later):

```bash
cmake -B build -S . -DCMAKE_PREFIX_PATH="/opt/homebrew/opt/qt"
```

For Intel-based Macs:

```bash
cmake -B build -S . -DCMAKE_PREFIX_PATH="/usr/local/opt/qt"
```

CMake generates the necessary build files inside the `build` directory.

### Step 8: Compile the Application

Run:

```bash
cmake --build build -j4
```

Wait until compilation finishes successfully.

The expected final output should include:

```text
[100%] Built target HospitalManagement
```

### Step 9: Run the Application

Launch the generated executable:

```bash
./build/HospitalManagement
```

The Hospital Management System desktop application should now open.

The application will attempt to establish a connection with the MySQL database.

A successful connection may display a message similar to:

```text
Successfully connected to MySQL database: "hospital_management"
```

## Running the Project in the Future

Once the project has been configured and compiled successfully, you do not need to repeat the entire installation process every time.

Whenever you want to launch the application:

1. Open the project directory in VS Code.
2. Open the integrated terminal.
3. Navigate to the application directory if necessary.
4. Make sure MySQL is running.
5. Execute the application.

```bash
cd "Hospital Management System"

./build/HospitalManagement
```

If you modify the C++ source code, rebuild the application before running it:

```bash
cmake --build build -j4
```

If you move the project to a different directory and CMake reports a cache-location error, remove the old generated build directory and configure again:

```bash
rm -rf build

cmake -B build -S . -DCMAKE_PREFIX_PATH="/opt/homebrew/opt/qt"

cmake --build build -j4
```

## Opening the Project in Visual Studio Code

You can also work with the project using Visual Studio Code.

From the repository root:

```bash
cd "Hospital Management System"
code .
```

Recommended VS Code extensions:

- C/C++ by Microsoft
- CMake Tools by Microsoft

Select Apple Clang as the compiler kit, configure the project using CMake Tools, and build the application.

## Troubleshooting

### 1. QMYSQL Driver Not Available

If the application displays:

```text
QMYSQL driver is not available.
Available drivers: QSQLITE, ...
```

This indicates that the Qt MySQL driver plugin is missing, incompatible, or cannot load its required MySQL client library.

Check the SQL drivers available in your Qt installation:

```cpp
qDebug() << QSqlDatabase::drivers();
```

If QMYSQL is missing, install or build a MySQL driver plugin compatible with your installed Qt version and architecture.

The plugin and Qt installation must use compatible:

- Qt versions.
- Compiler and architecture.
- MySQL client libraries.

Installing MySQL alone does not guarantee that the QMYSQL plugin is available.

### 2. MySQL Connection Failed

Check the following:

- MySQL service is running.
- Host and port are correct.
- Database name is correct.
- Username and password are valid.
- The database and required tables have been created.

Restart MySQL if necessary:

```bash
brew services restart mysql
```

### 3. CMake Cannot Find Qt

Verify that Qt 6 is installed and that the correct installation path is supplied through `CMAKE_PREFIX_PATH`.

For Apple Silicon Macs:

```bash
cmake -B build -S . -DCMAKE_PREFIX_PATH="/opt/homebrew/opt/qt"
```

### 4. CMake Cache Error

If CMake reports that the build directory or source directory does not match the previously configured location, remove the old build directory and configure again:

```bash
rm -rf build

cmake -B build -S . -DCMAKE_PREFIX_PATH="/opt/homebrew/opt/qt"
```

### 5. Application Executable Not Found

If the executable cannot be found, rebuild the project:

```bash
cmake --build build -j4
```

Check the generated executable:

```bash
ls -l build/HospitalManagement
```

Then launch it:

```bash
./build/HospitalManagement
```

## Security and Data Validation

The application uses prepared SQL statements to reduce the risk of SQL injection.

Example:

```cpp
QSqlQuery query;

query.prepare(
    "SELECT * FROM patients WHERE patient_id = :id"
);

query.bindValue(":id", patientId);

query.exec();
```

Other database and application practices include:

- Input validation before database operations.
- Primary and foreign key constraints.
- Confirmation dialogs before deleting records.
- Parameter binding for user-provided SQL values.
- Relational database constraints for maintaining data consistency.

This project is intended for academic and educational purposes. A production hospital management system would require additional security measures, authentication, authorization, encryption, audit logging, and compliance with applicable healthcare data protection requirements.

## Concepts Demonstrated

| Concept | Implementation |
|---|---|
| Encapsulation | Patient, Doctor, and Appointment classes manage their respective data. |
| Abstraction | Database functionality is separated from GUI implementation. |
| Object-Oriented Programming | Uses classes, objects, access specifiers, and member functions. |
| Separation of Concerns | Different classes handle different application responsibilities. |
| CRUD Operations | Supports creating, reading, updating, and deleting records. |
| Prepared Statements | Uses QSqlQuery parameter binding. |
| Relational Database | Uses primary keys and foreign keys. |
| Qt Signals and Slots | Connects GUI events with application functions. |
| SQL Aggregation | Uses COUNT queries to calculate dashboard statistics. |
| Event-Driven Programming | Responds to user interactions through Qt event handling. |

## Future Improvements

Some possible improvements for future versions include:

- User authentication and login system.
- Separate dashboards for administrators, doctors, and receptionists.
- Patient medical history management.
- Prescription and medicine management.
- Billing and payment management.
- Doctor availability management.
- Appointment conflict detection.
- Appointment reminders and notifications.
- PDF generation for invoices and medical reports.
- Database backup and recovery.
- Improved access control and data security.

