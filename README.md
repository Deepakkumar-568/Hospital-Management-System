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
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Verify the installation:

```bash
brew --version
```

### 2. Install Required Dependencies

Install CMake, Qt 6, and MySQL using Homebrew:

```bash
brew install cmake qt mysql
```

Verify the installations:

```bash
cmake --version
mysql --version
```

### 3. Start MySQL Server

Start the MySQL service:

```bash
brew services start mysql
```

To check whether MySQL is running:

```bash
brew services list
```

### 4. Clone the Repository

Clone the project from GitHub:

```bash
git clone <YOUR_REPOSITORY_URL>
```

Navigate to the project directory:

```bash
cd Hospital-Management-System
```

## Database Setup

The application uses MySQL to store patient, doctor, and appointment information.

### 1. Access MySQL

Open the MySQL console:

```bash
mysql -u root
```

If your MySQL root account requires a password:

```bash
mysql -u root -p
```

### 2. Import the Database

The repository includes a `database.sql` file containing the database schema and sample records.

Run the following command from the project directory:

```bash
mysql -u root < database.sql
```

If a password is configured:

```bash
mysql -u root -p < database.sql
```

### 3. Verify Database Creation

Execute:

```bash
mysql -u root -e "USE hospital_management; SHOW TABLES;"
```

The following tables should be available:

```text
appointments
doctors
patients
```

### 4. Database Connection Configuration

The application provides a Database Settings section where users can configure their MySQL connection details.

For a typical local installation:

| Configuration | Value |
|---|---|
| Host | localhost |
| Port | 3306 |
| Database | hospital_management |
| Username | root |
| Password | Your MySQL password |

Make sure the database service is running and the connection credentials are correct before launching the application.

## Building and Running the Application

### Option 1: Using Terminal and CMake

Navigate to the project directory:

```bash
cd "/path/to/Hospital-Management-System"
```

Configure the project using CMake.

For Apple Silicon Macs:

```bash
cmake -B build -S . \
-DCMAKE_PREFIX_PATH="/opt/homebrew/opt/qt"
```

For Intel Macs:

```bash
cmake -B build -S . \
-DCMAKE_PREFIX_PATH="/usr/local/opt/qt"
```

Build the application:

```bash
cmake --build build -j4
```

After successful compilation, launch the application:

```bash
open build/HospitalManagement.app
```

Alternatively, execute the application directly:

```bash
./build/HospitalManagement.app/Contents/MacOS/HospitalManagement
```

### Option 2: Using Visual Studio Code

1. Open the project folder in Visual Studio Code.

```bash
code .
```

2. Install the following extensions:
   - C/C++ by Microsoft
   - CMake Tools by Microsoft

3. Open the Command Palette using `Cmd + Shift + P`.

4. Select `CMake: Select a Kit` and choose Apple Clang.

5. Run `CMake: Configure` to configure the project.

6. Run `CMake: Build` to compile the application.

7. Launch the generated application using the configured run task or executable.

## Database Design

The application uses a relational database consisting of three main tables.

### Patients Table

Stores information about registered patients.

Typical fields include:

- Patient ID (Primary Key)
- Patient Name
- Age
- Gender
- Contact Information

### Doctors Table

Stores information about hospital doctors.

Typical fields include:

- Doctor ID (Primary Key)
- Doctor Name
- Specialization
- Contact Information

### Appointments Table

Stores appointment information and connects patients with doctors.

Typical fields include:

- Appointment ID (Primary Key)
- Patient ID (Foreign Key)
- Doctor ID (Foreign Key)
- Appointment Date
- Appointment Status

### Table Relationships

- One patient can have multiple appointments.
- One doctor can have multiple appointments.
- Each appointment belongs to one patient and one doctor.
- Foreign keys maintain relationships between the tables.
- `ON DELETE CASCADE` automatically removes associated appointments when a referenced patient or doctor is deleted, where configured.

## Application Architecture

The project follows a modular structure to keep the graphical interface, application logic, and database operations separate.

