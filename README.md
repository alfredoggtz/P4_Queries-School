# School Management Database System

## Overview
This project consists of a relational database schema designed to manage a simple school system. It handles the tracking of students, teachers, classes, weekly schedules, enrollments, and grades. The system is built using SQL and is designed for compatibility with MySQL.

## Files
* `school_database_simple.sql`: The main SQL script that initializes the database, creates the tables, sets up relationships, and populates the tables with data.

## Database Schema
The database `school_management` consists of 6 core entities:

1.  **Students:** Stores student personal info, contact details, and current grade level.
2.  **Teachers:** Stores teacher profiles and subject specializations.
3.  **Classes:** Links subjects, teachers, rooms, and academic terms.
4.  **Schedules:** Defines the weekly timing (Day/Start/End) for each class.
5.  **Enrollments:** A join table linking Students to Classes, tracking status (active/dropped).
6.  **Grades:** records assessment scores (quizzes, midterms, etc.) for specific enrollments.

## Installation & Setup

1.  **Prerequisites:** Ensure you have a MySQL server installed (e.g., MySQL Workbench, XAMPP, or a local command line interface).
2.  **Create Database:**
    Open your SQL client and run the provided script `school_database_simple.sql`.
    ```sql
    source /path/to/school_database_simple.sql;
    ```
    *Alternatively, copy and paste the file content into your query editor and execute all.*