## 1

SQL - Structured Query Language - is a programming language designed to manage data stored in relational databases. SQL operates through simple, declarative statements. This keeps data accurate and secure, and helps maintain the integrity of databases, regardless of size.

The statements in this module, use SQLite Relational Database Management System (RDBMS).

Example SQL command (celebs is the name of the table): `SELECT * FROM celebs;`

***
## 2

A relational database is a database that organizes information into one or more tables. Here the relational database contains one table.
A table is a collection of data organized into rows and columns. Tables are sometimes referred to as relations.
A columns is a set of data values of a particular type.
A row is a single record in a table.

All data stored in a relational database is of a certain data type. Some of the most common data types are:
Integer, a positive or negative whole number.
Text, a text string.
Date, the date formatted as YYYY-MM-DD for the year, month, and day.
Real, a decimal value.

***
## 3

```
CREATE TABLE table_name (
 column_1 data_type,
 column_2 data_type,
 column_3 data_type
);
```

CREATE TABLE is a clause. Clauses perform specific tasks in SQL. By convention, clauses are written in capital letters. Clauses can also be referred to as commands. table_name refers to the name of the table that the command is applied to. (column_1 data_type, column_2 data_type, column_3 data_type) is a parameter. A parameter is a list of columns, data types or values that are passed for a clause as an argument. Here, the parameter is a list of columns names and the associated data type.

```
CREATE TABLE celebs (
 id INTEGER,
 name TEXT,
 age INTEGER
);
```

***
## 4

```
CREATE TABLE celebs (
 id INTEGER,
 name TEXT,
 age INTEGER
);
```

This CREATE statement creates a new table in the database named celebs. CREATE TABLE is a clause that tells SQL you want to create a new table. celebs is the name of the table. (id INTEGER, name TEXT, age INTEGER) is a list of parameters defining each column in the table and its data type.

Add a row to the table: `INSERT INTO celebs (id, name, age) VALUES (1, 'Sam Legros', 21)`

View the row we just created: `SELECT * FROM celebs`

***
## 5

`INSERT INTO celebs (id, name, age) VALUES (1, 'Sam Legros', 21)`

This INSERT statement inserts new rows into a table. You can use the INSERT statement when you want to add new records.
INSERT INTO is a clause that adds the specified rows or row.
celebs is the name of the table the row is added to.
(id, name, age) is a parameter identifying the columns that data will be inserted into.
VALUES is a clause that indicates the data being inserted into.

(1, 'Sam Legros', 21) is a parameter identifying the values being inserted. 1 is an integer that will be inserted into the id column. 'Sam Legros' is text that will be inserted into the name column. 21 is an integer that will be inserted into the age column.

Look at the names in the table: `SELECT name FROM celebs`

***
## 