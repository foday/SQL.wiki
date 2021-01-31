Instructions
Background
Recall that a subquery is just a query within a query. It is also referred to as a nested query or inner query.

The following is an example of a query with a subquery:

SELECT column1, column2 from (select column1, column2 from table);
In execution, the subquery will execute first, store its results in a temporary table and then the outer query will execute its function against that temporary table.

Take note that the parenthesis is necessary to create the subquery.

 

Instructions
In this exercise, we'll demonstrate how to write a subquery.

 

Create a table (Cities)
Follow the below steps to create a Cities table. It'll need columns with the following attributes:

id(int) PRIMARY KEY
name (varchar; length 30), NOT NULL
state varchar(20), NOT NULL
population integer
Open your database editor of choice.
Start a new query.
Type the following in the editor and execute it.
CREATE TABLE Cities(
  id integer primary key,
  name varchar(30) not null,
  state varchar(20),
  population integer
);
Type in the following statements to insert some data into the table.

insert into cities values (1, 'New York', 'New York', 8175133);
insert into cities values (2, 'Los Angeles', 'California', 3792621);
insert into cities values (3, 'Chicago', 'Illinois', 2695598);
insert into cities values (4, 'Houston', 'Texa', 2099451);
insert into cities values (5, 'Philadelphia', 'Pennsylvania', 1526006);
insert into cities values (6, 'Phoenix', 'Arizona', 1445632);
insert into cities values (7, 'San Antonio', 'Texas', 1327407);
insert into cities values (8, 'San Diego', 'California', 1307402);
insert into cities values (9, 'Dallas', 'Texas', 1197816);
insert into cities values (10, 'San Jose', 'California', 945942);
 

Now that our table is setup, we'll perform a query on it that has a subquery.

Say that we wanted to select only the record with the lowest population count.

First we would need to find the record with the lowest population; we can use the min aggregate function for that. Then we can select the columns we want to display using that result within a WHERE clause to act as a filter.

Now type in the following statement:

/* A subquery */
select * from cities WHERE population = (select min(population) from cities);
To understand this query, it is best to start with the inner query. From there you'll find that we'll return a single value, the minimum population amongst all cities. This value will be used with the '=' comparison operator for the outer SELECT statement

You'll find that San Jose has the smallest population count among the cities in our table.

 

What happens when more than one value is returned from the subquery?

Let's add a new row to our table that has the same exact population as San Jose.

insert into cities values (11, 'San Jose Copy', 'California', 945942);
Now, execute the query that has our subquery for a second time.

You'll see the following output:



You'll find that both records are returned. Note, you may have to expand the name column in the result set to see the full name of the city.

 

Of course, we can add another subquery to our subquery and make a sort of chain of commands. Say we wanted to return the record with the lowest id that has the lowest population.

Type in the following statement that uses a subquery within a subquery:

/* A subquery within a subquery */
select * from cities WHERE id = (select min(id) from cities WHERE population = (select min(population) from cities));
Notice how the parenthesis are nesting to indicate which query belongs to which.

Now, execute this query. You'll see it returns the row with the lowest ID and the lowest population.

 

Be aware whether your subquery is returning a single data value like these examples, called a scalar, or multiple columns like a miniature table. The format of a subquery's returned data will determine how that subquery can be used.