# Library Management System Database

## Overview

This is a simple **Library Management System** database created using MySQL.  
It includes tables for books, authors, publishers, members, and loans.

## Tables

- **Authors** – Stores author information
- **Publishers** – Stores publisher details  
- **Books** – Stores book info and links each book to an author and publisher  
- **Members** – Library members  
- **Loans** – Records books borrowed by members  

## How to Use

1. Open the `library_database.sql` file in MySQL or VS Code.  
2. Run the script to create the database and tables.  
3. Use `USE LibraryDB;` to start working with the database.  
4. You can now insert data or query the tables.

- Primary keys, foreign keys, unique constraints, and NOT NULL fields are included.  
- Loan status uses `ENUM('Borrowed', 'Returned')`.
