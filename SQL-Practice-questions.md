Prepared By Russel

## 1)	What do you mean by DBMS? What are its different types?
 A database is a structured collection of data.
A Database Management System (DBMS) is a software application that interacts with the user, applications and the database itself to capture and analyze data. A DBMS allows a user to interact with the database. The data stored in the database can be modified, retrieved and deleted and can be of any type like strings, numbers, images etc.
### There are two types of DBMS:
*	Relational Database Management System: The data is stored in relations (tables). Example – MySQL.
*	Non-Relational Database Management System: There is no concept of relations, tuples and attributes.  Example – Mongo

## 2)	What do you mean by table and field in SQL?
A table refers to a collection of data in an organized manner in form of rows and columns. A field refers to the number of columns in a table. For example:
*Table:  Student_Information
*Field: Stu Id, Stu Name, Stu Marks

## 3)	What is a relationship and what are they?
Database Relationship is defined as the connection between the tables in a database. There are various data basing relationships, and they are as follows:.
*	One to One Relationship.
*	One to Many Relationship.
*	Many to One Relationship.
*	Self-Referencing Relationship.

## 4)	What are the different types of SQL commands?
SQL commands are segregated into the following types:
*a.	DDL – Data Definition Language
*b.	DML – Data Manipulation Language
*c.	DCL – Data Control Language
*d.	TCL – Transaction Control Language

DDL commands are used to define or alter the structure of the database.
*	CREATE: To create databases and database objects
*	ALTER: To alter existing database objects
*	DROP: To drop databases and databases objects
*	TRUNCATE: To remove all records from a table but not its database structure
*	RENAME: To rename database objects
DML commands are used for managing data present in the database.
*	SELECT: To select specific data from a database
*	INSERT: To insert new records into a table
*	UPDATE: To update existing records
*	DELETE: To delete existing records from a table
DCL commands are used to create roles, grant permission and control access to the database objects.
*	GRANT: To provide user access
*	DENY: To deny permissions to users
*	REVOKE: To remove user access
TCL commands are used to manage the changes made by DML statements.
*	COMMIT: To write and store the changes to the database
*	ROLLBACK: To restore the database since the last commit

## 5)	What is an Index?
An index is performance tuning method of allowing faster retrieval of records from the table. An index creates an entry for each value and it will be faster to retrieve data.
## 6)	What is a View?
A view is a virtual table which consists of a subset of data contained in a table. Views are not virtually present, and it takes less space to store. View can have data of one or more tables combined, and it is depending on the relationship.
CREATE VIEW view_name AS SELECT column_name1, column_name2 FROM table_name WHERE CONDITION;
## 7)	What are Views used for?
A view refers to a logical snapshot based on a table or another view. It is used for the following reasons:
*	Restricting access to data.
*	Making complex queries simple.
*	Ensuring data independence.
*	Providing different views of same data.

## 8)	What is a Primary key?

*	A Primary key is a column (or collection of columns) or a set of columns that uniquely identifies each row in the table.
*	Uniquely identifies a single row in the table
*	Null values not allowed	 
Example- In the Student table, Stu_ID is the primary key.
## 9)	What is a unique key?
*	Uniquely identifies a single row in the table.
*	Multiple values allowed per table.
*	Null values allowed.
## 10)	What is a foreign key?
*	Foreign key maintains referential integrity by enforcing a link between the data in two tables.
*	The foreign key in the child table references the primary key in the parent table.
*	The foreign key constraint prevents actions that would destroy links between the child and parent tables.
## 11)	What is a join?
This is a keyword used to query data from more tables based on the relationship between the fields of the tables. Keys play a major role when JOINs are used.
## 12)	What are the types of join and explain each?
There are various types of join which can be used to retrieve data and it depends on the relationship between tables.
*	Inner Join.
Inner join return rows when there is at least one match of rows between the tables.
*	Right Join.
Right join return rows which are common between the tables and all rows of Right hand side table. Simply, it returns all the rows from the right hand side table even though there are no matches in the left hand side table.
*	Left Join.
Left join return rows which are common between the tables and all rows of Left hand side table. Simply, it returns all the rows from Left hand side table even though there are no matches in the Right hand side table.
*	Full Join.
Full join return rows when there are matching rows in any one of the tables. This means, it returns all the rows from the left hand side table and all the rows from the right hand side table.
## 13  What is Self-Join?
Self-join is set to be query used to compare to itself. This is used to compare values in a column with other values in the same column in the same table. ALIAS ES can be used for the same table comparison.
##14)  What is Cross-Join?
Cross join defines as Cartesian product where number of rows in the first table multiplied by number of rows in the second table. If suppose, WHERE clause is used in cross join then the query will work like an INNER JOIN.
## 15)	What is a constraint?
Constraint can be used to specify the limit on the data type of table. Constraint can be specified while creating or altering the table statement. Sample of constraint are.
*	NOT NULL.
*	CHECK.
*	DEFAULT.
*	UNIQUE.
*	PRIMARY KEY.
*	FOREIGN KEY.
## 16)	What is the difference between DELETE and TRUNCATE commands?
DELETE command is used to remove rows from the table, and WHERE clause can be used for conditional set of parameters. Commit and Rollback can be performed after delete statement.
TRUNCATE removes all rows from the table. Truncate operation cannot be rolled back.
DELETE FROM table_name WHERE condition;
TRUNCATE TABLE customers;
DROP TABLE customers;
## 17)	What is the difference between TRUNCATE and DROP statements?
TRUNCATE removes all the rows from the table, and it cannot be rolled back. DROP command removes a table from the database and operation cannot be rolled back.

