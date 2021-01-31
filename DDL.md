Goal: Create, alter and drop a table and/or a database

Recall that Data Definition Language is a sublanguage of SQL that includes commands to define and change a data structure (tables or databases). The main commands are CREATE, ALTER and DROP.

 

Instructions
In this exercise, we will practice using DDL commands to manage data structures within our database.

 

Create a table (Students)
Follow the below steps to create a Students table. It'll need columns for the following attributes:

firstname (varchar; length 30)
lastname (varchar; length 30)
age (int)
Open your database gui of choice.
Start a new query.
Type in the following code
CREATE TABLE Students(
  firstname varchar(30),
  lastname varchar(30),
  age integer
);
Execute the query.

Verify through a GUI or a SELECT statement that your table exists.

 

Please note that once a table is created, you cannot re-create another table with the same name. To demonstrate this, try to execute the script again. You should see an error like, "ERROR:  relation "students" already exists". This means that our previous table named "students" was untouched and our query didn't do anything.

 

Altering a Table.
Now we'll demonstrate our to add a column to our existing table.

Start a new query and type the following:

alter table students add column middlename varchar(30);
Now execute the query. You should see a message that the query returned successfully.

Notice also that we didn't need to capitalize our commands. We used "alter" instead of "ALTER" for example. SQL commands are not case sensitive. Data, however, are case-sensitive.

 

DROP a table
Now we'll practice dropping a table which will remove it from our database.

 

In your Query tool, type in the following command:

drop table;
Execute the query.

You'll notice output like the following, "syntax error at or near ";" " 

This type of error indicates that we've made a mistake somewhere in our query and it was close to where we placed our semicolon character.

In case you make any errors in typing a statement or the structure of your queries, your editor will do its best to report the error and indicate where the failure occurred. In this instance, we forgot to specify the table name and thus the error is at the end of our statement.

Edit the statement to read:

drop table students;
and execute it.

You should see that our query was now successful.

Verify through the GUI or a SELECT statement that the table was removed.