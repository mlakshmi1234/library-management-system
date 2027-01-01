# 📚 LIBRARY MANAGEMENT SYSTEM

## Practicum 3 --- Functional and Non-Functional Requirements

**Project type:** Mini Project\
**Application:** Library Management System (LibraDesk)\
**Purpose:** To manage library books, students, and book
borrowing/return activities.

------------------------------------------------------------------------

## 🌟 1. Introduction

The Library Management System is a mini-project designed to make basic
library activities easier to manage. The application provides a
dashboard and separate modules for book management, student management,
and transaction management.

This document identifies the **functional requirements** (what the
system must do) and **non-functional requirements** (how the system
should work).

## 🎯 2. Objectives

-   Maintain book details in an organised manner.
-   Maintain student information.
-   Record book issue and return activities.
-   Display a summary of library information on the dashboard.
-   Make common library tasks easier for the administrator.

## ⚙️ 3. Functional Requirements

Functional requirements describe the services and operations provided by
the system.

  -----------------------------------------------------------------------
  ID                      Module                  Requirement
  ----------------------- ----------------------- -----------------------
  FR-01                   Login                   The system shall
                                                  provide an admin login
                                                  screen.

  FR-02                   Dashboard               The system shall
                                                  display an overview of
                                                  library information,
                                                  such as book copies and
                                                  student details.

  FR-03                   Book Management         The administrator shall
                                                  be able to add new book
                                                  details.

  FR-04                   Book Management         The administrator shall
                                                  be able to view and
                                                  search for books.

  FR-05                   Book Management         The administrator shall
                                                  be able to update book
                                                  information.

  FR-06                   Student Management      The administrator shall
                                                  be able to register and
                                                  view student details.

  FR-07                   Student Management      The administrator shall
                                                  be able to update
                                                  student information.

  FR-08                   Transaction Management  The administrator shall
                                                  be able to record the
                                                  issue of a book to a
                                                  student.

  FR-09                   Transaction Management  The administrator shall
                                                  be able to record the
                                                  return of an issued
                                                  book.

  FR-10                   Transactions            The system shall
                                                  display borrowing and
                                                  return transaction
                                                  details.
  -----------------------------------------------------------------------

## 🛡️ 4. Non-Functional Requirements

Non-functional requirements describe the quality, usability, and
operating conditions of the system.

  -----------------------------------------------------------------------
  ID                      Quality                 Requirement
  ----------------------- ----------------------- -----------------------
  NFR-01                  Usability               The application should
                                                  have a simple and
                                                  user-friendly
                                                  interface.

  NFR-02                  Performance             Pages and common
                                                  operations should
                                                  respond within a
                                                  reasonable time on a
                                                  supported device.

  NFR-03                  Reliability             The system should
                                                  handle valid user
                                                  inputs correctly and
                                                  show clear feedback for
                                                  invalid inputs.

  NFR-04                  Security                Access to
                                                  administration features
                                                  should be restricted
                                                  through the login
                                                  screen.

  NFR-05                  Accuracy                Book, student, and
                                                  transaction details
                                                  should be displayed and
                                                  updated accurately.

  NFR-06                  Maintainability         The project files
                                                  should be organised so
                                                  that the application
                                                  can be updated easily.

  NFR-07                  Compatibility           The application should
                                                  work in a modern web
                                                  browser such as Google
                                                  Chrome.

  NFR-08                  Accessibility           Text, labels, and
                                                  controls should be
                                                  clear and readable.
  -----------------------------------------------------------------------

## 🧩 5. Main System Modules

The Library Management System is divided into the following modules:

1.  **Dashboard:** Displays a summary of library information.
2.  **Book Management:** Handles adding, viewing, searching, and
    updating book details.
3.  **Student Management:** Handles student registration and student
    information.
4.  **Transaction Management:** Handles book issue and return records.

## 🔄 6. Basic System Workflow

1.  The administrator opens the Library Management System.
2.  The administrator enters the login details.
3.  After successful login, the dashboard is displayed.
4.  The administrator manages book and student information.
5.  When a book is borrowed, the administrator records an issue
    transaction.
6.  When the book is returned, the administrator records the return
    transaction.
7.  The administrator can review the available information and
    transaction details.

## 📌 7. Conclusion

The functional and non-functional requirements define the expected
features and quality of the Library Management System. These
requirements provide a clear guide for developing, testing, and
maintaining the mini-project.

------------------------------------------------------------------------

**Practicum 3 completed:** Requirements identified and documented for
the Library Management System.

*Note: This document describes the intended requirements of the
mini-project. Actual features and security depend on the implementation
of the application.*
