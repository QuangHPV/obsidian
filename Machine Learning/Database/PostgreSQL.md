# Database credentials
Host: pg.pg4e.com
Port: 5432
User/Database:  pg4e_0b71493a31
Password: pg4e_p_acf00ab197029da
To connect to database
```
psql -h pg.pg4e.com -p 5432 -U pg4e_0b71493a31 pg4e_0b71493a31
```
# History of Relational Databases
In the 70s: use tape, a flat line of data. To go from 1 position/data to another can take minutes to hours
![[Screenshot 2024-09-27 at 21.06.31.png|400]]
- Use sequential master update techniques: read and update in batch (for example, once everyday). 
- Keep an unupdated but sorted tape, and keep track and sort the change by record. For example, if tape are sorted by client's ID, transaction (change) are also sorted by client's ID. 
- At the end of the day, run through a reader to merge the change, if no change on a record, just read and copy to new tape. If there is change, update in new tape.
Random access: with the born of HDD, disc-like structure make reading and writing much faster, as the arm can move to any place in the platter overcoming the disadvantages of a flat storage. Speed of HDD are characterised by rotational delay.
-> Come up with ways to layout data, just sorting is not enough.
Relational databases: Models data by storing rows and columns in tables
-> Powerful in retrieving data from tables, especially when query involves multiple tables and their relationship
SQL: Structured Query Language - standard came out just at the right time, when companies are using different techniques to manage databases.
-> Provides an *abstraction that's globally applied*: CRUD
CRUD
- Create/Insert data
- Read/Select data
- Update data
- Delete data
Terminology:
- Database: contains one or more tables
- Relation/table: contains tuples and attributes
- Tuple/row: a set of fields which generally represent an *"object"* (e.g. a person )
- Attribute/column/field: one or possibly many elements of data corresponding to object represented by the row
![[Screenshot 2024-09-27 at 21.26.33.png|400]]
Schema/metadata: first row used as description of each attributes
Common database system
- PostgreSQL: open source, feature rich
- Oracle: large, commercial, annoying
- MySQL: commercial open source
- Sqlserver: very nice