## 18)	What is an ALIAS command?
ALIAS name can be given to a table or column. This alias name can be referred in WHERE clause to identify the table or column.
Example-.
Select st.StudentID, Ex.Result from student st, Exam as Ex where st.studentID = Ex. StudentID
## 19)	How to select unique records from a table?
Select unique records from a table by using DISTINCT keyword.
Select DISTINCT StudentID, StudentName from Student.
## 20)	What is the command used to fetch first 5 characters of the string?
There are many ways to fetch first 5 characters of the string -.
Select SUBSTRING(StudentName,1,5) as studentname from student
## 21)	What are aggregate and scalar functions?
Aggregate functions are used to evaluate mathematical calculation and return single values. This can be calculated from the columns in a table. Scalar functions return a single value based on the input value.
Example -.
Aggregate – max(), count - Calculated with respect to numeric.
Scalar – UCASE(), NOW() – Calculated with respect to strings.
## 22)	Which operator is used in query for pattern matching?
LIKE operator is used for pattern matching, and it can be used as -.
*1.	% - Matches zero or more characters.
*2.	_(Underscore) – Matching exactly one character.
## 23)	How can you create an empty table from an existing table?
Example will be -.
`Select * into studentcopy from student where 1=2`
Here, we are copying student table to another table with the same structure with no rows copied.
## 24)	What is the difference between CHAR and VARCHAR2 datatype in SQL?
When stored in a database, varchar2 uses only the allocated space. E.g. if you have a varchar2(1999) and put 50 bytes in the table, it will use 52 bytes.
But when stored in a database, char always uses the maximum length and is blank-padded. E.g. if you have char(1999) and put 50 bytes in the table, it will consume 2000 bytes.
##25)	Update specific records (column value) in the table ?
update emp set job='TEAM LEAD' where ename = 'jane';
## 26)	Are NULL values same as that of zero or a blank space? 
A NULL value is not at all same as that of zero or a blank space. NULL value represents a value which is unavailable, unknown, assigned or not applicable whereas a zero is a number and blank space is a character.
##27)	What is the need for group functions in SQL? 
Group functions work on the set of rows and returns one result per group. Some of the commonly used group functions are: AVG, COUNT, MAX, MIN, SUM, VARIANCE.

## 28)	Write a SQL query to find the names of employees that begin with ‘A’?
To display name of the employees that begin with ‘A’, type in the below command:
*	`SELECT * FROM Table_name WHERE EmpName like 'A%'`

## 29)	Write a SQL query to get the third highest salary of an employee from employee_table?
*`SELECT TOP 1 salary FROM(
*SELECT TOP 3 salary FROM employee_table
*ORDER BY salary DESC) AS emp
*ORDER BY salary ASC;`

## 30)	How can you insert NULL values in a column while inserting the data?
NULL values can be inserted in the following ways:
*	Implicitly by omitting column from column list.
*	Explicitly by specifying NULL keyword in the VALUES clause
*`INSERT INTO tablename (col1,col2,col3) VALUES ( NULL,NULL,NULL);`
*`INSERT INTO tablename (col1,col2) VALUES ( 100,”name”);`

