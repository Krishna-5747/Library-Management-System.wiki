1. Home – Library Management System

Project Overview

The Library Management System is a Python-based application developed for the COM5013 Algorithms and Data Structures module.

The main purpose of this project is to manage library operations efficiently, including book management, user registration, borrowing and returning books.

The application uses different algorithms and data structures to organise, search and process library information.

Main Features

- Add new books
- Search for books
- Update book information
- Delete books
- Register users
- Display users
- Borrow books
- Return books
- Display borrowed books
- Display available books
- Sort books by title
- Save and load library data

Technologies Used

- Programming language: Python
- IDE: Visual Studio Code
- Version control: Git and GitHub
- Data storage: JSON
- Testing: Python testing framework

Project Aim

The aim is to develop a functional library management application while demonstrating an understanding of algorithms, data structures, computational complexity and software testing.

2. Project Requirements

Functional Requirements

1. The system should allow users to add new books.
2. The system should allow users to search for books.
3. The system should allow book information to be updated.
4. The system should allow books to be deleted.
5. The system should allow users to register.
6. Users should be able to borrow available books.
7. Users should be able to return borrowed books.
8. The system should display available and borrowed books.
9. The system should sort books by title.
10. The system should save and retrieve information.

Non-functional Requirements

- The application should be easy to use.
- The code should be organised into separate modules.
- The system should handle invalid input.
- The application should prevent invalid borrowing operations.
- Data should remain available after restarting the application.

3. System Design

Project Structure

The project is organised into separate Python modules.

- main.py – Main application and menu.
- library.py – Library management operations.
- models.py – Data models.
- storage.py – Saving and loading data.
- algorithms.py – Searching and sorting algorithms.
- exceptions.py – Custom error handling.
- benchmark.py – Performance benchmarking.

The project also includes documentation, tests and data folders.

Data Storage

The application uses JSON to store library information.

Each book contains information such as:

- Book ID
- Title
- Author
- Publication year
- Borrowed-by information

The borrowed_by field stores a user ID when a book is borrowed. If its value is null, the book is available.

4. Algorithms and Data Structures

Algorithms Used

Linear Search

Linear Search checks elements one by one until the required item is found.

Time complexity:

- Best: O(1)
- Average: O(n)
- Worst: O(n)

Binary Search

Binary Search repeatedly divides a sorted search range into two halves.

Time complexity:

- Best: O(1) for a conventional implementation that stops immediately on a match.
- Average: O(log n)
- Worst: O(log n)

Note: If the implementation continues searching to find the first matching item, the best case may also be O(log n).

Merge Sort

Merge Sort divides the data into smaller parts, sorts them and merges them together.

Time complexity:

- Best: O(n log n)
- Average: O(n log n)
- Worst: O(n log n)

Bubble Sort

Bubble Sort repeatedly compares neighbouring elements and swaps them when necessary.

Time complexity:

- Best: O(n) with an early-exit optimisation.
- Average: O(n²)
- Worst: O(n²)

Purpose

These algorithms allow the project to demonstrate different approaches to searching and sorting data and compare their performance.

5. Development Log

Development Stages

Stage 1: Planning

Selected the Library Management System as the project scenario and identified the main requirements.

Stage 2: Project Structure

Created separate Python files to organise the application's functionality.

Stage 3: Implementation

Developed the main menu, library operations, data models and storage functionality.

Stage 4: Algorithms

Implemented searching and sorting algorithms, including Linear Search, Binary Search, Merge Sort and Bubble Sort.

Stage 5: Testing

Tested the application to identify errors and check that the main features worked correctly.

Stage 6: Final Improvements

Reviewed the code, corrected problems and prepared the application for demonstration.

Add the actual dates and GitHub commits for each stage.

6. Testing and Results

Testing Objectives

Testing was carried out to check that the application works correctly and handles different situations.

Areas Tested

- Adding books
- Searching for books
- Updating books
- Deleting books
- Registering users
- Borrowing books
- Returning books
- Saving and loading information
- Sorting books
- Invalid user input

Boundary and Error Testing

The application should also be checked with:

- Empty data
- Missing book IDs
- Invalid user IDs
- Already borrowed books
- Returning books that are not borrowed
- Empty search results
- Large datasets

Test Results

Insert your actual test results here, including the number of tests passed, failed and any problems discovered.

Do not report a test as passed unless you have actually run it.

7. Issues and Improvements

Development Issues

Document problems encountered during development.

For each issue, include:

1. Issue title
2. Description of the problem
3. Why the problem occurred
4. Steps taken to solve it
5. Final outcome

Example Issue

Issue: Data not saving correctly

Problem:
Library information was not being saved or loaded as expected.

Investigation:
The JSON storage functionality was checked.

Solution:
The storage implementation was reviewed and tested.

Outcome:
Record the actual result after testing.

Future Improvements

Possible future improvements include:

- Graphical user interface
- Web-based library access
- Database integration
- Book reservation functionality
- Improved user authentication
- More advanced performance testing
