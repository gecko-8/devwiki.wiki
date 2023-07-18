[Up](https://github.com/gecko-8/devwiki/wiki/SQL)

# Database

## Create  
```CREATE DATABASE <database name>;```

## Delete  
```DROP DATABASE <database name>;```  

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
```DROP TABLE <table name>;```

# Rows

## Insert  
```
INSERT INTO <table name> (
 <column 1 name>,
 <column 2 name>,
 ...)
VALUES (<column 1 value>, <column 2 value>, ...);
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

### GROUP BY



# Operators

```=```, ```>```, ```<```, ```>=```, ```<=```, ```<>```

 