## 31)	What is the main difference between ‘BETWEEN’ and ‘IN’ condition operators?
BETWEEN operator is used to display rows based on a range of values in a row whereas the IN condition operator is used to check for values contained in a specific set of values.
Example of BETWEEN:
*`SELECT * FROM Students where ROLL_NO BETWEEN 10 AND 50;`
Example of IN: SELECT * FROM students where ROLL_NO IN (8,15,25);

## 32)	What is the difference between ‘HAVING’ CLAUSE and a ‘WHERE’ CLAUSE?
HAVING clause can be used only with SELECT statement. It is usually used in a GROUP BY clause and whenever GROUP BY is not used, HAVING behaves like a WHERE clause. 
Having Clause is only used with the GROUP BY function in a query whereas WHERE Clause is applied to each row before they are a part of the GROUP BY function in a query.

## 33)	List some case manipulation functions in SQL?
There are three case manipulation functions in SQL, namely:
LOWER: This function returns the string in lowercase. It takes a string as an argument and returns it by converting it into lower case. Syntax:
 LOWER(‘string’)
*	UPPER: This function returns the string in uppercase. It takes a string as an argument and returns it by converting it into uppercase. 
Syntax:		UPPER(‘string’)
*	INITCAP: This function returns the string with the first letter in uppercase and rest of the letters in lowercase. Syntax:		 INITCAP(‘string’)

## 32)	What does UNION do? What is the difference between UNION and UNION ALL?
UNION merges the contents of two structurally-compatible tables into a single combined table. The difference between UNION and UNION ALL is that UNION will omit duplicate records whereas UNION ALL will include duplicate records.
It is important to note that the performance of UNION ALL will typically be better than UNION, since UNION requires the server to do the additional work of removing any duplicates. So, in cases where is is certain that there will not be any duplicates, or where having duplicates is not a problem, use of UNION ALL would be recommended for performance reasons.

## 33)	What is the difference between the WHERE and HAVING clauses?
When GROUP BY is not used, the WHERE and HAVING clauses are essentially equivalent.
However, when GROUP BYis used:
*	The WHERE clause is used to filter records from a result. The filtering occurs before any groupings are made.
*	The HAVING clause is used to filter values from a group (i.e., to check conditions after aggregation into groups has been performed).

## 34)	What is the group by clause used for?
The group by clause combines all those records that have identical values in a particular field or any group of fields.

## 35)	What is Auto Increment in SQL?
Auto increment keyword allows the user to create a unique number to get generated when a new record is inserted into a table. Auto increment keyword can be used whenever Primary Key is used. AUTO INCREMENT keyword is used in Oracle and IDENTITY keyword is used in SQL Server.
## 36)	30. What is a temp table?
Ans. A temp table is a temporary storage structure to store the data temporarily.
## 37)	31. How to avoid duplicate records in a query? 
The SQL SELECT DISTINCT query is used to return only unique values. It eliminates all the duplicated values.
## 38)	How to find the duplicate records in a table?
*`SELECT column_name, COUNT(column_name)
*FROM table_name
*GROUP BY column_name
*HAVING COUNT(column_name) > 1;`

## 39)	What is the difference between Rename and Alias?
‘Rename’ is a permanent name given to a table or column
‘Alias’ is a temporary name given to a table or column.
40)	What is the difference between UNIQUE and PRIMARY KEY constraints?
There should be only one PRIMARY KEY in a table whereas there can be any number of UNIQUE Keys.
PRIMARY KEY doesn’t allow NULL values whereas unique key allows NULL values.
## 41)	What is a NULL value?
A field with a NULL value is a field with no value. A NULL value is different from a zero value or a field that contains spaces. A field with a NULLvalue is one that has been left blank during record creation. Assume, there is a field in a table is optional and it is possible to insert a record without adding a value to the optional field then the field will be saved with a NULLvalue.
## 42)	What is the difference between NULL value, Zero, and Empty/Blank space?
As I mentioned earlier, Null value is field with no value which is different from zero value and blank space.
Null value is a field with no value.
Zero is a number
Blank space is the value we provide. The ASCII value of space is CHAR(32).