### Presentation Layer

Implemented using Qt 6 Widgets.

Responsible for:
- Displaying application windows and forms.
- Handling user interactions.
- Managing tables, buttons, dropdown menus, and date pickers.
- Connecting GUI events to application functions.

### Application Layer

Implemented using C++ classes.

Responsible for:
- Patient management.
- Doctor management.
- Appointment management.
- Input validation.
- Coordinating database operations.

### Database Layer

Implemented using Qt SQL and MySQL.

Responsible for:
- Establishing database connections.
- Executing SQL queries.
- Retrieving records.
- Inserting, updating, and deleting information.

## Security and Data Validation

The application uses prepared statements for database operations to reduce the risk of SQL injection.

Example:

```cpp
QSqlQuery query;

query.prepare(
    "SELECT * FROM patients WHERE patient_id = :id"
);

query.bindValue(":id", patientId);

query.exec();
```

Other implemented practices include:

- Input validation before database operations.
- Primary and foreign key constraints.
- Confirmation dialogs before deleting records.
- Parameter binding for user-provided SQL values.

This project is intended for academic and educational purposes. A production hospital management system would require additional security measures, authentication, authorization, encryption, audit logging, and compliance with applicable healthcare data protection requirements.

## Troubleshooting

### QMYSQL Driver Not Available

If the application displays the following error:

```text
QMYSQL driver is not available.
Available drivers: QSQLITE, ...
```

It usually means the MySQL driver plugin is missing or incompatible with the installed Qt version.

Check the available SQL drivers:

```cpp
qDebug() << QSqlDatabase::drivers();
```

If QMYSQL is missing, install or build the appropriate Qt MySQL driver plugin.

The plugin must be compatible with:

- Your installed Qt version.
- Your compiler and architecture.
- Your MySQL client library.

To locate the Qt plugin directory:

```bash
qtpaths6 --plugin-dir
```

To inspect the plugin's linked libraries:

```bash
otool -L /path/to/libqsqlmysql.dylib
```

Note that simply installing MySQL does not automatically guarantee that the QMYSQL plugin is available.

### MySQL Connection Failed

Check the following:

- MySQL service is running.
- Host and port are correct.
- Database name is correct.
- Username and password are valid.
- Database tables have been created successfully.

Restart the MySQL service if necessary:

```bash
brew services restart mysql
```

### CMake Cannot Find Qt

Verify the Qt installation path and configure the project again using the correct `CMAKE_PREFIX_PATH`.

### Build Errors

If you encounter configuration or compilation problems, remove the existing build directory and rebuild:

```bash
rm -rf build

cmake -B build -S .
cmake --build build -j4
```

## Concepts Demonstrated

This project demonstrates practical implementation of the following programming and database concepts:

| Concept | Implementation |
|---|---|
| Encapsulation | Patient, Doctor, and Appointment classes manage their respective data. |
| Abstraction | Database operations are separated from GUI implementation. |
| Object-Oriented Programming | Uses classes, objects, member functions, and access specifiers. |
| Separation of Concerns | Different classes handle different responsibilities. |
| CRUD Operations | Supports creating, reading, updating, and deleting records. |
| Prepared Statements | Uses parameter binding with QSqlQuery. |
| Relational Database | Uses primary keys and foreign keys to maintain relationships. |
| Qt Signals and Slots | Connects user interactions with application functions. |
| SQL Aggregation | Uses COUNT(*) to calculate dashboard statistics. |
| Event-Driven Programming | Executes application functions in response to GUI events. |

## Future Improvements

The application can be extended with additional functionality, including:

- User login and authentication.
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

## Contributing

Contributions, suggestions, and improvements are welcome.

To contribute:

1. Fork the repository.
2. Create a new branch:

```bash
git checkout -b feature/your-feature-name
```

3. Make your changes.
4. Commit your changes:

```bash
git add .
git commit -m "Add: describe your changes"
```

5. Push your branch:

```bash
git push origin feature/your-feature-name
```

6. Open a Pull Request.