# SQL Architecture
Server and client![[Screenshot 2024-09-27 at 22.20.50.png]]The database is the mathematical model that is very intelligently built by genius to store data efficiently. It's where the data are actually stored and may live on a desktop or a server.
We don't have to worry about how they are built, instead we just focus on interacting and communicating with these server using clients
- pgAdmin: GUI
- psql: CLI
Super user: in postgres there is a super user which similar to Linux, can create other users and manage everything that exists on the server. Enter a superuser session using
```
psql -U postgres
```
The # denote that we're in super using session
`\l`: list all databases
`\q`: quit session
Create user and database
- Create user in superuser session (don't forget the **;**)
```
CREATE USER pg4e WITH PASSWORD `secret`;
```
- Create a database under a certain owner/user
```
CREATE DATABASE people WITH OWNER `pg4e`;
```
Then to connect to this new database we use `psql people pg4e` -> specify database and user. Then to list all existing tables/relations use `\dt`
Create table
Create a table by providing the table's name, and its schema
- Schema is a contract that you make with postgres that you want a certain attributes with some number of data of a certain types. If one violates that contract, *Postgres is going to blow up*
- Specify the schema by specifying attributes name, the type and the quantity of that attribute, surrounded by parenthesis
```
CREATE TABLE users(
	name VARCHAR(128),
	email VARCHAR(128)
);
```
Then to display the schema of a table, use `\d+ <table name>`
Use `\i file.sql` to run an SQL script

# Working with Tables and PostgreSQL
Insert (Create)
```sql
INSERT INTO users (name, email) VALUES ('Quang', 'quang012@e.ntu.edu.sg');
```
Delete
```sql
DELETE FROM users WHERE name='Quang';
```
WHERE clause and index
`WHERE` clause with exact match is very efficient in SQL because of an internal structure called the *index*. This way, one won't have to retrieve an entire table and scan it from
Non-procedural
In a non-procedural language like SQL, a loop is implied in every statement. This means SQL will loop through the entire data, optionally matching constraint get the data back. So when we want to look for or some data, we need to specify which rows it is we need with`WHERE` clause, otherwise it will just loop through the entire database.
Update
```sql
UPDATE users SET name='Charles' WHERE email='csev@umich.edu';
```
-> Update *every row* where email is csev@umich.edu so that name is set to 'Charles'
Select: Retrieve a group of records 
- Either retrieve all records or a subset of the records with a `WHERE` clause
```sql
SELECT * FROM users WHERE email='csev@umich.edu';
```
The argument between `SELECT` and `FROM` is to specify the columns (attributes) to get. `*` means to get all of the columns.
Sorting with `ORDER BY`
- Add `ORDER BY` clause to `SELECT` statement to get results sorted in ascending/descending order of some columns
```sql
SELECT * FROM users ORDER BY email;
SELECT * FROM users ORDER BY email DESC;
```
Wildcard with `LIKE` clause
- Do wildcard matching in a `WHERE` clause using the `LIKE` operator
-> Wildcard matching is similar to regular expression, searching for pattern instead of exact match
-> Does require SQL to scan through the entire table because the wildcard is likely not supported with index
```sql
SELECT * FROM users WHERE name LIKE '%e%';
```
-> Retrieve every records where the `name` consist of the character `e`
`LIMIT` and `OFFSET`
- Request first n rows with `LIMIT`
- Request first n rows after skipping some rows using `OFFSET`
- `OFFSET` starts from 0
```sql
-- First 2 email in descending order: (C -> B) -> A
SELECT * FROM users ORDER BY email DESC LIMIT 2;
-- Last 2 email in ascending order: A -> (B -> C)
SELECT * FROM users ORDER BY email OFFSET 1 LIMIT 2;
```
`COUNT` rows
- Request to count the number of matching rows instead of actually retrieving them
```sql
SELECT COUNT(*) FROM users;
SELECT COUNT(*) FROM users WHERE email='csev@umich.edu';
```
-> Return 1 number (1 row, 1 column) that is the count of matching rows

# Data Types with PostgreSQL
String fields
- `CHAR(n)` always allocates the entire space for data - used for smaller strings that always have the exact same length
- `VARCHAR(n)` allocates a variable amount of space depending on length of each entry of data, with an upper limit
- `TEXT` have a character set and with varying length (no limit) - used for paragraphs or HTML pages. Generally don't use for indexing (WHERE) or sorting (ORDER BY)
- Character sets: is not limited to only ASCII - Asian, etc. Size of a character in such character set is larger - specified in the character set. CHAR, VARCHAR and TEXT have character set.
- Binary types: while characters in character sets = 8-32 bit depending on character sets. Byte only have 1 size and does not enforce a character set -> could store anything that fits (small images). 
  `BYTEA(n)`: up to 255 bytes 
  Not indexed or stored
Integer numbers: very efficient, take little storage, easy to process because it's similar to a single CPU instructions
- `SMALLINT` (-32768, + 32768)
- `INTEGER` (2 Billion)
- `BIGINT` ($10^{18}$ ish)
Floating point numbers: can represent a wide range of values, but accuracy is limited
- `REAL` (32 bit): $10^{38}$ with 7 digits of accuracy
- `DOUBLE PRECISION` (64 bit): $10^{308}$ with 14 digits of accuracy
- Neither of these are good with money because of how precision works with them, instead NUMERIC is used
- `NUMERIC(accuracy, decimal)`: specify digits of accuracy and digits after decimal
Dates
- `TIMESTAMP` 'YYYY-MM-DD HH:MM:SS' (4713 BC, 294276 AD) (before 32 bit not enough for 2038+, now 64 bit)
- `DATE` 'YYYY-MM-DD'
- `TIME` 'HH:MM:SS'
- PostgreSQL have built in function `NOW()`
# Keys and Indexes
Auto-incrementing integer - SERIAL
- Often times, we want to insert a lot of things into our table at a time and insert them really fast, and postgres need to handle which comes first and after using an id. In Postgres we use a SERIAl type to denote an auto-increment id. Every time we insert, an id is automatically generated
```sql
CREATE TABLE users(
	id SERIAL,
	name VARCHAR(128),
	email VARCHAR(128) UNIQUE,
	PRIMARY KEY(id),
)
```
Primary keys and unique
- Additionally, as we make multiple tables and JOIN them together we need an integer primary key for each row to efficiently add a reference to a row in some other table as a foreign key. 
- The primary key create an index for the id, which is an integer index. Integer indices are really fast. 
- UNIQUE is called a logical key, and it means that we are not allowed to insert the same value twice in the column. Again this also uses indexing, where the database index into the database to check really fast if the value already exists in the database. 
- When we know something is unique and has to be UNIQUE, specifying it in a column can make accessing data really fast
Indexes
- As a table get larger, scanning all data to find a single row gets really costly
- There are techniques to shorten the scan using maintained data structures. Most common are Tree and Hashes
B-Tree
- A data structure that keeps data sorted and allow searches, sequential access, insertions, deletions in logarithmic amortized time. It's optimized for systems that read and access large blocks of data
![[Screenshot 2024-09-30 at 15.11.44.png]]
- How it works: First the data needs to be sorted, then it's broken into ranges. When we come in to access some data, the index find out which ranges we're in and jump to that correct ranges. Within that ranges it may still use index to jump to an even smaller range. After some levels, the database will decide that the range is small enough to find the rows efficiently
- Tree indexes are good for exact match lookup (WHERE), sorting, range lookup, prefix lookup (typing the first few character, possible match is around the same range)
Hashes
![[Screenshot 2024-09-30 at 15.21.23.png|400]]
- Hash indexes use a hash function, which maps large dataset to smaller dataset, called keys. Values returned are called hash values/codes/sum/etc.
- Used to accelerate table lookup or data comparison tasks such as finding items
- Hashes are good for primary key, or GUID (globally unique identifier)
-> Database will decide which indexes type to use so we don't have to
SQL
- Allow us to describe shape of data to be stored (schema and types)
- We can give hint to how we will access or use data (matching, sorting, etc.)
- Provide operations CRUD
NOT NULL: to require a field on a schema
UNIQUE: to disable duplicate on an attribute
Copy from csv to a table
```sql
\copy table_name(schema) FROM 'file.csv' WITH DELIMITER ',' CSV;
```
# Relational Database Design
Goal: avoid really bad mistakes and design clean and easily understood databases
-> Often start with a picture
![[Screenshot 2024-10-02 at 11.42.57.png|400]]
Drawing a picture of data objects for our application and then figuring out how to represent the objects and their relationship
-> Don't read data sequential (like a tape) but want to bounce around tables and rows
-> A form of compression through connection: don't put 1 piece of data in more than once
Instead put it in only once, then give it a number or a key that you can use to reference later
Looking at a table such as below, your first instinct to store that table is in some kind of csv or spreadsheet. The problem is when there are millions of entries, the csv becomes very slow. In database you can kind of refactor it so that it can still be fast
![[Screenshot 2024-10-02 at 15.15.40.png|500]]
Vertical replication: the reason that csv files is slow is because of these *vertical replication of string data*
- There are certain entries that share the same value of some attribute, and when we want to change the value of that attribute, all the other mostly likely have to change, especially if the value is referring to another object. That can get expensive.
- Eventually, what we want to do is that for those columns where there are vertical replication, make a table for representing object of that columns, create the object once in that table and give it a number. 
- Then in the original table if we want to mark something as *belong to* it we can just refer to that number. So when we want to update values of that object, we only need to update once and it'll reflect on the original table.
Misconception about interface vs database
- When we look at the table and we say we don't want vertical replication, it's not that we want the interface to change to the idea we brought up above. The interface should stay as it is because it make sense towards the user
- It's just that the same does not apply for database efficiency
Tables and relationship
- For each piece of information, we need to check if it's an object or an attribute of an object
- Once we define objects, we make separate tables for different types of objects and define relationship between objects -> data model
Building a data model: using the same example as before the columns are![[Screenshot 2024-10-02 at 15.35.30.png|600]]
- Track, Album, Artist, Genre, Rating, Len, Count
- The first object is usually the user, but in this case it's just the *track* because it's the thing that is displayed and organised around.
- Next we observe that the columns where data are numerical/categorical, it tends to be the values/attributes of the *track object* rather than an entirely different object with its own identity. These includes Len, Count, Rating
- For the other columns, we see objects. First there is Album, and we can see the relationship between Track and Album: Album has Tracks - tracks belong to album. Similarly, Album belong to artist
- The final column is Genre. Here we encounter a situation where connecting Genre to different object change the behaviour of other objects. If Tracks belong to a Genre, then Album or Artist can have different tracks with different genre. If Albums belong to a Genre, changing Genre of an Album will change the Genre of every Track on that album, and so on.
- In this case we choose Tracks to belong to Genre (Album makes more sense tbh)
# Keys 
Keys are like connections, used to connect one row to another or to find a certain row in a database using a key
Primary key: each row in a table gets its own primary key, giving us an identifier for that row. Much like when we want a string field to gets its own number, here we can separate the artist to a table and gives it a primary key.
-> The primary key are used to replicate instead of using the string
Logical key: what outside world use for lookup, meaning that it's the actual data, and not the keys or indexes that the database use to connect rows together. So the user doesn't need to know about primary key and foreign key, they only want data from the logical key
Foreign key: so we have a primary attached to a row in one table. If we want to reference that row to get the data from another table, we use a foreign key. It's generally an integer key that points to a row in another table (foreign table).

Naming conventions (common but not universally adapted)
- id field is the primary key
- Foreign key: `<name of table>_id`: this foreign key points to a row in the `<name of table>` table

Primary key rules
- Never use logical key as the primary key, since logical key are often string fields, which takes a while to change
- Relationships based on matching string fields are less efficient than integer ids.
e.g. you could put an email address everywhere (wrong, use id not email to reference)

Foreign key
![[Screenshot 2024-10-04 at 11.54.32.png|400]]
Foreign key is a column in a table that points to the primary key of another table
-> When all primary keys are integer, then all foreign keys are integers -> Very good
# Database normalization
Things to keep track of in music track database
- Which artist is the creator of each music track
- Which album does the track belong to
-> Use the keys to reconstruct the vertical replication in user interface
Database normalization (3NF - third normal form) -> complex in theory but simple in practice
- Do not replicate string data. Instead, reference/point at data
- Use *integers* for keys and references
- Add a special *key* columns to each table, which we will make references to (primary key)
We use integer columns in 1 table to reference (access, look up) rows in another table (foreign key)![[Screenshot 2024-10-04 at 12.16.54.png]]e.g. `artist_id` column is a column of integer foreign keys pointing to the primary key of a row in the artist table (referencing that row)
- The `artist_id` can be included in any table, but the key attached to a row in `artist` is always going to be the same. You will always use 2 to indicate `AC/DC` everywhere in the database
- Each of the *arrows* will become a pair of numbers of the same value, one being the primary key in the foreign table (destination), the other in the local table being the foreign key (source)
**Building the physical data model**
- We had a diagram about how we want to connect the table, but when it comes to physical table, we need some way of specifying them through keys
![[Screenshot 2024-10-04 at 13.21.07.png]]
As discussed, every track, every album, every row of a table will have a primary key, called id. 
- When we want to make a track (row in track table) belong to an album, we specify in the album_id column what that album is by using a foreign key that points to the primary key - id - of the album (row in album table).
-> There's no actual way to have an arrow from a row to another row, we need to use a column to specify the relationship.
- The title of an album or a track is a logical key, but it's a special logical key. It's *in someway* unique and we want to use it to lookup for the entire track - to get the other attribute about a track
-> The database create an index for such a special logical key
- The relationship between tracks and an album specifically, is called a many-to-one relationship, meaning many tracks can *belong to* an album
The process is pretty straightforward and mechanical: create primary key, add in any foreign key that represent relation ship between tables, add in logical key![[Screenshot 2024-10-04 at 14.46.57.png]]
There is one nuance to get through about *logical key*, is that not all columns that are not primary key or foreign key must be a logical key. The KEY is a way to tell the database to speed up the performance of a certain field so it's easier for look up or connection. Here we only see the most important field `title` or `name` being used a logical keys, because it's the main way we will perform look up - we search using titles.
# Building table and Inserting data
Using the physical model, we can now create these tables and schemas in SQL
- Remember to create the music database using the superuser, then connect to that database with the assigned owner/user
For each of the tables, we'd always have a primary key named id. In Postgres, it's very easy to achieve that using `id SERIAL`, which creates an auto-incrementing number field (everytime we add new row, its id is autoincremented from last id). And then we tell it's a primary key for the database to build an index for id
```sql
CREATE TABLE artist(
	id SERIAL,
	name VARCHAR(128) UNIQUE,
	PRIMARY KEY(id)
);
```
To create a logical key, we use the word UNIQUE. It's a constraint that tells that there can be no 2 row in the table that can have the same value of this field. This is also going to create an index on this field
- This is because the database needs a quick way to decide if a value is already there when it wants to insert a particular row
- But the thing that makes it quick to check if a value is already there also makes it easy to look up that value
```sql
CREATE TABLE album(
	id SERIAL,
	title VARCHAR(128) UNIQUE,
	artist_id INTEGER REFERENCES artist(id) ON DELETE CASCADE,
	PRIMARY KEY(id)
);
```
Here we have our first foreign key: `artist_id`. Remember that the foreign key is the start of the arrow, a column pointing, from a table, to a primary key, in another table. 
- Here we have an album that belongs to an artist, so in the album table there will be a column named artist_id (by convention) that points to the id field of the artist table
- The foreign key is an INTEGER, and the REFERENCES keyword is to say that this integer is a reference to a field in another table, particular the id - primary key - of the artist table
- We can imagine there's an artist in the artist table, and there're several album belonging to (points to) that artist. `ON DELETE CASCADE` basically say that when you delete that artist, all the rows in album pointing to that artist will also be deleted (on cascade).
The genre table is quite simple, it's pointed to by a track, so it'll just have primary key and a name logical key
```sql
CREATE TABLE genre(
	id SERIAL,
	name VARCHAR(128) UNIQUE,
	PRIMARY KEY(id)
);
```
The track table is a bit more complicated, but we can break it down as follows
```sql
CREATE TABLE track(
	id SERIAL,
	title VARCHAR(128),
	len INTEGER,
	rating INTEGER,
	count INTEGER,
	album_id INTEGER REFERENCES album(id) ON DELETE CASCADE,
	genre_id INTEGER REFERENCES genre(id) ON DELETE CASCADE,
	UNIQUE(title, album_id),
	PRIMARY KEY(id)
);
```
- First, as always we create a SERIAL id, and create a primary key for the id, which creates the index
- len, rating and count are just normal columns, not logical keys
- We have 2 foreign key, 1 pointing to the album table (that is the primary key id), 1 pointing to the genre table, both `ON DELETE CASCADE`
- Notice how the logical key is a little different. Before, we want to make the album title unique, and the artist unique. But here you can have 2 different songs in different albums by different artist, but with the same title. Example: All I Need can be 3 different track by Radiohead, My Bloody Valentine and Jay-Z
-> So instead, we can say the combination of title and album is always unique, meaning from 1 album, there can only be 1 unique track title - you can't have 2 track with the same title on the same album. 
After creating all the table with their schema and relationship, we can ask Postgres for the description of the table using 
```sql
\d track
```
- Then you would be able to see all the indexes, foreign keys and modifiers you specified
**Inserting data**
Before we can insert things like albums and tracks, we need to first insert some artists for those albums and tracks
```sql
INSERT INTO artist (name) VALUES ('Radiohead');
INSERT INTO artist (name) VALUES ('The Beatles');
```
Notice how we didn't need to specify an id for each artist, because it's a serial and is auto-incrementing. After that we would have had an id (primary key) for each of the artist
```sql
select * from artist;
 id |    name
----+-------------
  1 | Radiohead
  2 | The Beatles
(2 rows)
```
Then we can insert some albums, and an album belongs to an artist, so we need to specify an artist with a foreign key pointing to the artist's primary key. For now, we're just going to remember the artist's primary key
```sql
music=> INSERT INTO album (title, artist_id) VALUES ('Abbey Road', 2);
INSERT 0 1
music=> INSERT INTO album (title, artist_id) VALUES ('In Rainbows', 1);
INSERT 0 1
music=> SELECT * FROM album;
 id |    title    | artist_id
----+-------------+-----------
  1 | Abbey Road  |         2
  2 | In Rainbows |         1
(2 rows)
```
-> This inserted 2 albums, by the 2 difference artist we inserted earlier. We can see that rather than specifying the artist string the album belongs to, we use the indexes given to us by the database earlier. This is arguably harder to read, but makes the database much faster.
Before we get the album there's still 1 more table to populate, because a track needs a genre and we need to specify what are the available genres so that a track can reference them.
```sql
music=> INSERT INTO genre (name) VALUES ('indie');
INSERT 0 1
music=> INSERT INTO genre (name) VALUES ('pop rock');
INSERT 0 1
music=> SELECT * FROM genre;
 id |   name
----+----------
  1 | indie
  2 | pop rock
(2 rows)
```
Inserting track: this looks a lot of complicated, but when we start to deconstruct these statement, they all have the same pattern
```sql
music=> INSERT INTO track (title, len, rating, count, album_id, genre_id)
music-> VALUES ('Here Comes The Sun', 185, 5, 0, 1, 2);
INSERT 0 1
music=> INSERT INTO track (title, len, rating, count, album_id, genre_id)                           VALUES ('Jigsaw Falling Into Place', 248, 5, 0, 2, 1);
INSERT 0 1
music=> INSERT INTO track (title, len, rating, count, album_id, genre_id)                           VALUES ('Golden Slumbers', 91, 5, 0, 1, 2);
INSERT 0 1
music=> INSERT INTO track (title, len, rating, count, album_id, genre_id)                           VALUES ('Reckoner', 290, 5, 0, 2, 1);
INSERT 0 1
music=> SELECT * FROM track;
 id |           title           | len | rating | count | album_id | genre_id
----+---------------------------+-----+--------+-------+----------+----------
  1 | Here Comes The Sun        | 185 |      5 |     0 |        1 |        2
  2 | Jigsaw Falling Into Place | 248 |      5 |     0 |        2 |        1
  3 | Golden Slumbers           |  91 |      5 |     0 |        1 |        2
  4 | Reckoner                  | 290 |      5 |     0 |        2 |        1
(4 rows)
```
- We have the id and the title. The normal columns len, rating and count. 
- Then we also have the 2 foreign keys
![[Screenshot 2024-10-04 at 22.45.06.png]]
By doing this we now have relationships to avoid the vertical replications.
# JOIN
Relational power
- By removing the replicated string and replacing with a reference to (thus the name "relational") a single copy of each bit of data, we build a *web* of information that relation database can read through very quickly - even for large amount of data
- Often when you want some data it comes from a number of tables linked by these foreign keys
The JOIN operation link across several tables as part of a select operation
- We must tell JOIN how to use the keys that make the connection between tables using ON
```sql
music=> SELECT album.title, artist.name
music-> FROM album JOIN artist
music-> ON album.artist_id = artist.id;
    title    |    name
-------------+-------------
 Abbey Road  | The Beatles
 In Rainbows | Radiohead
(2 rows)
```
Here we are not selecting everything any more, we are selecting only some of the rows, the rows that we want. We are also selecting from multiple tables, and so those rows are from multiple tables. We specify which table they are from using the dot notation: `album.title`, `artist.name`
But then there's a confusion, you say, how can you take rows from different tables, with different structure and the rows are 2 separated row? That's where JOIN comes in.
- This happen in a weird fashion, so we have to think of the select statement here as a 2 dimensional operation. We have 2 tables that holds the data `album` and `artist`, and we specify the tables we're order of joining, which is basically the direction of the arrow. 
- Normally the arrow points from a foreign key of in a table to a primary key of the table. But you can specify the other direction, which would make the select statement go from the primary key pointed to and backtrack to the table with the foreign key
![[Screenshot 2024-10-04 at 23.19.49.png]]
- Then there is the `ON` clause, and this tells SQL *how* to join the tables together. Here we specify that the album and artist joined together have to has the same foreign key and primary key values respectively. This is important as we'll see
```sql
music=> SELECT album.title, album.artist_id, artist.id, artist.name              
			FROM album INNER JOIN artist ON album.artist_id = artist.id;
    title    | artist_id | id |    name
-------------+-----------+----+-------------
 Abbey Road  |         2 |  2 | The Beatles
 In Rainbows |         1 |  1 | Radiohead
(2 rows)
```
- Although we left out the keys, we can always include it back in, and what we've seen so far is called an `INNER JOIN`. When you just use the keyword `JOIN` it's defaulted to an inner join.
Different from an inner join is a cross join. In a cross join, instead of matching the foreign key and the primary key, every possible combination of rows in 2 columns is considered.
```sql
music=> SELECT track.title, track.genre_id, genre.id, genre.name
music-> FROM track CROSS JOIN genre;
           title           | genre_id | id |   name
---------------------------+----------+----+----------
 Here Comes The Sun        |        2 |  1 | indie
 Jigsaw Falling Into Place |        1 |  1 | indie
 Golden Slumbers           |        2 |  1 | indie
 Reckoner                  |        1 |  1 | indie
 Here Comes The Sun        |        2 |  2 | pop rock
 Jigsaw Falling Into Place |        1 |  2 | pop rock
 Golden Slumbers           |        2 |  2 | pop rock
 Reckoner                  |        1 |  2 | pop rock
(8 rows)
```
So instead of just seeing matching pairs of `genre_id` from track and `id` from genre, we're also seeing non-matching pairs. And since all combinations are considered, there is no `ON` clause needed, but not all of them are correct entities, which is what we hardly ever want. But this gives us a hint of how `JOIN` actually works.
- Notice the columns in the output, they are from different tables, and with names coming from different tables. So a row in `JOIN` is not really a row in one table; rather, it's a row representing a combination of 2 rows from 2 different tables. We can see them as a combination of track and genre for example. 
- Because we specified to go from track to genre, we will loop through all the tracks and join it with 1 row of genre, then it go through all the track again and join it with 1 row of genre. 
- Now the display is tailored using only some columns from a table, because we don't need all of the columns, or we want them ordered in a certain way, but still it's just 2 rows, 1 from track, 1 from genre. And then comes the `ON` clause to further tell this join statement that I want to follow the reference rule I specified earlier, I want it to be a foreign key from a track pointing to the same primary key in genre. And that's sort of filtered out from the cross join like a `WHERE` clause, the combinations that really matches
It can gets complex, you can join more than 2 tables, a from 1 table track for example, you can specify that I want the artist's name to be joined here, and referencing (which means matching) its primary key. I also want the album's title and the genre's name to be joined, and the corresponding foreign key and primary key has to match.
```sql
music=> SELECT track.title, artist.name, album.title, genre.name
music-> FROM track
music-> JOIN genre ON track.genre_id = genre.id
music-> JOIN album ON track.album_id = album.id
music-> JOIN artist ON album.artist_id = artist.id;
           title           |    name     |    title    |   name
---------------------------+-------------+-------------+----------
 Here Comes The Sun        | The Beatles | Abbey Road  | pop rock
 Jigsaw Falling Into Place | Radiohead   | In Rainbows | indie
 Golden Slumbers           | The Beatles | Abbey Road  | pop rock
 Reckoner                  | Radiohead   | In Rainbows | indie
(4 rows)
```
So this becomes of sort of 4 dimensional combination, but what's interesting here is that the joined rows doesn't have to be directly connected to the track. The `artist` can be joined on matching of the album's artist_id with the artist's id, and the album is joined on matching the album's id with the track's album_id.
Eventually we reconstructed the vertical replication we wanted for the user interface.
**ON DELETE CASCADE**
One other thing to take note of is that, because we specified the foreign keys to have the `ON DELETE CASCADE` constraints, whenever we delete a row from a table with a primary key, every foreign key with the `ON DELETE CASCADE` constraint will be delete in cascade.
```sql
DELETE FROM genre WHERE name = 'indie';
```
Now if we SELECT from the tracks, those with the genre_id pointing to the id of indie will also disappear
```sql
music=> SELECT * FROM track;
 id |       title        | len | rating | count | album_id | genre_id
----+--------------------+-----+--------+-------+----------+----------
  1 | Here Comes The Sun | 185 |      5 |     0 |        1 |        2
  3 | Golden Slumbers    |  91 |      5 |     0 |        1 |        2
(2 rows)
```
There are also other `ON DELETE`choices, 
- Default/`RESTRICT`: don't allow changes that break the constraint. So if we have some album pointing to an artist, deleting that artist while there're still foreign key pointing to it is not allowed.
- `CASCADE`: Adjust row by removing or updating to main consistency (clean table)
- `SET NULL`: Set foreign key columns in child row to null after deleting what that foreign key was supposed to point to -> Mustn't specify that foreign key as `NOT NULL`
# Many-to-many relationships
One-to-many. Why doesn't it work?
![[Screenshot 2024-10-05 at 01.27.14.png]]
A one-to-many relationship basically means multiple rows of this table can reference to 1 row of this table. Like we think that several tracks belongs to 1 album. But that doesn't quite work, right? Because a track can belong to an original album, and it can also belong to a compilation album (think Stevie Wonder's Definitive Compilation).
And it turns out that this applies for other relationship as well (except for genre). For example, an album might belong to several artists (think The Velvet Underground & Nico).
![[Screenshot 2024-10-05 at 01.34.18.png]]
A one-to-many relationship is implemented using a foreign key from 1 table pointing to a primary key in another table. So a track might have a `genre_id` pointing to the `id` of a genre, and you have a single genre row being pointed to by several tracks
What we could do in this situation is to, for example, have a list of "genre" that a track can belong to - a list of foreign keys. However, you don't really know how much genre a certain track belong to when declaring the schema, nor do you know the maximum number of genre a certain track can belong to (what if a new genre is created?)
-> Simply not going to work, if it did, might waste a lot of space if a track don't belong to a lot of genre.
Many-to-many. What is it?
![[Screenshot 2024-10-05 at 01.37.42.png|500]]
All those relationship that one-to-many wasn't sufficient to describe can be described by a many-to-many relationship. Not only several tracks can belong to 1 album, but also 1 track can belong to several albums, so 
Junction/connection table. No id. Role?
When we talk about 1 atomic row, not consisting of anything, it would be a specific instance of a track in a specific album. Then a certain book can be pointed to by a number of those rows, and a certain author can also be pointed to by a number of those rows. In a logical diagram, this is understood implicitly, but in a physical diagram we need to have a separate table for that kind of rows called a junction/connection table. 
- In this table the books and author are pointed to using 2 foreign keys
- There is usually no separate primary key (why?)
-> Basically it breaks the many-to-many into a series of one-to-many (a series of foreign keys in a junction table)![[Screenshot 2024-10-08 at 23.23.23.png]]As we can see, there is a membership table in the middle with 2 foreign keys pointing to 2 tables. Sometimes you may create a separate a primary key (sometimes only).
We can also model values at the connection point - a role for example. This connection point is a distinct student - course combination. So if the student was a user instead, we can make the role either a student or a teacher. That way because both course - student and course - teacher has a "many-to-many" relationship, it could still be represented by a single junction table.
As always, in SQL, we have to create the primary key before the foreign key, so the pointed-to, before the pointer.
```sql
CREATE TABLE student (
	id SERIAL,
	name VARCHAR(128),
	email VARCHAR(128) UNIQUE,
	PRIMARY KEY(id)
);

CREATE TABLE course (
	id SERIAL,
	title VARCHAR(128) UNIQUE,
	PRIMARY KEY(id)
);
```
Then the connection table
```sql
CREATE TABLE member (
	student_id INTEGER REFERENCES student(id) ON DELETE CASCADE,
	course_id INTEGER REFERENCES course(id) ON DELETE CASCADE,
	role INTEGER,
	PRIMARY KEY(student_id, course_id)
);
```
Another point to note is that here we still have a primary key, but it's not just associated with 1 but 2 columns. That basically says that you can't have the same combination of id (which might make things pretty fast knowing that)
```sql
music=> INSERT INTO student (name, email) VALUES ('Janes', 'jane@tsugi.org');
music=> INSERT INTO student (name, email) VALUES ('Ed', 'ed@tsugi.org');
music=> INSERT INTO student (name, email) VALUES ('Sue', 'sue@tsugi.org');
music=> INSERT INTO course (title) VALUES ('Python');
music=> INSERT INTO course (title) VALUES ('SQL');
music=> INSERT INTO course (title) VALUES ('PHP');
music=> SELECT * FROM student;
 id | name  |     email
----+-------+----------------
  1 | Janes | jane@tsugi.org
  2 | Ed    | ed@tsugi.org
  3 | Sue   | sue@tsugi.org

music=> SELECT * FROM course;
 id | title
----+--------
  1 | Python
  2 | SQL
  3 | PHP
```
Then when we start inserting connections
```sql
music=> INSERT INTO member (student_id, course_id, role) VALUES (1, 1, 1);
music=> INSERT INTO member (student_id, course_id, role) VALUES (2, 1, 1);
music=> INSERT INTO member (student_id, course_id, role) VALUES (3, 1, 0);
music=> INSERT INTO member (student_id, course_id, role) VALUES (1, 2, 0);
music=> INSERT INTO member (student_id, course_id, role) VALUES (2, 2, 0);
music=> INSERT INTO member (student_id, course_id, role) VALUES (2, 3, 1);
music=> INSERT INTO member (student_id, course_id, role) VALUES (3, 3, 0);
music=> SELECT * FROM member;
 student_id | course_id | role
------------+-----------+------
          1 |         1 |    1
          2 |         1 |    1
          3 |         1 |    0
          1 |         2 |    0
          2 |         2 |    0
          2 |         3 |    1
          3 |         3 |    0
```
We're still inserting using directly the primary key, and additionally the role as a binary value (1 for teacher, 0 for student). Then we use JOIN to reconstruct the table 
```sql
music=> SELECT student.name, member.role, course.title
music-> FROM member
music-> JOIN student ON student.id = member.student_id
music-> JOIN course ON course.id = member.course_id
music-> ORDER BY course.title, member.role DESC, student.name;
 name  | role | title
-------+------+--------
 Ed    |    1 | PHP
 Sue   |    0 | PHP
 Ed    |    1 | Python
 Janes |    1 | Python
 Sue   |    0 | Python
 Ed    |    0 | SQL
 Janes |    0 | SQL
(7 rows)
```
Complexity enables speed and allow very fast results as data size grows
- By normalizing data and linking with integer keys, the overall amount of data that a database must scan is much lower than if it were flattened out
- Might seem like a tradeoff - but is actually a must
# Altering Table Schema
**After** creating table and the application have already started running, you can still change the table schema, for example when:
- You want to change the type of a column (e.g. from VARCHAR(128) to TEXT)
- You accidentally leave a column in and wants to delete it
- You accidentally miss a column and wants to add it in
- etc.
```sql
CREATE TABLE fav(
	id SERIAL,
	oops TEXT,
	post_id INTEGER REFERENCES post(id) ON DELETE CASCADE,
	account_id INTEGER REFERENCES account(id) ON DELETE CASCADE,
	UNIQUE(post_id, account_id),
	PRIMARY KEY(id)
);
```
Remove the oops column from the table using ALTER
```sql
ALTER TABLE fav DROP COLUMN oops;
```
You can also add in new columns
```sql
ALTER TABLE fav ADD COLUMN howmuch INTEGER;
ALTER TABLE post ALTER COLUMN content TYPE TEXT;
```
Can also alter indexes, uniqueness constraints and foreign keys
→ Alter command can run on live production databases with populated data
The standard names for indexes in PostgreSQL are:
`{tablename}_{columnname(s)}_{suffix}`
where the suffix is one of the following:
- `pkey` for a Primary Key constraint
- `key` for a Unique constraint
- `excl` for an Exclusion constraint
- `idx` for any other kind of index
- `fkey` for a Foreign key
- `check` for a Check constraint
Standard suffix for sequences is
- `seq` for all sequences
Proof of your UNIQUE-constraint:
> NOTICE: CREATE TABLE / UNIQUE will create implicit index "example_a_b_key" for table "example"
# Reading SQL from a file
```sql
-- file.sql
DELETE FROM account;
ALTER SEQUENCE account_id_seq RESTART WITH -1;
```
In psql
```sql
\i file.sql
```
# Dates
Dates can be local (no notion of timezone) or global (timezone matters)
Dates can also have only date or only time
→ Mostly use timestamp, which have 2 kinds
- TIMESTAMP: contains date and time
- TIMESTAMPZ: TIMESTAMP with timezone
Date types
- DATE: `YYYY-MM-DD`
- TIME: `HH:MM:SS`
- TIMESTAMP: `YYYY-MM-DD HH:MM:SS`
- TIMESTAMPZ: TIMESTAMP with time zone
- Built-in PostgreSQL function `NOW()`
TIMESTAMPZ can have default values
```sql
CREATE TABLE fav(
	created_at TIMESTAMPZ NOT NULL DEFAULT NOW();
)
```
- Store time stamps with time zone
- Prefer UTC
- Convert to local time zone **when retrieving**
Casting
- Convert from timestamp to date or time
```sql
SELECT NOW()::DATE, CAST(NOW() AS DATE), CAST(NOW() AS TIME);
```
Date arithmetic
```sql
SELECT NOW(), NOW() - INTERVAL '2 days', (NOW() - INTERVAL '2 days')::DATE;
```
- INTERVAL ‘2 days’ uses an interval languages to specific date intervals (why not use constant/function????)
Date truncation
- Used to discard some accuracy (ignore) that is in a TIMESTAMP
- Is different from casting (in performance)
```sql
SELECT * FROM comment
	WHERE created_at >= DATE_TRUNC('day', NOW())
	AND created_at < DATE_TRUNC('day', NOW() + INTERVAL '1 day');
```
Table scan
- Sometimes the structure of the query causes SQL to perform a (full) table scan, which loops through every rows and checks a condition to include that row
- Whereas other times a table scan is not needed (like if index is set up)
- This affect performance largely because 1 table is likely to have millions of rows
```sql
SELECT * FROM comment
	WHERE created_at::DATE = NOW()::DATE;
```
→ Is slower than using DATE_TRUNC because here a full table scan is performed
# DISTINCT/GROUP BY
DISTINCT
- Only returns **unique rows** in a result set - (duplicated) row will only appear once
SELECT specific columns, DISTINCT by columns
- SELECT can narrow down the set of columns to select from, and DISTINCT will only search those columns’ combination for distinct elements
```sql
SELECT DISTINCT model FROM racing;
```
DISTINCT ON a specific columns
- Limits duplicate removal to a set of columns
- Difference from SELECT specific columns: SELECT implicitly narrow down the range of columns, but if we want to see those specific columns but still want some to duplicate, use DISTINCT ON
![[Screenshot 2024-12-10 at 10.46.40.png]]
Note
- DISTINCT select the first occurrence of a unique rows and ignore rows the same as that row after it
- DISTINCT works on the resulting table formed by whatever filtering or sorting is done (e.g. ORDER BY, WHERE). Consequently, it will select the first occurrence determined by the the sorted and filtered table and ignore the rest of the same rows (same meaning either same accross all columns selected or same ON specific columns)
Aggregate / GROUP BY
- Kind of like DISTINCT, but have the effect of grouping all similar columns together, often combined with aggregate functions like COUNT(), MAX(), SUM(), AVE()
```sql
SELECT COUNT(abbrev), abbrev FROM pg_timezone_names GROUP BY abbrev;
```
→ Group rows with same abbrev together, combined with aggregate function COUNT() to count the number of rows in each group

