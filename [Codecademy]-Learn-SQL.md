## Manipulation - 1

SQL - Structured Query Language - is a programming language designed to manage data stored in relational databases. SQL operates through simple, declarative statements. This keeps data accurate and secure, and helps maintain the integrity of databases, regardless of size.

The statements in this module, use SQLite Relational Database Management System (RDBMS).

Example SQL command (celebs is the name of the table): `SELECT * FROM celebs;`

***
## Manipulation - 2

A relational database is a database that organizes information into one or more tables. Here the relational database contains one table.

A table is a collection of data organized into rows and columns. Tables are sometimes referred to as relations.

A columns is a set of data values of a particular type.

A row is a single record in a table.

All data stored in a relational database is of a certain data type. Some of the most common data types are:
- Integer, a positive or negative whole number.
- Text, a text string.
- Date, the date formatted as YYYY-MM-DD for the year, month, and day.
- Real, a decimal value.

***
## Manipulation - 3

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
## Manipulation - 4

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
## Manipulation - 5

`INSERT INTO celebs (id, name, age) VALUES (1, 'Sam Legros', 21)`

This INSERT statement inserts new rows into a table. You can use the INSERT statement when you want to add new records.

INSERT INTO is a clause that adds the specified rows or row.

celebs is the name of the table the row is added to.

(id, name, age) is a parameter identifying the columns that data will be inserted into.

VALUES is a clause that indicates the data being inserted into.

(1, 'Sam Legros', 21) is a parameter identifying the values being inserted. 1 is an integer that will be inserted into the id column. 'Sam Legros' is text that will be inserted into the name column. 21 is an integer that will be inserted into the age column.

Look at the names in the table: `SELECT name FROM celebs;`

***
## Manipulation - 6

`SELECT name FROM celebs;`

SELECT statements are used to fetch data from a database. Here, SELECT returns all data in the name column of the celebs table.

SELECT is a clause that indicates that the statement is a query. You will use SELECT every time you query data from.

FROM celebs specifies the name of the table to query data from. In this statement, data is queried from the celebs table.

Query data from all columns in a table with SELECT: `SELECT * FROM celebs`

[*] is a character that allows you select every column in a table without having to name one individually. Here, the result set contains every column in the celebs table. SELECT statements always return a new table called the result set.

***
## Manipulation - 7

`UPDATE celebs SET age = 22 WHERE id = 1;`

The UPDATE statement edits a row in the table. You can use the UPDATE statement when you want to change existing records.

UPDATE is a clause that edits a row in the table.

celebs in the name of the table.

SET is a clause that indicates the columns to edit. age is the name of the column that is going to be updated. 

22 is the new value that is going to be inserted into the age column.

WHERE is a clause that indicates which row(s) to update with the new column value. Here the row with a 1 in the id column is the row that will have the age updated to 22.

Add a new column to the table:
```
ALTER TABLE celebs ADD COLUMN twitter_handle TEXT;

SELECT * FROM celebs;
```

***
## Manipulation - 8

`ALTER TABLE celebs ADD COLUMN celebs ADD COLUMN twitter_handle TEXT`

The ALTER TABLE statement added a new column to the table. You can use this command when you want to add columns to a table.

ALTER TABLE is a clause that lets you make the specified changes.

celebs is the name of the table that is being changed.

ADD COLUMN is a clause that lets you add a new column to a table. twitter_handle is the name of the new column being added. TEXT is the data type for the new column.

NULL is a special value in SQL that represents missing or unknown data. Here, the rows that existed before the column was added have NULL values for twitter_handle.

Update the table to include a twitter handle:
```
UPDATE celebs SET twitter_handle = '@SamLegros' WHERE id = 4;

SELECT * FROM celebs;
```

Delete all of the rows that have a NULL value in the twitter column: `DELETE FROM celebs WHERE twitter_handle IS NULL;`

***
## Manipulation - 9

`DELETE FROM celebs WHERE twitter_handle IS NULL;`

The DELETE FROM statement deletes one or more rows from a table. You can use the statement when you want to delete existing records.

DELETE FROM is a clause that lets you deletes rows from a table.

celebs is the name of the table we want to delete rows from.

WHERE is a clause that lets you select which rows you want to delete. Here we want to delete all of the rows where the twitter_handle column IS NULL.

IS NULL is a condition is SQL that returns true when the value is NULL and false otherwise.

***
## Manipulation - 10