NULL is a absence of value, where a field having NULL is not allocated any memory, where as Empty fields have empty value with allocated space in memory, setting the value to an empty string or empty character ("" or '')
## 43)	How to Test for NULL Values?
A field with a NULL value is a field with no value. NULL value cannot be compared with other NULL values. Hence, It is not possible to test for NULLvalues with comparison operators, such as =, <, or <>. For this, we have to use the IS NULL and IS NOT NULL operators.
Example:
* `SELECT column_names FROM table_name WHERE column_name IS NULL;`
* `SELECT column_names FROM table_name WHERE column_name IS NOT NULL;`
## 44)	What is Stored procedure?
A Stored Procedure is a collection of SQL statements that have been created and stored in the database to perform a particular task. The stored procedure accepts input parameters and processes them and returns a single value such as a number or text value or a result set (set of rows).
## 45)	What is a Trigger?
A Trigger is a SQL procedure that initiates an action in response to an event (Insert, Delete or Update) occurs. When a new Employee is added to an Employee_Details table, new records will be created in the relevant tables such as Employee_Payroll, Employee_Time_Sheet etc.,

## 46)	Which TCP/IP port does different database are run?
By default, Microsoft SQL Server is 1433
By default, MYSQL is 3306
By default, Oracle is 1521

## 47)	Define the SELECT INTO statement.
The SELECT INTO statement copies data from one table into a new table. The new table will be created with the column-names and types as defined in the old table. You can create new column names using the AS clause.
## 48)	SELECT * INTO newtable [IN externaldb]
FROM oldtable
WHERE condition;
## 49)	Define the SELECT INTO statement.
The SELECT INTO statement copies data from one table into a new table. The new table will be created with the column-names and types as defined in the old table. You can create new column names using the AS clause.
## 50)	What is the difference between Delete, Truncate and Drop command?
The difference between the Delete, Truncate and Drop command is

*	Delete command is a DML command, it is used to delete rows from a table. It can be rolled back.
*	Truncate is a DDL command, it is used to delete all the rows from the table and free the space containing the table. It can’t be rolled back.
*	Drop is a DDL command, it removes the complete data along with the table structure (unlike truncate command that removes only the rows). All the tables’ rows, indexes, and privileges will also be removed.

## 51)	What are string functions in SQL?
SQL string functions are used primarily for string manipulation. Some of the widely used SQL string functions are
* •	LEN() – It returns the length of the value in a text field
* •	LOWER() – It converts character data to lower case
* •	UPPER() – It converts character data to upper case
* •	SUBSTRING() – It extracts characters from a text field
* •	LTRIM() – It is to remove all whitespace from the beginning of the string
* •	RTRIM() – It is to remove all whitespace at the end of the string
* •	CONCAT() – Concatenate function combines multiple character strings together
* •	REPLACE() –  To update the content of a string.

## 52)	Describe SQL comments?
Single Line Comments: Single line comments start with two consecutive hyphens (--) 
and ended by the end of the line
Multi-Line Comments: Multi-line comments start with /* and end with */. Any text between /* and */ will be ignored.

## 53)	What is the difference between NVL and NVL2 functions?
he NVL (exp1, exp2) function converts the expression exp1 to the target expression exp2 if exp1 contains NULL. exp1 has same data type as that of a return value.
The NVL2 (exp1, exp2, exp3) function checks the first expression exp1, if exp1 is not null then, the second expression exp2 is returned as a result. If the first expression exp1 is null, then the third expression exp3 is returned as a result.

## 54) How to fetch common records from two tables?
using INTERSECT
`select studentId from student INTERSECT select studentId from exam;`

## 55) How to fecth ODD and EVEN row numbers
`select studentID from ( select rowno, studentID from stuent) where mod(rowno, 2)=0;` Even, reminder for Odd =1

### ADVANCED SQL Questions:
### 001) is there any way to find out column is indexed or not? If yes how?
select * from all_ind_columns where table_name='VGITRANTBL';
output sample:
* 	INDEX_OWNER	INDEX_NAME	TABLE_OWNER	TABLE_NAME	COLLMN_NAME	COLLMN_POSITION	COLLUMN_LENGTH	CHAR_LENGTH	DESCEND
* 1	AWDVGIOWNER	VGITRANTBL_PK	AWDVGIOWNER	VGITRANTBL	TYPECD	1	8	8	ASC
* 2	AWDVGIOWNER	VGITRANTBL_PK	AWDVGIOWNER	VGITRANTBL	KEYCD	2	15	15	DSC

### 002) Explain Rank as aggregate function with examples. (100% Advanced SQL Interview Questions )?

