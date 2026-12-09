# Library Management System

A Java command-line app backed by a MySQL database for managing a library's books, members and checkouts. Built as a team project for SER 322 (Database Management) at Arizona State University.

**Tech:** Java 21, MySQL, JDBC, Maven, SQL

## Features

- **Books:** add, list, delete and update the number of copies
- **Checkouts:** check out a book and return it
- **Overdue books:** a JOIN query across Checkout, Book and Member that shows who has which overdue book
- A menu that loops until you exit, so every action returns to the main menu

## Database design

The schema has 8 tables, designed from an ER model and mapped to a relational schema:

| Table | What it holds |
| --- | --- |
| Book | Title, ISBN, copies available |
| Author | Author details |
| Topic | Subject categories |
| Member | Library members |
| Employee | Library staff |
| Checkout | Which member has which book, and when it's due |
| Book_Author | Links books and authors (many-to-many) |
| Book_Topic | Links books and topics (many-to-many) |

Foreign keys and constraints are defined in `Databases/librarydb_team_15_create.sql`, and `Databases/librarydb_team15_insert.sql` loads sample data for testing. The ER diagram and relational model are in [`docs/`](docs).

## How the code is organized

```
src/main/java/
  ui/Menu.java          Menu and user input; calls the DAO classes
  dao/BookDao.java      SQL for books
  dao/MemberDao.java    SQL for members
  dao/CheckoutDao.java  SQL for checkouts and the overdue query
  model/                Book, Member and Checkout classes
  db/Db.java            Opens the JDBC connection
  ser322/App.java       Project entry class
Databases/              SQL scripts: create tables, insert sample data, example queries
docs/                   ER diagram, relational model and design documents
```

The DAO (Data Access Object) layer keeps all SQL out of the menu code, so the UI never talks to the database directly.

## How to run it

**You need:** Java JDK 21, Maven 3.9+, MySQL 8

1. Create the database:
   ```sql
   CREATE DATABASE deliverable_4;
   ```
2. Run the SQL scripts in the `Databases/` folder, in this order:
   ```
   Databases/librarydb_team_15_create.sql
   Databases/librarydb_team15_insert.sql
   ```
3. Set your MySQL username and password in `src/main/java/db/Db.java`:
   ```java
   private static final String URL = "jdbc:mysql://localhost:3306/deliverable_4";
   private static final String USER = "your_username_here";
   private static final String PASSWORD = "your_password_here";
   ```
4. Run the app:
   ```bash
   mvn compile
   mvn exec:java -Dexec.mainClass="ui.Menu"
   ```
   Or open the project in IntelliJ IDEA and run `ui.Menu`.

## Team

Built by a 3-person team (Group 15) in SER 322. We designed the database together, from the requirements and ER model through the relational schema, and then built the Java app on top of it.