WHERE and HAVING
- Using GROUP BY, the WHERE clause has to be applied before GROUP BY, the GROUP BY takes affect on the result of the WHERE clause, which has already filtered out some rows
- If we still want to filter out some rows after GROUP BY takes effect, use HAVING clause 
```sql
SELECT COUNT(abbrev) AS ct, abbrev FROM pg_timezone_names
WHERE is_dst = 't' GROUP BY abbrev HAVING COUNT(abbrev) > 10;
```
# Subqueries
Subquery: a query within a query
→ Can use a value/set of values that are computed in a query (the subquery) in another query
```sql
SELECT * FROM account
WHERE email='ed@umich.edu';
-- output 7
SEELCT content FROM comment
WHERE account_id = 7;
```
Instead of having to manually pass output from a query to perform another query, we can use subqueries to chain together multiple queries
```sql
SELECT content FROM comment
WHERE account_id = (SELECT * FROM account WHERE email='ed@umich.edu));
```
**Why database administrators don’t like subqueries**
Recall from earlier we have this query using HAVING
```sql
SELECT COUNT(abbrev) AS ct, abbrev FROM pg_timezone_names
WHERE is_dst = 't' GROUP BY abbrev HAVING COUNT(abbrev) > 10;
```
If we couldn’t use HAVING, we could still form this post-groupby filter using a subquery passing the result of GROUP BY as a subquery to an outer query with a WHERE conditions
```sql
SELECT ct, abbrev FROM 
(
	SELECT COUNT(abbrev) AS ct, abbrev
	FROM pg_timezone_names
	WHERE is_dst = 't' GROUP BY abbrev
) AS zap
WHERE ct > 10;
```
- Notice the `AS` ct is essential here because we’re essentially filtering from a temporary result table, which needs to have identifiable column names
→ The reason the former is preferred is because in the former, we’re expressing what we want from the query more concisely without having to tell the database how to retrieve the database. This gives room for optimization under the hood. 
- Meanwhile, the latter is we spelling it out the order to do the queries which makes optimization harder
# Concurrency and Transactions
Concurrency: multiple read/write operations/query from different independent source
What could happen: race condition
- E.g. One query read database before another query finishes updating which can result in conflicting behaviour if that query decided to use the old values to perform updates
→ To prevent race condition: Implement atomicity where only one query can operate on a data at the same time, others have to wait until it finishes its operation (read/write) before accesing that data
Transaction and atomicity
- To implement atomicity, PostgreSQL **“locks”** areas before it starts a SQL command that might change an area of the database
- All other access to that area must wait until that area is unlocked
Single SQL statements are atomic (statement end with a `;`)
```sql
INSERT INTO account(email)
VALUES ('ed@umich.edu');

INSERT INTO account(email)
VALUES ('sue@umich.edu');

INSERT INTO account(email)
VALUES ('sally@umich.edu');
```
- All inserts will work and get a unique primary key
- Which accounts gets which key is not predictable - order is not predictable
Compound statements
- Statements which do more than one things in 1 single statement for efficiency and concurrency → Still atomic
```sql
INSERT INTO fav (post_id, accound_id, howmuch)
VALUES (1, 1, 1)
RETURNING *;

UPDATE fav SET howmuch = howmuch + 1
WHERE post_id = 1 AND account_id = 1
RETURNING *;
```
- `RETURNING` returns (some or all fields of) the accessed row after the query (inserted/updated/etc. row)
- These two statement are compound, but are still atomic
ON CONFLICT
- Sometimes you bump into a constraint on purpose 
e.g inserting a row with unique constaint already inserted in another concurrent statement  
```sql
INSERT INTO fav (post_id, accound_id, howmuch)
VALUES (1, 1, 1)
RETURNING *;

INSERT INTO fav (post_id, accound_id, howmuch)
VALUES (1, 1, 1)
ON CONFLICT (post_id, account_id)
DO UPDATE SET howmuch = fav.howmuch + 1
RETURNING *;
```
→ If constraint is violated → conflict → combinations already exist → update instead of insert
- ON CONFLICT is like an error handling mechanism that let you do something in case something bad happen
**Multiple statement transactions**
When there are multiple separated statements that needs to be run continuously → transactions
```sql
BEGIN;
SELECT howmuch FROM fav WHERE account_id=1 AND post_id=2 FOR UPDATE OF fav;
-- Multiple statements later
UPDATE fav SET howmuch=999 WHERE account_id=1 AND post_id=2;
ROLLBACK;
SELECT howmuch FROM fav WHERE account_id=1 AND post_id=1;

BEGIN;
SELECT howmuch FROM fav WHERE account_id=1 AND post_id=2 FOR UPDATE OF fav;
-- Multiple statements later
UPDATE fav SET howmuch=999 WHERE account_id=1 AND post_id=2;
COMMIT;
SELECT howmuch FROM fav WHERE account_id=1 AND post_id=1;
```
- The `FOR UPDATE OF fav` is essentially locking the `fav` table, which prevents others from querying/updating this table
- There’re 2 ways of releasing/unlocking: ROLLBACK is undoing every updates of changes made, so in a way it’s sort of like operating on a copy of the table. COMMIT is commiting the changes made, so the copy gets copied back to the table. Once unlocked, others can try to acquire the lock (which manages to does that first is not predictable)
Performance
- Implementation of locking makes a big difference in performance
- e.g. Lock granularity and lock implementation
Transaction topics (to be continued)
- Lock strength UPDATE, NO KEY UPDATE
- What to do when encountering a lock (WAIT), NO WAIT, SKIP LOCKED