### 003) How many types of privileges available in SQL?
System Privilege: System privileges deal with an object of a particular type and specifies the right to perform one or more actions on it which include Admin allows a user to perform administrative tasks, ALTER ANY INDEX, ALTER ANY CACHE GROUP CREATE/ALTER/DELETE TABLE, CREATE/ALTER/DELETE VIEW etc.
Object Privilege: This allows to perform actions on an object or object of another user(s) viz. table, view, indexes etc. Some of the object privileges are EXECUTE, INSERT, UPDATE, DELETE, SELECT, FLUSH, LOAD, INDEX, REFERENCES etc.
###004) How to select first 5 characters from First name in Employee table?
Oracle : Select Substr(First_name,0,5) from Employee;
MS SQL: Select Substr(First_name,1,5) from Employee;
MySQL: Select Substr(First_name,1,5) from Employee;


### 005) What is subquery?
Subquery is query within query.
Select * from Employee where dept_no In 
(Select dept_no from department where department_name=’Oracle’);  --or
Select * from emp E where Not exists(Select dept From emp D where E.dept != D.dept);

## Exam Exercise:
### Q.1001 For a table orders having a column defined simply as customer_id VARCHAR(100), consider the following two query results:
SELECT count(customer_id) AS total FROM orders;
+-------+
| total |
+-------+
|  100  |
+-------+
SELECT count(customer_id) AS cust_123_total FROM orders WHERE customer_id = '123';
+----------------+
| cust_123_total |
+----------------+
|       15       |
+----------------+
Given the above query results, what will be the result of the query below?
SELECT count(customer_id) AS cust_not_123_total FROM orders WHERE customer_id <> '123';

Answer:   ?
### Q.1002 Given the following tables:
`sql> SELECT * FROM runners;
+----+--------------+
| id | name         |
+----+--------------+
|  1 | John Doe     |
|  2 | Jane Doe     |
|  3 | Alice Jones  |
|  4 | Bobby Louis  |
|  5 | Lisa Romero  |
+----+--------------+	sql> SELECT * FROM races;`
`+----+----------------+-----------+
| id | event                   | winner_id |
+----+----------------+-----------+
|  1 | 100 meter dash |  2        |
|  2 | 500 meter dash |  3        |
|  3 | cross-country     |  2        |
|  4 | triathalon            |  NULL |
+----+----------------+-----------+`

	
### What will be the result of the query below?
sql> SELECT * FROM runners WHERE id NOT IN (SELECT winner_id FROM races);
Explain your answer and also provide an alternative version of this query that will avoid the issue that it exposes.
Answer:
Surprisingly, given the sample data provided, the result of this query will be an empty set. The reason for this is as follows: If the set being evaluated by the SQL NOT IN condition contains any values that are null, then the outer query here will return an empty set, even if there are many runner ids that match winner_ids in the races table. Knowing this, a query that avoids this issue would be as follows:

`SELECT * FROM runners WHERE id NOT IN (SELECT winner_id FROM races WHERE winner_id IS NOT null);`

### Q.1003
What is wrong with this SQL query? Correct it so it executes properly.
`SELECT Id, YEAR(BillingDate) AS BillingYear 
FROM Invoices
WHERE BillingYear >= 2010;`

Answer:
The expression BillingYear in the WHERE clause is invalid. Even though it is defined as an alias in the SELECT phrase, which appears before the WHERE phrase, the logical processing order of the phrases of the statement is different from the written order. Most programmers are accustomed to code statements being processed generally top-to-bottom or left-to-right, but T-SQL processes phrases in a different order.
The correct query should be:

`SELECT Id, YEAR(BillingDate) AS BillingYear
FROM Invoices
WHERE YEAR(BillingDate) >= 2010;`

### Q.1004
Write an SQL Query to find list of Employee_Name start with ‘E’ from the below table
|  Employee_Name   	|  Salary|
-----------------------------------------
|  John            		|  2500  |
|  Emma            	|  3500  |
|  Mark            		|  5500  |
|  Anne            		|  6500  |
-----------------------------------------

Answer: SELECT * FROM Employee_Details WHERE Employee_Name like 'E%';

