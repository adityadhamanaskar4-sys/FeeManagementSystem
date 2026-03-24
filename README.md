# Fee Management System

A Java-based desktop application to manage student fees, handle payments, track due fees, and search for student records. Built using Java Swing for the graphical user interface and MySQL for database management.

## Features

- **User Authentication**: Secure login mechanism to access the system.
- **Home Dashboard**: Centralized homepage to navigate to different modules of the system.
- **Add Student**: Easily register new students along with their fee structure.
- **Pay Fees**: Process fee payments for enrolled students.
- **Due Fees Dashboard**: Track and view a list of students with outstanding fee balances.
- **Search System**: Search for specific student fee records quickly and efficiently.

## Technologies Used

- **Frontend**: Java Swing (GUI)
- **Backend**: Java (JDK 8 or higher recommended)
- **Database**: MySQL
- **Database Connectivity**: JDBC (MySQL Connector/J)
- **IDE**: NetBeans IDE

## Project Structure

```text
FeeManagementSystem/
├── src/                # Contains all Java source files and UI forms
│   ├── AddStudent.java
│   ├── DueFeesPage.java
│   ├── HomePage.java
│   ├── LoginPage.java
│   ├── PayFeesPage.java
│   ├── SearchPage.java
│   └── *.form files    # NetBeans GUI builder files
├── feemanagementdb (1).sql # Database schema and initial setup script
└── build.xml           # Ant build script
```

## Setup Instructions

### Prerequisites
1. **Java Development Kit (JDK)**: Make sure JDK is installed on your system.
2. **MySQL Server**: Ensure MySQL is installed and running locally on port `3306`.
3. **NetBeans IDE** (Recommended): For opening and running the project easily.
4. **MySQL JDBC Driver** (`mysql-connector-java`): Ensure the driver library is added to the project's classpath.

### Database Setup
1. Open your MySQL client (e.g., MySQL Workbench, phpMyAdmin, or command line).
2. Create a new database named `FeeManagementDB`:
   ```sql
   CREATE DATABASE FeeManagementDB;
   ```
3. Import the provided SQL script to set up the schema and tables:
   - File: `feemanagementdb (1).sql`
   - You can run this command in your terminal/command prompt:
     ```bash
     mysql -u root -p FeeManagementDB < "feemanagementdb (1).sql"
     ```

### Running the Application
1. Open NetBeans IDE.
2. Go to `File` > `Open Project...` and select the `FeeManagementSystem` folder.
3. Ensure the MySQL JDBC library is added:
   - Right-click on `Libraries` in the project tree.
   - Select `Add Library...` or `Add JAR/Folder...`.
   - Add the `mysql-connector-java-x.x.xx.jar` file.
4. Run the project (typically `F6` or the green play button).
5. The **Login Page** will appear. 
   - Note: The system currently authenticates by trying to establish a direct connection to the database using the provided username and password. Enter your valid MySQL credentials (e.g., username `root`, and your MySQL password) to log in.

## Screenshots / Resources
The project contains several image assets (e.g., avatars and icons) inside the `src` package used to style the UI elements.

