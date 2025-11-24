# Java-Lab-Assignment-3
By : Pranav Garg , Roll No. : 2401010034

Student Management System (Advanced Version)

This Java program demonstrates advanced concepts of Java including:
1. Custom Exceptions
2. Multi-threading using Runnable
3. Wrapper Classes (Integer, Double)
4. Auto-boxing & Unboxing
5. Interfaces
6. HashMap (Key–Value based student storage)
7. Input Validation
8. Exception Handling (try, catch, finally)

The system collects a student’s details, validates them, loads data using a thread animation, and stores the record in a HashMap-based manager.

## Features
1. Student Input & Validation
2. Validates roll number, name, email, course
3. Ensures marks are between 0–100
4. Custom Loader Thread
5. Displays a “Loading…” animation using a separate thread
6. Custom Exception
7. StudentNotFoundException used for search operations
8. Wrapper Classes Used
9. Integer for Roll Number
10. Double for Marks
11. Record Management
12. Add student
13. View all students
14. Search student (throws exception)

## Class Overview
1. Class	Description
2. StudentNotFoundException	Custom exception for invalid student search
3. Loader	Thread class showing loading animation
4. Student	Contains roll, name, email, marks, grade
5. RecordActions	Interface for operations
6. StudentManager	Stores and manages student records using HashMap
7. StudentManagementSystem	Main class with input, validation, threading & display
## How to Run
1. Compile the program : javac StudentManagementSystem.java
2. Run it : java StudentManagementSystem
