[Up](https://github.com/gecko-8/devwiki/wiki/SQL)

# Database

## Create  
```CREATE DATABASE <database name>```

## Delete  
```DROP DATABASE <database name>```  

# Tables

## Create  
```
CREATE TABLE <table name> (
    <column 1 name> <column 1 data type> <optional constraints>,
    <column 2 name> <column 2 data type> <optional constraints>,
    ...
)
```

## Delete  
```DROP TABLE <table name>```

## Constraints

### Add Primary Key Constraint
```ALTER TABLE <table name> ADD PRIMARY KEY (<comma separated columns>)```

### Add Constraint  
```ALTER TABLE <table name> ADD CONSTRAINT <constraint name> <constraint type> <any constraint parameters>```  
e.g. ```ALTER TABLE <table name> ADD CONSTRAINT unique_email UNIQUE (email)```  
    or  
```ALTER TABLE <table name> ADD <constraint type> <any constraint parameters>```  
NOTE: Database will automatically create a constraint name that may not be as readable

### Delete Constraint  
```ALTER TABLE <table name> DROP CONSTRAINT <constraint name>```

### CHECK Constraint  
```ALTER TABLE <table name> ADD CONSTRAINT <constraint name> CHECK (<allowed value comparison>)```  
e.g. ```ALTER TABLE person ADD CONSTRAINT gender_constraint CHECK (gender == 'Male' OR gender == 'Female' OR gender == 'Other')```  
e.g. ```ALTER TABLE product ADD CONSTRAINT price_constraint CHECK (price > 0)```  

# Rows

## Insert  
```
INSERT INTO <table name> (
 <column 1 name>,
 <column 2 name>,
 ...)
VALUES (<column 1 value>, <column 2 value>, ...)
```

## Insert Ignoring Conflicts (nothing inserted)  
```
INSERT INTO <table name> (
 <column 1 name>,
 <column 2 name>,
 ...)
VALUES (<column 1 value>, <column 2 value>, ...)
ON CONFLICT (<column1>, <column2>, ...) DO NOTHING;
```  
NOTE: ON CONFLICT columns must have UNIQUE constraints.

## Insert But Take Latest in a Conflict (latest inserted)  
```
INSERT INTO <table name> (
 <column 1 name>,
 <column 2 name>,
 ...)
VALUES (<column 1 value>, <column 2 value>, ...)
ON CONFLICT (<column1>, <column2>, ...) DO UPDATE SET <column1> = EXCLUDED.<column1>, <column2> = EXCLUDED.<column2>;
```  
NOTE: ON CONFLICT columns must have UNIQUE constraints.

## Update
```
UPDATE <table name>
SET <column1 name>=<column1 value>, ...
WHERE <condition for row>
```

## SELECT  
```SELECT <comma separated column names or *> FROM <database table>```

### LIMIT or FETCH (take at most x rows)  
NOTE: LIMIT is a Postgres keyword and FETCH is a SQL standard keyword  
```SELECT * FROM <database table> LIMIT <number of rows>```  
or  
```SELECT * FROM <database table> FETCH FIRST <number of rows> ROW ONLY```

### OFFSET (take rows starting at row x)
```SELECT * FROM <database table> OFFSET <number of rows>```

### LIMIT (or FETCH) and OFFSET (take x rows starting at row y)
NOTE: LIMIT is a Postgres keyword and FETCH is a SQL standard keyword  
```SELECT * FROM <database table> LIMIT <number of rows> OFFSET <number of rows>```  
or  
```SELECT * FROM <database table> FETCH FIRST <number of rows> ROW ONLY OFFSET <number of rows>```  

### WHERE  
```SELECT * FROM <database table> WHERE <condition>```  
e.g. ```SELECT * FROM person WHERE first_name = 'Test'```

### WHERE with AND/OR Operators  
```SELECT * FROM <database table> WHERE <condition> AND <condition> OR <condition>...```  
also with order of operations  
```SELECT * FROM <database table> WHERE <condition> AND (<condition> OR <condition>)...```  

### WHERE with IN Operator  
```SELECT * FROM <database table> WHERE <column> IN (<comma separated options>)```  
e.g. ```SELECT * FROM person WHERE country_of_origin IN ('Canada', 'United States', 'Ukraine')```

### WHERE with BETWEEN Operator  
```SELECT * FROM <database table> WHERE <column> BETWEEN <type> <start condition> AND <end condition>```  
e.g. ```SELECT * FROM person WHERE date_of_birth BETWEEN DATE '2022-01-01' AND '2022-12-31'```

### WHERE with LIKE Operator  
NOTE: % is a wildcard  
```SELECT * FROM <database table> WHERE <column> LIKE <content to compare>```  
e.g. ```SELECT * FROM person WHERE email LIKE '%.com'```

### WHERE with ILIKE Operator  
NOTE: Same as LIKE but ignores case  
```SELECT * FROM <database table> WHERE <column> LIKE <content to compare>```  
e.g. ```SELECT * FROM person WHERE email ILIKE '%.COM'```

### WHERE with LIKE and _ Operator  
NOTE: _ is a character placeholder  
```SELECT * FROM <database table> WHERE <column> LIKE <content to compare>```  
e.g. ```SELECT * FROM person WHERE email LIKE '%.___'``` Hint: Any 3 character domain ending

## Delete Row  
```DELETE FROM <table name> WHERE <condition for row (e.g. id = 12>```

## Group By Column  
```SELECT <columns> FROM <table name> GROUP BY <column to group by>```  
e.g. ```SELECT email, count(*) FROM person GROUP BY email```

## Group By Column with Filter  
```SELECT <columns> FROM <table name> GROUP BY <column to group by> HAVING <column condition>```  
e.g. ```SELECT email, count(*) FROM person GROUP BY email HAVING COUNT(*) > 1```

# Operators

```=```, ```>```, ```<```, ```>=```, ```<=```, ```<>```

# Sequences

## Reset Sequence  
```ALTER SEQUENCE <sequence name> RESTART WITH <new value>```

# Schemas

## List Schemas  
```SELECT schema_name FROM information_schema.schemata```

## Switch Schemas  
```SET search_path TO <schema name>```

## Delete Schema  
```DROP SCHEMA <schema name> CASCADE```

# Performance

## Get Query Execution Plan  
```EXPLAIN <query>```

## Get Query Execution Plan and Performance Test  
```EXPLAIN ANALYZE <query>```