### Q.1005
Assume a schema of Emp ( Id, Name, DeptId ) , Dept ( Id, Name).
If there are 10 records in the Emp table and 5 records in the Dept table, how many rows will be displayed in the result of the following SQL query:
Select * From Emp, Dept;
Explain your answer:
as a “cartesian product” or “cross join”, which is the default whenever the ‘where’ clause is omitted. The query will result in 50 rows.
### Q.1006
Given a table SALARIES, such as the one below, that has m = male and f = female values. Swap all f and m values (i.e., change all f values to m and vice versa) with a single update query and no intermediate temp table.
Id  Name  	Sex  Salary
1   A     		m     2500
2   B     		f       1500
3   C    		m     5500
4   D    		f       500

Answer:
UPDATE SALARIES SET sex = CASE sex WHEN 'm' THEN 'f' ELSE 'm' END

### Q.1007
To select all the even/odd number records from a table:
select empno, ename from emp where mod(empno,2)=0;   even records in oracle
select empno, ename from emp where mod(empno,2)=1;	odd records in oracle

Select * from table where id % 2 <> 0;   odd in mysql
SELECT * FROM EMPLOYEE 
WHERE id IN(SELECT id FROM EMPLOYEE WHERE id%2 = 0);  even in mysql with subquery

### Q.1008

Write a SQL query to find the 10th highest employee salary from an Employee table. Explain your answer. (Note: You may assume that there are at least 10 records in the Employee table.)
Answer: This can be done as follows:

SELECT TOP (1) Salary FROM
(
    SELECT DISTINCT TOP (10) Salary FROM Employee ORDER BY Salary DESC
) AS Emp ORDER BY Salary;

This works as follows:

First, the SELECT DISTINCT TOP (10) Salary FROM Employee ORDER BY Salary DESC query will select the top 10 salaried employees in the table. However, those salaries will be listed in descending order. That was necessary for the first query to work, but now picking the top 1 from that list will give you the highest salary not the the 10th highest salary.

Therefore, the second query reorders the 10 records in ascending order (which the default sort order) and then selects the top record (which will now be the lowest of those 10 salaries).

Not all databases support the TOP keyword. For example, MySQL and PostreSQL use the LIMIT keyword, as follows:
SELECT Salary FROM
(
    SELECT DISTINCT Salary FROM Employee ORDER BY Salary DESC LIMIT 10
) AS Emp ORDER BY Salary LIMIT 1;

Or even more concisely, in MySQL this can be:
SELECT DISTINCT Salary FROM Employee ORDER BY Salary DESC LIMIT 9,1;
And in PostgreSQL this can be:

SELECT DISTINCT Salary FROM Employee ORDER BY Salary DESC LIMIT 1 OFFSET 9;

### Q.1008
Find the SQL statement below that is equal to the following: 
SELECT name FROM customer WHERE state = 'VA';

A.	SELECT name IN customer WHERE state IN ('VA');
B.	SELECT name IN customer WHERE state = 'VA';
C.	SELECT name IN customer WHERE state = 'V';
D.	SELECT name FROM customer WHERE state IN ('VA');

Answer: D

##Q.1009

Given a table dbo.users where the column user_id is a unique numeric identifier, how can you efficiently select the first 100 odd user_id values from the table?

(Assume the table contains well over 100 records with odd user_id values.)

Answer: 

SELECT TOP 100 user_id FROM dbo.users WHERE user_id % 2 = 1 ORDER BY user_id


### Q.1010

How can you select all the even number records from a table? 
Answer: To select all the even number records from a table:
Select * from table where id % 2 = 0 


### Q.1011

Given a table Employee having columns empName and empId, what will be the result of the SQL query below?

select empName from Employee order by 2 desc;

Answer: cause the statement to throw an error while executing the above sql query. “Order by 2” is only valid when there are at least two columns being used in select statement.

### Q.1012

What is the command used to fetch the first 5 characters of a string?
Some of the ways to fetch the first 5 characters of a string are as follows:

Answer: 
SELECT RIGHT(EmpName,5) AS EmployeeName FROM Employee
SELECT SUBSTRING(EmpName,1,5) AS EmployeeName FROM Employee

### Q.1013
How do you get the last id without the max function?
In MySQL:	         select id from table order by id desc limit 1
In SQL Server:	select top 1 id from table order by id desc
### Q.1014
Write a query to insert/update Col2’s values to look exactly opposite to Col1’s values.

Col1	Col2
1	0
0	1
0	1
0	1
1	0
0	1
1	0
1	0

Answer:
update table set col2 = case when col1 = 1 then 0 else 1 end;


### Q.1015

Table is as follows:

