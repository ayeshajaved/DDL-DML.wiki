Welcome to the DDL-DML wiki!
MySQL/Language/Definitions: what are DDL & DML:
DDL
•	DDL (Data Definition Language) refers to the CREATE, ALTER and DROP statements
•	DDL allows to add / modify / delete the logical structures which contain the data or which allow users to access / mantain the data (databases, tables, keys, views...).
•	 DDL is about "metadata".
DML
•	DML (Data Manipulation Language) refers to the INSERT, UPDATE and DELETE statements.
•	DML allows to add / modify / delete data itself.

What are the difference between DDL & DML:



Data Definition Language (DDL) statements are used to define the database structure or schema. Some examples:
o	CREATE - to create objects in the database
o	ALTER - alters the structure of the database
o	DROP - delete objects from the database
o	TRUNCATE - remove all records from a table, including all spaces allocated for the records are removed
o	COMMENT - add comments to the data dictionary
o	RENAME - rename an object
DML

Data Manipulation Language (DML) statements are used for managing data within schema objects. Some examples:
o	SELECT - retrieve data from the a database
o	INSERT - insert data into a table
o	UPDATE - updates existing data within a table
o	DELETE - deletes all records from a table, the space for the records remain
o	MERGE - UPSERT operation (insert or update)
o	CALL - call a PL/SQL or Java subprogram
o	EXPLAIN PLAN - explain access path to data
o	LOCK TABLE - control concurrency

