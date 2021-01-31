Instructions
Background
Recall that CRUD stands for Create-Read-Update-Delete and is a commonly used acronym for referring to the main Data Manipulation Language commands (SELECT, INSERT, UPDATE, AND DELETE).

 

Instructions
In this exercise, we will practice using DDL and DML statements against a database.

 

Create a new Table
Follow the below steps to create a students table. It'll need a primary key (StudentID), and columns for the following attributes:

firstname (varchar; length 30)
lastname (varchar; length 30)
age (int)
Open your database GUI of choice.
Start a new query.
Type in the following code
CREATE TABLE Students(
  firstname varchar(30),
  lastname varchar(30),
  age integer
);
Execute the query.

 

Now that we have a table created, we can execute some CRUD commands against it.

INSERT Data
To add (create) records to a table, we need to use the INSERT command. You can either insert values for specific columns into a record or add data for all columns at once

Type in the following command into the Query Tool.

INSERT INTO students VALUES ('Cindy', 'Davidson', 41);
The above statement will insert values into all columns of the Students table in the specified order (firstname is the first value, lastname is the second value, and so on..). In order for this to work, the data must be in the same order as the database columns, and there must be the same number of data values as there are columns.

If you will not meet these requirements, you should specify the columns you are inserting to, and their order in the data. Columns not listed will be given NULL values:

INSERT INTO students (lastname, firstname) VALUES ('Davidson', 'Cindy');
Notice that varchar values are enclosed with single quotes (').

Execute the query.

 

Viewing Data
Now we need to issue a SELECT statement in order to view our current data.

Let's go ahead and view all columns. Type in the following command in the editor:

SELECT * FROM students;
Execute the statement

You should see the data you just inserted

If we wanted to view specific columns we would replace the asterisk with the names of the columns separated by commas.

Type in the following statement, and execute it:

SELECT lastname, age FROM students;
Notice that only the specified two columns are returned now.

 

UPDATE
We'll use the UPDATE command in order to edit any existing data in a table.

The UPDATE command has the following structure:

UPDATE tablename SET column_name = value;
Type in the following command into the Query Tool

UPDATE students SET age = 30;
and execute it.

The Messages panel should display and indicate the UPDATE statement and number of records affected by the statement.

Let's view our tables records again.

Verify your update worked by writing a SELECT statement and executing it.

Note that without the usage of a WHERE clause (which is used to filter records affected by a command), our UPDATE statement would change all records.

To demonstrate this, let's add a few more columns using the other form of INSERT (the one in which we indicate specific columns)

Type in the following statements:

insert into students (firstname, age) values ('Mandy', 32);
insert into students (firstname, age) values ('Dandy', 22);
insert into students (firstname, age) values ('Sandy', 24);
and execute each of them.

Now re-execute your UPDATE statement.

Now if you rerun your SELECT * FROM Students statement, you'll see our table now has the following data of 4 records:



 

COMMENT
A comment is a line that is NOT processed when a script executes. It is used to leave notes within your code for yourself and other developers.

To create a comment, you'll start a line with two dashes (hyphens):

-- a comment
The above syntax will only comment a single line, to comment multiple lines you'll start a comment with /* and then end it with a */ somewhere.

 

DELETE
To delete data from a table, you would use a DELETE command. It has the following format:

DELETE FROM table_name;
Type in the following statement in the Query Tool editor:

DELETE FROM students;
and execute it.

Write a SELECT * FROM students; statement and execute it. You'll notice that no data is current present in our table (even though the structure itself remains)

NOTE: DELETE is similar to UPDATE in that you'll need to use a WHERE clause to indicate specific records to perform the action on.