ID	C1		C2		C3
1	Red		Yellow		Blue
2	NULL		Red		Green
3	Yellow		NULL		Violet
Print the rows which have ‘Yellow’ in one of the columns C1, C2, or C3, but without using OR.

Answer:
SELECT * FROM table WHERE 'Yellow' IN (C1, C2, C3);

### Q.1015

Consider the Employee table below.
Emp_Id	Emp_name	Salary	Manager_Id
10		Anil		50000		18
11		Vikas		75000		16
12		Nisha		40000		18
13		Nidhi		60000		17
14		Priya		80000		18
15		Mohit		45000		18
16		Rajesh		90000		–
17		Raman		55000		16
18		Santosh	65000		17
Write a query to generate below output:

Manager_Id	Manager		Average_Salary_Under_Manager
16		Rajesh			65000
17		Raman			62500
18		Santosh		53750

Answer:
select b.emp_id as "Manager_Id",
          b.emp_name as "Manager", 
          avg(a.salary) as "Average_Salary_Under_Manager"
from Employee a, Employee b
where a.manager_id = b.emp_id
group by b.emp_id, b.emp_name
order by b.emp_id;


### Q.1016

How to add new Employee details in an Employee_Details table with the following details?
Employee_Name: John, Salary: 5500, Age: 29?

Answer: 
INSERT into Employee_Details (Employee_Name, Salary, Age) VALUES (‘John’, 5500 , 29);


### Q.1017
How to find a duplicate record?

1.	1.duplicate records with one field

2.	2.duplicate records with more than one field

> 1
> SELECT name, COUNT(email) FROM users
>  GROUP BY email
>  HAVING COUNT(email) > 1; 
> 2
> SELECT name, email, COUNT(*) FROM users
>  GROUP BY name, email
>  HAVING COUNT(*) > 1;

### Q.1018
What is the difference between Union and Union All command?
Table1 has 10 records, Table2 has 10 records. Last record from both the tables are same.
If you run Union query.
SELECT * FROM Table1
UNION
SELECT * FROM Table2

If you run Union All query.
SELECT * FROM Table1
UNION ALL
SELECT * FROM Table2

Union Output: Total 20 records 
Union all Output: Total 19 records

Note: Data type of all the columns in the two tables should be same.

### Q.1019  
How to add a column ‘Salary’ to a table Employee_Details?

Answer: ALTER TABLE Employee_Details ADD (Salary);

### Q.1020
Given the following tables:

> SELECT * FROM users;
> user_id  	username
> 1        		John Doe                                                                               
> 2        		Jane Don                                                                               
> 3       		Alice Jones                                                                            
> 4       		Lisa Romero

> SELECT * FROM training_details;
> user_training_id  	user_id  	training_id  	training_date
> 1                	 	1        		1            		"2015-08-02"
> 2                 		2        		1            		"2015-08-03"
> 3                 		3        		2           		"2015-08-02"
> 4                 		4        		2            		"2015-08-04"
> 5                 		2        		2            		"2015-08-03"
> 6                 		1        		1            		"2015-08-02"
> 7                 		3        		2            		"2015-08-04"
> 8                		4        		3            		"2015-08-03"
> 9                		1        		4            		"2015-08-03"
> 10                		3        		1            		"2015-08-02"
> 11                		4        		2            		"2015-08-04"
> 12                		3        		2            		"2015-08-02"
> 13                		1        		1            		"2015-08-02"
> 14                		4        		3            		"2015-08-03"
Write a query to get the list of users who took the a training lesson more than once in the same day, grouped by user and training lesson, each ordered from the most recent lesson date to oldest date.
Answer:
> SELECT   u.user_id, u.username, t.training_id, t.training_date,
>          count( t.user_training_id ) AS count
>   FROM users u JOIN training_details t ON t.user_id = u.user_id
>   GROUP BY u.user_id,
>            u.username,
>            t.training_id,
>            t.training_date
>   HAVING count( t.user_training_id ) > 1
>   ORDER BY t.training_date DESC;

Output:
> user_id  username      training_id  training_date             count
> 4        Lisa Romero   2            August, 04 2015 00:00:00  2
> 4        Lisa Romero   3            August, 03 2015 00:00:00  2
> 1        John Doe      1            August, 02 2015 00:00:00  3
> 3        Alice Jones   2            August, 02 2015 00:00:00  2

### Q.1021
How to change a value of the field ‘Salary’ as 7500 for an Employee_Name ‘John’ in a table Employee_Details?