# Stored Procedures
Def: A bit of reusable code that runs inside of the database server
- Technically there are multiple language choice but use: “plpgsql”
- Generally quite non portable
- Usually the goal is to have fewer SQL statements
You should have a strong reason to use a stored procedure
- Major performance problem
- Harder to test/modify
- No database portability
- Some rules that must be enforced
```sql
CREATE OR REPLACE FUNCTION trigger_set_timestamp()
RETURNS TRIGGER AS $$
BEGIN
	NEW.updated_at = NOW();
	RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```
→ Create the function to be triggered when there an update to a row
```sql
CREATE TRIGGER set_timestamp
BEFORE UPDATE ON fav
FOR EACH ROW
EXECUTE PROCEDURE trigger_set_timestamp();
```
→ Create the trigger that listen for update in each row to execute the stored procedure `trigger_set_timestamp()`
→ When an update is done on a row, the stored procedure will execute and update the updated_at field of that row
# New database: Course 2
```zsh
pg4e_p_57bdfb32eebd06b
psql -h pg.pg4e.com -p 5432 -U pg4e_139ad4e857 pg4e_139ad4e857
```
INSERT INTO iso (name)
SELECT DISTINCT unesco_raw.iso FROM unesco_raw ORDER BY iso;
# Text
**Generate data**
```sql
SELECT RANDOM(), RANDOM(), TRUNC(RANDOM()*100);
       random       |       random       | trunc
--------------------+--------------------+-------
 0.5148917274758849 | 0.6244448206077073 |    61
(1 row)

SELECT REPEAT('Neon ', 5);
          repeat
---------------------------
 Neon Neon Neon Neon Neon
(1 row)

sandbox=# SELECT GENERATE_SERIES(1, 5);
 generate_series
-----------------
               1
               2
               3
               4
               5
(5 rows)
```
- RANDOM(): generate a random number between 0 and 1. Can multiply and TRUNC() it to generate a random integer
- REPEAT(): repeat a string some number of times
- GENERATE_SERIES(): like a range in python
String concatenation done using `||`
```sql
SELECT 'https://sql4e.com/neon/' || 
	TRUNC(RANDOM() * 1000000) || REPEAT('Lemon', 5) ||
	GENERATE_SERIES(1, 5);
                        ?column?
---------------------------------------------------------
 https://sql4e.com/neon/695576LemonLemonLemonLemonLemon1
 https://sql4e.com/neon/640754LemonLemonLemonLemonLemon2
 https://sql4e.com/neon/311883LemonLemonLemonLemonLemon3
 https://sql4e.com/neon/174773LemonLemonLemonLemonLemon4
 https://sql4e.com/neon/639514LemonLemonLemonLemonLemon5
(5 rows)
```
# Text function
Where clause operators
- `LIKE/ILIKE/NOT LIKE/NOT ILIKE`
- `SIMILAR TO/NOT SIMILAR TO` (regex)
- `= < > >= <= BETWEEN IN`
Manipulate SELECT Results/`WHERE` clause
- `lower()`, `upper()`
More: https://www.postgresql.org/docs/current/functions-string.html
- `%pattern%`
- `right`, `left`
- `strpos`, `substr`, `split_part`, `translate`
Stop taking note, only topics
- `create index on` → B-trees
- `pg_relation_size`: speed over space
- `WHEN` - `THEN` - `ELSE`, `CASE` - `END`
`explain analyze`: See how queries are done and how much time to run
- B-trees
- Index scan vs Sequential 
- `'%pattern%'` vs `'pattern%` vs `ILIKE` 
- `LIMIT` improve performance
- `IN`
- Subqueries performance
# Character sets
ASCII
- Order
- More characters
- `ascii()` and `chr()`
Unicode
- Beyod 127 it’s not standardized (not effective standard)
- All characters in one set - Unicode big set, with 150 character sets in it
- But can’t afford 32 bit character → UTF-8 is compression scheme
- Basically: If need 1 byte prefix with signal that that 1 byte is needed and fill data in the rest, if need 2 byte prefix with signal that 2 byte is needed and fill in the rest
- In PostgreSQL: character - octet - bit - ascii
In Python
- Python 3 use Unicode
- Strings in memory are Unicode
- Type bytes is for 8-bit character
- String “at rest” (files, network, database) are stored UTF-8
![[Screenshot 2024-12-15 at 20.54.12.png]]

