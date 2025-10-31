Relational database: a collection of related (two-dimensional) tables. Each of the tables have a fixed number of named columns (attributes or properties) and any number of rows of data (records).
# Lesson 1: SELECT queries
To retrieve data from a table, we need to write `SELECT` statements, which are often referred to as *queries*. A query is a statement that declare what kind of data we're looking for, where to find it in the database, and optionally, how to transform it before it's returned

Recall that a table in SQL represents an entity or class with various properties, and each row is just an instance of that entity. This means the columns are the common properties shared by all rows of data.

The most basic query to perform is to select one or multiple columns of data in the table, with all the rows (or instance).
```SQL
SELECT column1, column2
FROM mytable;
```
To query for all columns, we use the asterisk `*`
```SQL
SELECT *
FROM mytable;
```
# Lesson 2: Queries with constraint
To select columns only are not enough, because a table can have thousands of rows. So a column query would give thousands of entries, which would be difficult to read through.
For that we can filter out certain results from being returned by specifying conditions using the `WHERE` clause in the query. The clause will be applied to each row of data to determine if it should be included or not
```SQL
SELECT column1, column2,...
FROM mytable
WHERE condition1
	AND/OR condition2
	AND/OR condition3;
```

Complex clauses can be formed by joining multiple condition using `AND` and `OR` logical keyword. 
Useful operator for numerical data:

| <div style="width:220px">Operators</div> | <div style="width:420px">Conditions</div>         |
| ---------------------------------------- | ------------------------------------------------- |
| =,!=,<,<=,>,>=                           | Comparison operators                              |
| BETWEEN ... AND ...                      | Number within range of two values (inclusive)     |
| NOT BETWEEN ... AND ...                  | Number not within range of two values (inclusive) |
| IN (...)                                 | Number exist in a list                            |
| NOT IN(...)                              | Number does not exist in a list                   |
# Lesson 3: Queries with constraint (2)
When writing `WHERE` clause with columns containing text data, SQL provides a number of string operators to test for condition like case insensitive string comparison or wildcard pattern matching
Common text-specific operators:

| <div style="width:120px">Operator</div> | <div style="width:520px">Condition</div>                                                                    |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| =                                       | Case sensitive exact string comparison                                                                      |
| !=, <, >                                | Case sensitive exact string inequality comparison                                                           |
| LIKE                                    | Case insensitive exact string comparison                                                                    |
| NOT LIKE                                | Case insensitive exact string inequality comparison                                                         |
| %                                       | Used anywhere in a string to match a sequence of zero or more characters (only works with LIKE or NOT LIKE) |
| _                                       | Used anywhere in a string to match any single character (only works with LIKE or NOT LIKE)                  |
| IN(...)                                 | String exist in a list                                                                                      |
| NOT IN(...)                             | String does not exist in a list                                                                             |
# JOIN
# Wild Cards
# Aggregation
# TOLEARN
Windows functions
Data modelling
ETL