Answer:
UPDATE Employee_Details set Salary = 7500 where Employee_Name = ‘John’;

### Q.1022
Write the command to remove all Players named Sachin from the Players table.

Answer: DELETE from Players WHERE Player_Name = ‘Sachin’

### Q.1023
How do you copy data from one table to another table?
INSERT INTO table2 (column1, column2, column3 ...)
SELECT column1, column2, column3...
FROM table1
WHERE condition;

### Q.1024
Write an SQL Query to find an Employee_Name whose Salary is equal or greater than 5000 from the below table Employee_Details.
> |  Employee_Name   	|  Salary|
> -----------------------------------------
> |  John            		|  2500  |
> |  Emma            	        |  3500  |
> |  Mark            		|  5500  |
> |  Anne            		|  6500  |
> -----------------------------------------

Answer: `SELECT Employee_Name FROM Employee_Details WHERE Salary>=5000;`

### Q.1025
How do you update F as M and M as F from the below table TestTable? 
> |  Name    	|  Gender  |
> -------------------------------------
> |  John   	 |     M    |
> |  Emma     	 |     F     |
> |  Mark   	 |     M    |
> |  Anne   	 |     F     |
> -------------------------------------

Answer: `UPDATE TestTable SET Gender = CASE Gender WHEN 'F' THEN 'M' ELSE 'F' END;`

Advanced
### Q.1026 
Given these contents of the Customers table:
> Id	Name			ReferredBy
> 1	John Doe		NULL
> 2	Jane Smith		NULL
> 3	Anne Jenkins		2
> 4	Eric Branford		NULL
> 5	Pat Richards		1
> 6	Alice Barnes		2
Here is a query written to return the list of customers not referred by Jane Smith:
`SELECT Name FROM Customers WHERE ReferredBy <> 2;`

What will be the result of the query? Why? What would be a better way to write it?
Answer:
Although there are 4 customers not referred by Jane Smith (including Jane Smith herself), the query will only return one: Pat Richards. All the customers who were referred by nobody at all (and therefore have NULL in their ReferredBy column) don’t show up. But certainly, those customers weren’t referred by Jane Smith, and certainly NULL is not equal to 2, so why didn’t they show up?
SQL Server uses three-valued logic, which can be troublesome for programmers accustomed to the more satisfying two-valued logic (TRUE or FALSE) most programming languages use. In most languages, if you were presented with two predicates: ReferredBy = 2 and ReferredBy <> 2, you would expect one of them to be true and one of them to be false, given the same value of ReferredBy. In SQL Server, however, if ReferredBy is NULL, neither of them is true and neither of them is false. Anything compared to NULL evaluates to the third value in three-valued logic: UNKNOWN.
The query should be written in one of two ways:
`SELECT Name FROM Customers WHERE ReferredBy IS NULL OR ReferredBy <> 2;`
…or:
> SELECT Name FROM Customers 
> WHERE ISNULL(ReferredBy, 0) <> 2; 		-- (Or COALESCE() )
Watch out for the following, though!
`SELECT Name FROM Customers WHERE ReferredBy = NULL OR ReferredBy <> 2;`
This will return the same faulty set as the original. Why? We already covered that: Anything compared to NULL evaluates to the third value in the three-valued logic: UNKNOWN. That “anything” includes NULL itself! That’s why SQL Server provides the IS NULL and IS NOT NULL operators to specifically check for NULL. Those particular operators will always evaluate to true or false.
Even if a candidate doesn’t have a great amount of experience with SQL Server, diving into the intricacies of three-valued logic in general can give a good indication of whether they have the ability to learn it quickly or whether they will struggle with it.

### Q.1027 

Given a table TBL with a field Nmbr that has rows with the following values:

1, 0, 0, 1, 1, 1, 1, 0, 0, 1, 0, 1, 0, 1, 0, 1

Write a query to add 2 where Nmbr is 0 and add 3 where Nmbr is 1.

Answer:
update TBL set Nmbr = case when Nmbr = 0 then Nmbr+2 else Nmbr+3 end;

### Q.1028 

What will be the output of the below query, given an Employee table having 10 records?

BEGIN TRANSACTION
TRUNCATE TABLE Employees
ROLLBACK
SELECT * FROM Employees

Answer: 
This query will return 10 records as TRUNCATE was executed in the transaction. TRUNCATE does not itself keep a log but BEGIN TRANSACTION keeps track of the TRUNCATE command

