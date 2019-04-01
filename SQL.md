##
SQL stands for Structured Query Language.

## Basic
```sql
SHOW DATABASES; //command list databases manage by server
SHOW TABLES; //command list tables manage in current selected database
SHOW COLUMNS FROM <table_name>; //command list columns in a given table

SELECT <column_list> FROM <table_name>; // command select from table data specify in column list
SELECT FirstName, LastName, City  FROM customers;
SELECT *  FROM customers;

//Multiple Queries
SELECT FirstName FROM customers;
SELECT City FROM customers;

//Distinct ignore duplicate data
SELECT DISTINCT column_name1, column_name2 FROM table_name;

//LIMIT use for limit the result to retrieve just a subset of records
SELECT <column_list> FROM <table_name> LIMIT <number_of_records>;
SELECT ID, FirstName, LastName, City FROM customers LIMIT 5; //retrieve 5 records from customers table
//LIMIT by pickup
SELECT ID, FirstName, LastName, City FROM customers LIMIT 3,4; // pick up 4 records, starting from the third position:

// Fully Qualified Names
SELECT customers.City FROM customers;

// ORDER BY is used with SELECT to sort the returned data.
SELECT * FROM customers ORDER BY FirstName; //default order result by ascending
// ORDER BY multiple column
SELECT * FROM customers ORDER BY LastName, Age; // order by priority LastName > Age
```

## Intermediate
#### WHERE clause is used to extract only those records that fulfill a specified criterion.
```SQL
SELECT <column_list> FROM <table_name> WHERE condition;
SELECT * FROM customers WHERE ID = 7;
```
The following comparison operators can be used in the WHERE clause:
* = 
* !=
* \>
* \<
* \<=
* \>=
* BETWEEN inclusive range
```SQL
SELECT EventId, EventName
FROM EventMaster
WHERE EventDate BETWEEN '10/15/2009' AND '10/18/2009'
```
#### Filtering with AND, OR
Logical Operators
* **AND** TRUE if both expressions are TRUE
* **OR** TRUE if ether expression is TRUE
* **IN** TRUE if the operand is equal to one of a list of expressions
* **NOT** return TRUE if expression is not TRUE
```SQL
SELECT * FROM customers WHERE Age >= 30 AND Age <= 40;
SELECT * FROM customers WHERE City = 'New York' OR City = 'Chicago';
SELECT * FROM customers WHERE City = 'New York' AND (Age=30 OR Age=35); //combine AND + OR

// This is bad query
SELECT * FROM customers WHERE City = 'New York' OR City = 'Los Angeles' OR City = 'Chicago';
// The better is using In instead of OR in this case
SELECT * FROM customers WHERE City IN ('New York', 'Los Angeles', 'Chicago');

// NOT IN are using opposite with IN
SELECT * FROM customers WHERE City NOT IN ('New York', 'Los Angeles', 'Chicago'); // we don't want to select customers who's city in ('New York', 'Los Angeles', 'Chicago')

```
### CONCAT Function 
```SQL
SELECT CONCAT(FirstName, ', ' , City) FROM customers; //-> result will be : "John, New York"
SELECT CONCAT(FirstName,', ', City) AS new_column FROM customers; // assign a custom name to the resulting column using the AS keyword
```

### Arithmetic Operators
The Arithmetic operators include addition (+), subtraction (-), multiplication (*) and division (/). 
```SQL
// adds 500 to each employee's salary and selects the result
SELECT ID, FirstName, LastName, Salary+500 AS Salary FROM employees;
```

### Functions
#### UPPER, LOWER, SQRT, AVG, SUM
```SQL
// UPPER function converts all letters in the specified string to uppercase otherwise using LOWER.
SELECT FirstName, UPPER(LastName) AS LastName FROM employees;
// Calculate the square root of each Salary:
SELECT Salary, SQRT(Salary) FROM employees;
// AVG function returns the average value of a numeric column:
SELECT AVG(Salary) FROM employees;
// SUM of all employee salary
SELECT SUM(Salary) FROM employees;
```

### Subqueries
A subquery is a query within another query. 
Let's consider an example. We might need the list of all employees whose salaries are greater than the average.
First, calculate the average then compare with the average this can be accomplished by subqueries:
```SQL
SELECT FirstName, Salary FROM employees 
WHERE  Salary > (SELECT AVG(Salary) FROM employees) 
ORDER BY Salary DESC;
```

### Like Operator
The **LIKE** keyword is useful when specifying a search condition within **WHERE** clause.  
SQL pattern matching enables you to use "_" to match any single character and "%" to match an arbitrary number of characters (including zero characters).
```SQL
SELECT <column_name> FROM table_name WHERE <column_name> LIKE pattern;
```
Sample
```SQL
//select employees whose FirstNames begin with the letter A:
SELECT * FROM employees WHERE FirstName LIKE 'A%';
//selects all employees with a LastName ending with the letter "s":
SELECT * FROM employees WHERE LastName LIKE '%s';
```

### MIN Function
```SQL
//to know the minimum salary among the employees.
SELECT MIN(Salary) AS Salary FROM employees;
```

## Advance


## Note
* sql is case insensitive.
* A single SQL statement can be placed on one or more text lines.
* multiple SQL statements can be combined on a single text line.
* White spaces and multiple lines are ignored in SQL.
* Using "fully qualified name" (pattern table.column) is especially useful when working with multiple tables that may share the same column names.
* When working with text columns, surround any text that appears in the statement with single quotation marks (').  
`SELECT * FROM customers WHERE City = 'New York';`
