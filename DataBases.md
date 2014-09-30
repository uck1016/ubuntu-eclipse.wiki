MySQL:
Installation : sudo apt-get install msql-server (it will automatically install mysql=client)
Enter "mysql -u root -p" at command prompt to login as root (enter the password used for installation)
Although Oracle is more SQL compliant, MySQL is widely known and used as it is open source..
Types of languages comprising databases:
- DCL-Data control language
- DDL-Data Definition language
- DML-Data Manipulation language
- SQL-Data Querying language
DCL is mainly used to privilege database administrators:
Commands such as CREAT "USERNAME" IDENTIFIED by "PASSWORD"; GRANT "Privilages" TO "USERNAME", REVOKE " Privilages" comprise DCL.
DDL comprises commands such as CREATE, ALTER, DESCRIBE, DROP and TRUNCATE
DML comprises commands such as INSERT, UPDATE and DELETE
SQL is used to query databases for certain information based on specific requirements which are scripted using keywords such as GROUP BY, HAVING, AGGREGATE Functions, JOINS and etc.
SET operations UNION, INTERSECTION, MINUS do remove redundant tuples.
AGGREGATE functions do not include NULL values while computing. COUNT(*) includes NULL values.
NULL values do not participate in comparisons, neither or included in an index.
Phases in DataBase Conceptual Design:
Identify Entity types-->Identify relationships between them-->Draw an ERD w/o attributes--> Identify cardinalities-->Assign attributes to entities and relationships-->select EID's and RID's.
A weak entity is one whose existence is purely dependent on the strong entity which it is related to.
A weak entity is always identified by an identifying entity. Ex: Dependent is identified by the dependent name, who is a dependent of an Employee.
Simple rules on SQL queries:
Group BY, when an aggregation is present in SELECT, then all the non-aggregate attributes must be present in group-by.
Having: Selection criteria on aggregates, group by clause must be present.
   
 


 