SQL is a programming language designed to manipulate and manage data stored in relational databases. A relational database is a database that organizes information into one or more tables. A table is a collection of data organized into rows and columns.

A statement is a string of characters that the database recognizes as a valid command.

CREATE TABLE creates a new table.

INSERT INTO adds a new row to a table.

SELECT queries data from a table.

ALTER TABLE changes an existing table.

DELETE FROM deletes rows from a table.

[SQL Glossary](https://www.codecademy.com/articles/sql-commands)
[Relational Database Management Systems](https://www.codecademy.com/articles/sql-rdbms)

***
## Queries - 1

One of the core purposes of the SQL language is to retrieve information stored in a database. This is commonly referred to as querying. Queries allow us to communicate with the database by asking questions and having the result set return data relevant to the question.

Take a look at the name and imdb_rating of every movie in the database: `SELECT name, imdb_rating FROM movies`

***
## Queries - 2

`SELECT name, imdb_rating FROM movies`

We learned that SELECT is used every time you want to query data from a database.

Multiple columns can be queried at once be separating column names with a comma. By specifying name, imdb_rating, the result set contains a name and imdb_rating column.

`SELECT DISTINCT genre FROM movies;`

***
## Queries - 3

`SELECT DISTINCT genre FROM movies;`

SELECT DISTINCT is used to return unique values in the result set. It filters out all duplicate values. Here, the result set lists each genre in the movies table exactly once.

SELECT DISTINCT specifies that the statement is going to be a query that returns unique values in the specified columns.

genre is the name of the column to display in the result set.

FROM movies indicates the table name to query from.

`SELECT * FROM movies WHERE imdb_rating > 8;`

***
## Queries - 4

`SELECT * FROM movies WHERE imdb_rating > 8;`

This statement filters the result set to only include movies with IMDb ratings greater than 8.

WHERE is a clause that indicates you want to filter the result set to include only rows where the following condition is true.

imdb_rating > 8 is a condition that filters the result set. Here, only rows with a value greater than 8 in the imdb_rating column will be returned in the result set.

- [>] is an operator. Operators create a condition that can be evaluated as either true or false. Common operators are used with the WHERE clause are:
- [=] equals
- [!=] not equals
- [>] greater than
- [<] less than
- [>=] greater than or equal to
- [<=] less than or equal to

`SELECT * FROM movies WHERE name LIKE 'Se_en';`

***
## Queries - 5

`SELECT * FROM movies WHERE name LIKE 'Se_en'`

LIKE can be a useful operator when you want to compare similar values. Here, we are comparing two movies with the same name but spelled differently.

LIKE is a special operator used with the WHERE clause to search for a specific pattern in a column.

name LIKE Se_en is a condition evaluating the name column for a specific pattern.

Se_en represents a pattern with a wildcard character. The _ means you can substitute any individual character here without breaking the pattern. The names Seven and Se7en both match this pattern.

`SELECT * FROM movies WHERE name LIKE 'a%';`

`SELECT * FROM movies WHERE name LIKE '%man%'`

***
## Queries - 6

`SELECT * FROM movies WHERE name LIKE 'A%'`

This statement filters the result set to only include movies with names that begin with the letter 'A'.

% is a wildcard character that matches zero or more missing letters in the pattern. A% matches all movies with names that begin with an 'A'. %a matches all movies that end with an 'a'.

`SELECT * FROM movies WHERE name LIKE '%man%'`

You can use % both before and after a pattern. Here, any movie that contains the word "man" in its name will be returned in the result set. Notice, that LIKE is not case sensitive. "Batman" and "Man Of Steel" both appear in the result set.

`SELECT * FROM movies WHERE name BETWEEN 'A' AND 'J'`

`SELECT * FROM movies WHERE year BETWEEN 1990 and 2000`

***
## Queries - 7

The BETWEEN operator is used to filter the result set within a certain range. The values can be numbers, text or dates.

`SELECT * FROM movies WHERE name BETWEEN 'A' AND 'J';`

This statement filters the result set to only include movies with names that begin with letters 'A' up to but not including 'J'.

`SELECT * FROM movies WHERE year BETWEEN 1990 AND 2000;`

In this statement, the BETWEEN operator is being used to filter the result set to only include movies with years between 1990 up to and including 2000.

`SELECT * FROM movies WHERE year BETWEEN 1990 and 2000 and genre = 'comedy';`

***
## Queries - 8

`SELECT * FROM movies WHERE year BETWEEN 1990 and 2000 AND genre = 'comedy';`

You can combine multiple conditions in a WHERE clause to make the result set more specific and useful. One way of doing this is to use the AND operator.

year BETWEEN 1990 and 2000 is the first condition in the WHERE clause.

AND genre = 'comedy' is the second condition in the WHERE clause.

AND is an operator that combines two conditions. Both conditions must be true for the row to be included in the result set. Here, we use the AND operator to only return movies made between 1990 and 2000 that are also comedies.

`SELECT * FROM movies WHERE genre = 'comedy' OR year < 1980;`

***
## Queries - 9

`SELECT * FROM movies WHERE genre = 'comedy' OR year < 1980;`

The OR operator can also be used to combine more than one condition in a WHERE clause. The OR operator evaluates each condition separately and if any of the conditions are true then the row is added to the result set.

WHERE genre = 'comedy' is the first condition in the WHERE clause.

OR year < 1980 is the second condition in the WHERE clause.

OR is an operator that filters the result set to only include rows where either condition is true.

`SELECT * FROM movies ORDER BY imdb_rating DESC;`

***
## Queries - 10

`SELECT * FROM movies ORDER BY imdb_rating DESC;`

You can sort the results of your query using ORDER BY. Sorting the results often makes the data more useful and easier to analyze.

ORDER BY is a clause that indicates you want to sort the result set by a particular column either alphabetically or numerically.

imdb_rating is the name of the column that will be sorted.

DESC is a keyword in SQL that is used with ORDER BY to sort the results in descending order (high to low, or Z-A).

It is also possible to sort the result in ascending order. ASC is a keyword in SQL that is used with ORDER BY to sort the results in ascending order (low to high or A-Z).

`SELECT * FROM movies ORDER BY imdb_rating ASC LIMIT 3;`

***
## Queries - 11

`SELECT * FROM movies ORDER BY imdb_rating DESC LIMIT 3;`

Sometimes even filtered results can return thousands of rows in large databases. In these situations it becomes important to cap the number of rows in a result set.

LIMIT is a clause that lets you specify the maximum number of rows the result set will have. Here, we specify that the result set can not have more than three rows.

***
## Queries - 12

SELECT is the clause you use every time you want to query information from a database.

WHERE is a popular command that lets you filter the results of the query based on conditions that you specify.

LIKE and BETWEEN are special operators that can be used in a WHERE clause.

AND and OR are special operators that you can use with WHERE to filter the query on two or more conditions.

ORDER BY lets you sort the results of the query in either ascending or descending order.

LIMIT lets you specify the maximum number of rows that the query will return. This is especially important in large tables that have thousands or even millions of rows.

***
## Aggregate Functions - 1

Aggregate functions compute a single result from a set of input values. For instance, when we need the sum or average of a particular column, we can use aggregate functions to quickly compute it for us.

Take a look at the data in the fake_apps table: `SELECT * FROM fake_apps;`

Count how many apps are in the database: `SELECT COUNT(*) FROM fake_apps;`

***
## Aggregate Functions - 2

`SELECT COUNT(*) FROM fake_apps;`

The fastest way to calculate the number of rows in a table is to use the COUNT() function.

COUNT() is a function that takes the name of column as an argument and counts the number of rows where the column is not NULL. Here, we want to count every row so we pass * as an argument.

Use COUNT() to return the total number of free apps in the table: `SELECT COUNT(*) FROM fake_apps WHERE price = 0;`

Count the number of apps at each price: `SELECT price, COUNT(*) FROM fake_apps GROUP BY price;`

***
## Aggregate Functions - 3

`SELECT price, COUNT(*) FROM fake_apps GROUP BY price;`

GROUP BY is a clause in SQL that is only used with aggregate functions. It's used in collaboration with the SELECT statement to arrange identical data into groups.

Here, our aggregate function is COUNT() and we are passing price as an argument to GROUP BY. SQL will count the total number of apps for each price in the table.

It is usually helpful to SELECT the column you pass as an argument to GROUP BY. Here we select price and COUNT(*). You can see that the result set is organized into two columns making it easy to see the number of apps at each price.

Count the total number of apps at each price that have been downloaded more than 20,000 times: `SELECT price, COUNT(*) FROM fake_apps WHERE downloads > 20000 GROUP BY price;`

Get the total number of downloads for all of the apps combined: `SELECT SUM(downloads) FROM fake_apps;`

***
## Aggregate Functions - 4

`SELECT SUM(downloads) FROM fake_apps;`

SQL makes it easy to add all values in a particular column using SUM().

SUM() is a function that takes the name of a column as an argument and returns the sum of all values in that column. Here, it adds all the values in the downloads column.

Calculate the total number of downloads for each category: `SELECT category, SUM(downloads) FROM fake_apps GROUP BY category`

The number of downloads the most popular app has: `SELECT MAX(downloads) FROM fake_apps;`

***
## Aggregate Functions - 5

`Select MAX(downloads) FROM fake_apps;`

You can find the largest value in a column by using MAX().

MAX() is a function that takes the name of a column as an argument and returns the largest values in that column. Here, we pass downloads as an argument so it will return the largest value in the downloads column.

Return the names of the most downloaded apps in each category: `SELECT name, category, MAX(downloads) FROM fake_apps GROUP BY category;`

The least number of times an app has been downloaded: `SELECT MIN(downloads) FROM fake_apps;`

***
## Aggregate Functions - 6

`SELECT MIN(downloads) FROM fake_apps;`

Similar to MAX(), SQL also makes it easy to return the smallest value in a column by using the MIN() function.

MIN() is a function that takes the name of a column as an argument and returns the smallest value in that column. Here, we pass downloads as an argument so it will return the smallest value in the downloads column.

Return the names of the apps that have been downloaded in the least number of times in each category: `SELECT name, category, MIN(download) FROM fake_apps GROUP BY category;`

Calculate the average number of downloads for an app in the database: `SELECT AVG(downloads) FROM fake_apps;`

***
## Aggregate Functions - 7

`SELECT AVG(downloads) FROM fake_apps;`

This statement returns the average number of downloads for an app in our database. SQL uses the AVG() function to quickly calculate the average value of a particular column.

The AVG() function works by taking a column name as an argument and returns the average value for that column.

Calculate the average number of downloads at each price: `SELECT price, AVG(downloads) FROM fake_apps GROUP BY price;`

Make the result set more readable by rounding the average number of downloads to two decimal places for each price: `SELECT price, ROUND(AVG(downloads), 2) FROM fake_apps GROUP BY price;`

***
## Aggregate Functions - 8

'SELECT price, ROUND(AVG(downloads), 2) FROM fake_apps GROUP BY price;'

By default, SQL tries to be as precise as possible without rounding. We can make the result set easier to read using the ROUND() function.

ROUND() is a function that takes a column name and an integer as an argument. It rounds the values in the column to the number of decimal places specified by the integer. Here, we pass the column AVG(downloads) and 2 as arguments. SQL first calculates the average for each price and then rounds the result to two decimal places in the result set.

Round the average number of downloads to the nearest integer for each price: `SELECT price, ROUND(AVG(downloads)) FROM fake_apps GROUP BY price;`

***
## Aggregate Functions - 9

Aggregate functions combine multiple rows together to form a single value of more meaningful information.

COUNT takes the name of a column(s) as an argument and counts the number of rows there the value(s) is not NULL.

GROUP BY is a clause used with aggregate functions to combine data from one or more columns.

SUM() takes the column name as an argument and returns the sum of all the values in that column.

MAX() takes the column name as an argument and returns the sum of all the values in that column.

MIN() takes the column name as an argument and returns the smallest value in that column.

AVG() takes a column name as an argument and returns the average value for that column.

ROUND() take two arguments, a column name and the number of decimal places to round the values in that column.

***
## Multiple Tables - 1

Most of the time, data is distributed across multiple tables in the database. Imagine a database with two tables, artists and albums. An artist can produce many different albums, and an album is produced by an artist.

The data in these tables are related to each other. Through SQL, we can write queries that combine data from multiple tables that are related to one another.

Create a table named artists: `CREATE TABLE artists(id INTEGER PRIMARY KEY, name TEXT);`

***
## Multiple Tables - 2

`CREATE TABLE artists(id INTEGER PRIMARY KEY, name TEXT);`

Using the CREATE TABLE statement we added a PRIMARY KEY to the id column.

A primary key servers as a unique identifier for each row or record in a given table. The primary key is literally an id value for a record. We're going to use this value to connect artists to the albums they have produced.

By specifying that the id column is the PRIMARY KEY, SQL makes sure that: None of the values in this column are NULL, and each value in this column in unique.

A table cannot have more than one PRIMARY KEY column.

`SELECT * FROM artists WHERE id = 3;`

`SELECT * FROM albums WHERE artist_id = 3;`

***
## Multiple Tables - 3

```
SELECT * FROM albums WHERE artist_id = 3;
SELECT * FROM artists WHERE id = 3;
```

A foreign key is a column that contains the primary key of another table in the database. We use foreign keys and primary keys to connect rows in two different tables. One table's foreign key holds the value of another table's primary key. Unlike primary keys, foreign keys do not need to be unique and can be NULL.

Here, artist_id is a foreign key in the albums table. This is how SQL is linking data between the two tables. The relationship between the artists table and the albums table is the id value of the artists.

Writing a single query that combines data from both tables: `SELECT albums.name, albums.year, artists.name FROM albums, artists;`

***
## Multiple Tables - 4

`SELECT albums.name, albums.year, artists.name FROM albums, artists;`

One way to query multiple tables is to write a SELECT statement with multiple table names separated by a comma. This is known as a cross join. Here, albums and artists are the different tables we are querying.

When querying more than one table, column names need to be specified by table_name.column_name. Here, the result set includes the name and year columns from the albums table and the name column from the artists table.

Unfortunately the result of this cross join is not very useful. It combines every row of the artists table with every row of the albums table. It would be more useful to only combine the rows where the album was created by the artist.

`SELECT * FROM albums JOIN artists ON albums.artist_id = artist.id;`

***
## Multiple Tables - 5

`SELECT * FROM albums JOIN artists ON albums.artist_id = artist_id;`

In SQL, joins are used to combine rows from two or more tables. The most common type of join in SQL is an inner join.

An inner join will combine rows from different tables if the join condition is true.

SELECT * specifies the columns our result set will have. here, we want to include every column in both tables.

FROM albums specifies the first table we are querying.

JOIN artists ON specifies the type of join we are going to use as well asl the name of the second table. Here, we want to do an inner join and the second table we want to query is artists.

albums.artist_id = artists.id is the join condition that describes how the two tables are related to each other. Here, SQL uses the foreign key column artist_id in the albums table to match it with exactly one row in the artists table with the same value in the id column. We know it will only match one row in the artists table because id is the PRIMARY KEY of artists.

`SELECT * FROM albums LEFT JOIN artists ON albums.artist_id = artists.id;`

***
## Multiple Tables - 6

`SELECT * FROM albums LEFT JOIN artists ON albums.artist_id = artists.id;`

Outer joins also combine rows from two or more tables, but unlike inner joins, they do not require the join condition to be met. Instead, every row in the left table is returned in the result set, and if the join condition is not met, then NULL values are used to fill in the columns from the right table.

The left table is simple the first table that appears in the statement. Here, the left table is albums. Likewise, the right table is the second table that appears. Here, artists is the right table.

```
SELECT
 albums.name AS 'Album',
 albums.year,
 artists.name AS 'Artist'
FROM
 albums
JOIN artists ON
 albums.artist_id = artists.id
WHERE
 albums.year > 1980;
```

***
## Multiple Tables - 7

```
SELECT
 albums.name AS 'Album',
 albums.year,
 artists.name AS 'Artist'
FROM
 albums
JOIN artists ON
 albums.artist_id = artists.id
WHERE
 albums.year > 1980;
```

AS is a keyword in SQL that allows you to rename a column or table using an alias. The new name can be anything you want as long as you put it inside single quotes. Here we want to rename the albums.name column as 'Album', and the artists.name column as 'Artist'.

It is important to note that the columns have not been renamed in either table. The aliases only appear in the result set.

***
## Multiple Tables - 8

Primary Key is a column that serves a unique identifier for row in the table. Values in this column must be unique and cannot be NULL.

Foreign Key is a column that contains the primary key to another table in the database. It is used to identify a particular row in the referenced table.

Joins are used in SQL to combine data from multiple tables.

INNER JOIN will combine rows from different tables if the join condition is true.

LEFT OUTER JOIN will return every row in the left table, and if the join condition is not met, NULL values are used to fill in the columns from the right table.

AS is a keyword in SQL that allows you to rename a column or table in the result set using an alias.

***
## [Back to top](https://github.com/SamLegros/developmentnotes/wiki/%5BCodecademy%5D-Learn-SQL#manipulation---1)