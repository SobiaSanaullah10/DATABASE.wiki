#.... NAME..........>>>>>SOBIA...
#....ROLL NO #....>>>>>35...
#...DATABASE ASSIGNMENT... 
# Q.1=    What is DDL?
##  Definition  of DDL.
### DDL stand for data define language .DDL is a standard for commands that define different structures in a database. DDL statement are used to define the database structure or schema .
## EXAMPLE...
### 1=ALTER=(Alter the structure of the database.)
### 2=CREATE=(To create object in the database.)
### 3=DROP=(Delete objects from the database.)
### 4=TRUNCATE=(Removed all records from a table,including all spaces allocated for the records are removed.)
### 5=COMMENT=(Add comment to the data dictionary.)
### 6=RENAME=(Rename an object.)
# Q.2=What is  DML?
## Defination of DML...
###                      DML stand for data manipulation language .DML is afamily of syntax elements similar to a computer programming language used for selecting,inserting,deleting and updating data in a database.Performing read only queries of data is sometime also consider a component of DML.DML statement are used for managing data within schema object.
# EXAMPLE..  
### 1=SELECT=(Retrive data from a database.)
### 2=INSERT=(Insert data into a table.)
### 3=UPDATE=(Update existing data within a table.)
### 4=DELETE=(Delete all the records from a table,the space for the records remain. )
### 5=MERG=UPSERT =(Insert or update.)
### 6=CALL=(Call a PL/SQL or Java subprogram.)
### 7=EXPLAIN=(Explain access path to data.)
### 8=LOCK TABLE=(Control concurrency.)


# Difference between DDL and DML.
### * DDL===DDL is a computer language used to define data structures as its namesake suggest.It first appearance in the CODASYL database model.
###* DML===DML is a family of computer languages.They are used by computer programs and or database, users to manipulate data in a database-that is insert , delete and update data in the database. 
### * DDL===The DDL is used mainly to create -that is to make a new database,table,indes,or stored query. 
### * DML===DML are quite various.They have different functions and capabilities between database vendor. 
### * DDL===DDL is a computer language used specifically to define data structure.   
### * DML===DML is a grouping of computer languages used by computer program to manipulated data in adatabase.
## =======================================
# Difference between char and varcha.?
### *===Char is used to store character string value of fixed length. 
### *===Varchar is used to store variable length alphanumeric data.
### *===Char is maximim no of characters the data type can hold is 255 character. 
### *===Varchar has maximum data type can hold is up to pre-MySQL 5.03::255 characters.In MySQL 5.0.3+::65,535characters shared for the new.
### *=== Char is 50% faster than vachar.  
###*===Varchar  is slower than Char.
### *===Char uses statuc memory allocation .
### *===Varchar uses dynamic memory allocation.
# ============================================================