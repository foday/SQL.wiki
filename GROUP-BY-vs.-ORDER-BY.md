Instructions
Background
Recall that GROUP BY is used to containerize results returned from an aggregate function.

The below will retrieve data from the specified columns in the specified table and group them according to the specified GROUP BY column.

SELECT column1, column2, AggregateFunction FROM table_name GROUP BY column_name;
Recall also that ORDER BY can be used to order results according to a column

 

Instructions
In this exercise, we will explore how to use GROUP BY and ORDER BY.

 

Create a table (Cities)
Follow the below steps to create a Cities table. It'll need columns with the following attributes:

id(int) PRIMARY KEY
name (varchar; length 30), NOT NULL
state varchar(20), NOT NULL
population integer
Open pgAdmin.
Open the Query Tool.
Type the following in the editor and click on the Execute button.
CREATE TABLE Cities(
  id integer primary key,
  name varchar(30) not null,
  state varchar(20),
  population integer
);
Execute the following statements to insert some data into the table.

insert into cities values (1, 'New York', 'New York', 8175133);
insert into cities values (2, 'Los Angeles', 'California', 3792621);
insert into cities values (3, 'Chicago', 'Illinois', 2695598);
insert into cities values (4, 'Houston', 'Texas', 2099451);
insert into cities values (5, 'Philadelphia', 'Pennsylvania', 1526006);
insert into cities values (6, 'Phoenix', 'Arizona', 1445632);
insert into cities values (7, 'San Antonio', 'Texas', 1327407);
insert into cities values (8, 'San Diego', 'California', 1307402);
insert into cities values (9, 'Dallas', 'Texas', 1197816);
insert into cities values (10, 'San Jose', 'California', 945942);
 

Now let's make some useful comparison in our date using aggregate functions and our GROUP BY clause.

Let's get the total number of cities by state.

Type in the following statement:

/* Total cities by state */
select state, count(name) from cities group by state;
and execute it.

You'll see something like the following output:

 

 

Since the rows are not in any particular order, let's explore the use of ORDER BY.

Type in the following statement:

/* Total cities by state in order */
select state, count(population) from cities group by state order by count;
and execute it. You'll see the same output as before, but in ascending order of the number of citities in each state. (Note that the syntax of this query may vary slightly if you are using a different RDBMS than PostgreSQL). 

That's good, but let's say we wanted them in the opposite order, to see the highest number first.

By default ORDER BY assumes ascending order according to the column type specified. We can also specify DESC to indicate descending order.

Type in the following statement:

/* Total cities by state in descending order */
select state, count(population) from cities group by state order by count desc;
and execute it. We can see the DESC clause worked.

 

Now let's say we wanted to see the total population by state. We can use the SUM aggregate function.

Type in the following statement:

/* Total population by state in descending order */
select state, sum(population) from cities group by state order by sum desc;
Execute the statement.

You'll see the following output:



You'll see that the state of New York (with just New York city) boasts the highest population.

 

NOTE the order by column is the same name as the name of the aggregate function. This is because PostgreSQL will create a result table and the aggregate function will name the column after itself unless you provide an alias.

We could rewrite the above query with an alias and the order by column would need to change in the same manner:

/* Total population by state in descending order */
select state, sum(population) as pop from cities group by state order by pop desc;
If we were to run this query, we would see the result as such:



We can also use ORDER BY without GROUP BY.

Type in the following statement:

/* ORDER BY */
select * from cities order by population;
and execute it to verify.