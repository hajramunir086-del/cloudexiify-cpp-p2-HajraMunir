Project Report: Student Management Functions (C++)
Source File: StudentFunctions.cpp
Introduction
This project implements core functions for a Student Management System. It allows users to add student records, validate marks, calculate averages, and store student information in an array.
Objectives
• Maintain student records.
• Calculate average marks.
• Validate user input.
• Demonstrate arrays, structures, functions, and file handling concepts.
Tools & Technologies
Language: C++
Libraries: iostream, fstream, iomanip
Header File: Student.h
Features
• Add new students.
• Automatic student ID generation.
• Input validation (marks between 0 and 100).
• Average calculation.
• Store records in a fixed-size array (maximum 50 students).
Function Overview
calcAverage(Student s): Returns the average of Math, Physics, and English marks.
addStudent(): Accepts student details, validates marks, calculates the average, and stores the record.
Algorithm
1. Check if maximum student capacity has been reached.
2. Read student information.
3. Validate marks for each subject.
4. Calculate the average marks.
5. Save the student record in the array.
6. Display a success message.
Concepts Used
Structures, arrays, functions, loops, conditional statements, input validation, basic file handling support.
Sample Output
Enter Name: Ali
Roll Number: 101
Math Marks: 90
Physics Marks: 85
English Marks: 88
Student Added Successfully!
Conclusion
This module provides the foundation for a Student Management System by ensuring accurate data entry, average calculation, and organized storage of student records.
CX-INT-2026-CPP-0199
Hajra Munir