Opening a file
```python
open(..., encoding=?,...) # open file with encoding ?, essentially decoding it to Unicode
```
Reading network data
```python
while True:
	# read data from socket
	data = mysock.recv(512)
	if len(data) < 1:
		break
	# decode into Unicode
	mystring = data.decode()
	print(mystring)
```
Database
- Conversion is done implicitly
- Database connector knows the internal storage format of database and automatically handles conversion
# Hashes
Uses
- Checksum
- Cryptography/Signature
- Fast lookup
Good hash
- Deterministic
- Uniform distribution
- Sensitive
- One-way
Example
```python
while True:
	txt = input("Enter a string: ")
	if len(txt) < 1:
		break
	hv = 0
	for let in txt:
		# left shift hash - XOR with current char
		hv = ((hv << 1) ^ ord(let)) & 0xffffff
		if hv < 2000:
			print(let, # character
				format(ord(let), '08b'), # ASCII code (binary)
				format(hv, '16b'), # current hash (binary)
				format(ord(let), '03d'), hv) # ASCII code (decimal)
	print(format(hv, '08x'), hv) # hash value (hex)
```
MD5
SHA-256
# Index choices/techniques
Web crawler
```sql
sandbox=# EXPLAIN SELECT * FROM cr2 WHERE url = 'lemons';
                      QUERY PLAN
------------------------------------------------------
 Seq Scan on cr2  (cost=0.00..124.50 rows=1 width=99)
   Filter: (url = 'lemons'::text)
(2 rows)

sandbox=# EXPLAIN SELECT * FROM cr2 WHERE md5(url) = md5('lemons');
                             QUERY PLAN
---------------------------------------------------------------------
 Index Scan using cr2_md5 on cr2  (cost=0.28..8.30 rows=1 width=99)
   Index Cond: (md5(url) = '238ad51a7f1d25d991e6b51879d6b66d'::text)
(2 rows)
```

No indexes
```sql
CREATE TABLE cr2 (
    id SERIAL,
    url TEXT,
    content TEXT
)
```
Add unique index: B-Tree
```sql
CREATE UNIQUE INDEX cr2_unique ON cr2 (url);
```
B-Tree with hashing
```sql
CREATE TABLE cr3 (
    id SERIAL,
    url TEXT,
    url_md5 UUID UNIQUE,
    content TEXT
);
```

Choice of index
- B-Tree: Maintains order, usually preferred
	- Helps on exact lookup, prefix lookup, <, >, range, sort
- Hash
	- Smaller (save some space): only on exact lookup
# Regex
Text-based programming language → matching and parsing
![[Screenshot 2024-12-18 at 13.58.02.png]]
→ PostgreSQL doc
![[Screenshot 2024-12-18 at 13.59.11.png]]
# Parsing using regex
Capture using ()
Modifer +, *
Domain parsing
Distinct and aggregate
Multiple matches with regexp_matches()
