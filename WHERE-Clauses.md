Instructions
Background
A WHERE clause is used to limit or filter the records affected by a command. It is typically followed by a comparison statement that determines the conditions that need to be met in order for a record to be considered for the SQL command.

A WHERE is always used in conjunction with another command.

 

Comparison Operators
Most comparisons are snippets that include an operator and a value. Most operators are special symbols that indicate the type of comparison to perform. The following are the available operators that you can use and their definition.

> Greater Than
The > symbol is used to perform a greater than comparison.

Ex: WHERE age > 30.

 

>= Greater Than or Equal To
The >= symbol is used to perform a greater than or equal to comparison.

Ex: WHERE age >= 30

 

< Less Than
The < symbol is used to perform a less than comparison.

Ex: WHERE age < 30

 

<= Less Than or Equal To
The <= symbol is used to perform a less than or equal to comparison.

Ex: WHERE age <= 30.

 

 = Equal To
The = symbol is used to perform an equality comparison.

Ex: WHERE age = 30.

 

!= Not equal (also <>)
the != (<>)symbol is used to perform an anti-equality comparison.

Ex: WHERE age != 30.

Ex: WHERE age <> 30.

 

Instructions
In this exercise, we'll practice using a WHERE clause with comparison operators to limit the records affected by a command.

Open your database editor of choice.
Start a new query.
If you do not have an empty STUDENTS table created, then type the following statement and execute it:
CREATE TABLE Students(
  firstname varchar(30),
  lastname varchar(30),
  age integer
);
Then execute the following statements to insert some data into the table.

insert into students values ('Mandy', 'Davidson', 32);
insert into students values ('Dandy', 'Davidson', 22);
insert into students values ('Sandy', 'Davidson', 24);
Now run the following statement:

select * from students;
You'll see that we have our create records in the table.

 

For our first comparison, we'll use our WHERE clause to view all records where the person's age is greater than 23.

Type in the following query:

select * from students where age > 23;
and execute the statement.

You'll see that only the two records where the value in the age column is greater than 23 are returned.

 

Now let's change the lastname of the person whose age is 32 to be 'Davies'.

Type in the following statement:

update students set lastname = 'Davies' where age = 32;
and execute it.

Now run a SELECT * FROM students; statement and execute it.

You'll see that only the indicated row was updated.

 

Now let's use the delete operation and specify the record with 'Sandy'.

Type in the following command:

delete from students where firstname = 'Sandy';
and execute it.

You'll see that only the indicated row was updated.

 

It is important to point out that a WHERE clause is at the end of a SELECT, UPDATE, or DELETE statement. Also, a WHERE clause would not be used with an INSERT statement directly as that operation is not supported outside of a subquery.