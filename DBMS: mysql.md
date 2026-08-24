# What is data?

- Data is raw facts or values that have no meaning by themselves.
- Data is unprocessed and unorganized.
- examples:
  - 85
  - A

# What is information?

- Information is processed and organized data that has meaning and is useful.
- Information helps us understand, decide and take action.
- Examples:
  - Student Rahul scored 85 marks.
  - His grade is A.

# What is database?

- A database is a collection of related data that is stored in an organized way so that it can be easily accessed, updates, and managed.

# DBMS

- A database management system is software that helps us store, organize and use data easily.
- Data means information
- The stored data is called a data base
- The programs used to access and manage this data together from a dbms
- Eg: my sql, oracle sql server, MS Access are dbms software

## why use dbms?

- to store data safely
- to retrieve data quickly and easily
- to make data handling convenient and efficient.

## history of DBMS

- Before 1960, data was stored is file base systems.
- File systems causes data redundancy, inconsistancy
  > [!WARNING](rest search google)

## (Search google) : functions of dbms

- data storage
- data retrieval
- data update
- security
- backup and recovery
- integrity

## why do we need database?

- Before dbms data was stored in files
  (Search google for following points)
- Data redundancy
- Data isolation
- Data inconsistency
- Difficult searching
- No security
- Data integrity
- Atomicity (able to revert back to previous state in case of operation failure)
- Concurrent access anomalies
- Backup and recovery
- Concurrent access

## the purpose of database systems

1. Reduced Data Redundancy
   Data is stored in a centralized location, eliminating unnecessary duplication.
   Example: Customer details are stored in one central database, accessible for all operations.

2. Improved Data Integrity and Consistency
   Changes made in the database are reflected across all related data points.
   Example: If a customer’s address is updated, all orders automatically reflect the new address.

3. Enhanced Security
   DBMS provides role-based access, ensuring only authorized users can view or modify data.
   Example: Only HR staff can access employee salary details.

4. Simplified Data Access
   Query languages like SQL make data retrieval quick and easy.
   Example: A manager can run a simple query to find the total sales for the past month.

5. Support for Data Relationships
   Relational DBMS links data points, making relationships easier to manage.
   Example: Customers and their orders can be linked using a “customer ID.”

6. Concurrency Control
   DBMS allows multiple users to access and modify data simultaneously without conflicts.
   Example: Two employees can update the inventory at the same time without errors.

## applications of DBMS in real life

- Research
- Banking
- Online shopping
- Healthcare
- Education
- social media

## components of dbms

- Hardware
- Software
- Users
- Procedures
- Data
- Data access language

## who a dba?

- a database administrator is the person who controls, manages, and maintains the database.
- Responsibilities:
  - Defining the database schema and storage structure.
  - Managing user accounts and access permissions.
  - Ensuring the data security and privacy.
  - Monitoring and improving database performance.
  - Performing backup and recovery operations.
  - Handling system failures.
- Restrictions:
  - manage system hardware.
  - Setup file systems.
  - Edit applications files
  - Define business rule or policies.
  - Change application workflows.
-

## Users

- Application programmers: Write programs to connect to the database. Create forms , buttons, and reports.
- End users (more on google)
  - naive uses
  - sophisticated users
  - casual users

## Architectures

- 1-Tier architecture:
  - User, application, and database all in one system.
  - Mostly used for learning and testing.
- 2-Tier Architecture:
  - Client Server Architecture.
  - Client <----> Database Server.
  - Application runs on a client side.
- 3-Tier Architecture:
  - Layers:
    1. Presentation Layer (User Interface + Application Client)
    2. Application Layer (Application Server) (for Security)
    3. Database Layer (DBMS)
  - User Interface --> User --> application client --> Application Server --> DBMS

## Views of a Database

- Three level architecture: (Data Abstraction)
  - External View (View Level )
    - What users see
    - Different use see different data.
  - Conceptual view (logical view)
    - data is stored and how it is related.
    - tables, fields, relationships
  - Internal View (Physical level)
    - How data is physically stored.
    - Files, Disk, Indexing

## Data Independence

- Means changes at one level do NOT affect other levels
- Types of Data Independence:
  1.  Physical data independence : Changes in physical storage do not affect logical structure or user views.
  2.  Logical data independence : Changes in logical structure do not affect user views.

## Schema

- A schema is the structure or design of a database. (what tables exist, what columns and rows each table has)
- data types and constraints
- Schema is like a blueprint

## Instance

- An instance is the actual data stored in the database at a particular time.
- It means the current db
- Instance is the like the real data not the structure.

## Data Models

`Popular database models`

1. Hierarchical model:
   - data is stored in a tree like structures.
   - each record has a parent-child relationship.
   - only one parent.
2. Network model
3. Entity relationship model
4. Relational model
5. Object oriented model :
   - data is stored as objects
   -
6. Nosql model:
   - Data stored without fixed tables
   - handles big data and unstructures
   - types: doc, key value column graph
7. graph model:
   - stores data as nodes (entities) and edges (relationships)
   - focuses on connections and relationships.

## Relational Database Management System (rdbms)

- Relational:
  - Means data is related

Properties:

- Cells contains atomic values
- Values in a column are of the same kind
- Each row is unique
- No two tables can have the same name in a relational schema.
- Each column has a unique name
- The sequence of rows is insignificant
- The sequence of columns is insignificant

Column:

- **Domain**: (set of permissible value in particular column) is a set of atomic values.
- **Arity / degree** : (no of columns or attributes of a relation).

Row:

- **Tuple** - each row of Relation/ Table is also called a Tuple.
- **Cardinality** - no of rows/ tuples/ record/ of a relational instance.

Primary Keys:

- Cannot have null values
- Unique value
  Foreign Key:
- link two tables
- use one column (or Domain) of one table in another table

ER Model (Entity Relation Model):

- conceptual model for designing a database.
- represents the logical structure of a database, including entities, their attributes, and relationships between them.
- "Entity" : an object that is stored as data. Eg: Student, Course, or Company.
- attribute : properties that describe an entity Eg: StudentID, CourseName.
- relationship : a connection between entities. Eg: Student enrolls in a course.

Why ER Model is used?

- to plan a db before creating tables
- to understand requirements clearly
- to show data in a simple way

| shape                 | Relationship Representation                                         |
| --------------------- | ------------------------------------------------------------------- |
| Rectangle             | Entites in ER model                                                 |
| Ellipse               | Attributes                                                          |
| Diamond Relationships | Relationship among entities                                         |
| Line                  | Attributes to Entities and Entity set with other relationship types |
| Double Ellipse        | Multi-valued attributes                                             |
| Double Rectangle      | weak entity                                                         |

What is entity?

- An entity is real world object that can be identified uniquely and about which is stored in a database
- Eg:
  - real-world objects, person, car etc
  - concepts
  - ideas
- Type of entities:
  - Strong Entity:
    - exists independently
    - own primary key
    - Can not exist on its own
    - Exists even if other entities are removed
    - normal relationship
  - Weak Entity:
    - cannot exist independently
    - depends on a strong entity
    - does not have its own primary key
    - must have a partial key
    - identifying relationship

Attribute: Characteristics of entity

- Atomic: cant be divided
- Composite attribute : can be divided
- Single valued attribute: only one value
- Multi valued attribute: more than one value
- Derived Attribute: value is calculated from another attribute.
- Key Attribute : uniquely identifies an entity represented by an oval with an underline (can be multiple but there can only be one primary key)
- Stored Attribute: stored directly in the db. used to derive other attribute
- Complex Attribute : nesting of composite and multi value attributes (rarely used in DBMS)

What is Entity set?

- Set of same type of entities.

What is Relationship?

- Shows how two are more entities are connected with each other. (Relationship in er model is shown with diamond diamond)
- `Cardinality`:
  - One to One: one entity is related to only one other entity.
  - One to Many: One entity is related to many other entities.
  - Many to One : Many entity is related to on entity.
  - Many to Many : Many entities are related to many entities.

Degree of Relationship?

- Means the number of entity sets involved in a relationship
  - Unary (Degree = 1)
  - Binary Relationship (Degree = 2) (Most common)
  - Ternary (Degree = 3)
  - N-ary Relationship : when there are n number entities set of entities in a relationship.

Participation : tells whether an entity must be involved in a relationship or not

- Total Participation:
  - Every entity in the set must participate in the relationship
  - Shown with a double line between an entity and relationship
- Partial Participation:
  - some entities may participate in the relationship
  - participation is optional
  - partial Participation is represented with single line.
- Combined Participation : both combined

## Specialization and Generalization

- Specialization:
  - Splitting a big group into smaller groups that share similar features called specialization.
  - It is a top - down approach.
  - Symbol: triangle with ISA text inside
  - focus : differences
  - number of tables
  - purpose
  - process
  - used when
- Generalization:
  - Combining smaller groups that have common traits into a bigger group.
  - It is a Bottom - Up approach.

## Inheritance

- Attribute inheritance: lower level entities automatically get the attributes of higher level entities
  - vehicle is the super class -> attributes: Model, Tyre.
  - car and bus are sub-classes.
  - Relationship inheritance:
  - if a super class participates
- Participation Relationship

# SQL

- SQL stands for structured query language
- lets you access and manipulate databases
- became a standard of the american national standards institute (ansi)
- used to interact with relation database
- Sequel > sql (updated version)
- Number:
  - Big Int
  - Int
  - Small Int
  - Tiny Int
  - Float
- Characters or string
  - Char : fixed length of Non-Unicode characters
  - Varchar : variable length Non-Unicode characters
- Date and Time Data Type:
  - Data: stored the data of date
  - Time
  - DateTime
- Binary:
  - Binary : fixed length binary data.
  - varBinary : variable-length binary data.
  - Image : stores binary data as images
- boolean data type:
  - used to store logical values
  - there is no actual True or False or bool data type.
  - data is stored as int with 1 as True and 0 as False
- Bit:
  _G Signed & Unsigned :
  _ Unsigned (only be used with Int Data Type)
  _ `Syntax TinyInt unsigned` can be used with
  _ Tiny Int
  _ Small Int
  _ Medium Int
  _ Int
  _ Big Int

## Data Definition Language (DDL) :

- Database:
  - create database; create database
  - show database; list created
  - drop database db_name; remove database
- Display tables in a database: show tables;
- Desc (short for describe) prints the table schema: desc table table_name: prints the table columns.
- Alter:
  - to modify the columns names or datatype
  - to add new columns in the existing table.
  - drop column column_name: to remove a column (use with alter to remove column)
  - Rename : `rename to new_table_name` or `rename table old_name to new_name`
- Drop: `drop table table_name` removes the whole table. data can be rolled back
- Truncate `truncate table table_name` : removes the data but keeps the schema data can't be rolled back.
- To comment : `-- comment` or `# comment` or `/* multi line comment */`
- Create foreign key in a table : `foreign key (column name) references Reference_Table(column_name)`. new the data from the reference table can't be deleted that is used as foreign key in the second table.
- To Allow data delete and foreign key value in cascaded in first table `ON DELETE CASCADE` in foreign key Table Definition.
- When foreign key reference is deleted NULL value is added : set `ON DELETE SET NULL` in foreign key Table Definition.
- Constraints :
  - Non null : can't enter NULL value but duplicate values are allowed.
  - Unique : can insert NULL value.
  - Default: `default default_value`.
  - Check: `check (column_name operator value)`.

## Data Manipulation Language (DML) :

- Insert : `insert into table_name(column1 column2 column3) values(1, 'a' , 10)`
- Update : `update table_name set column1 = value1, column2 = value2`
- Delete : `delete from table_name where column=value` : where condition important to avoid deleting the whole table data.

## Data Query Language (DQL) :

- Select : `select column1, column2 from table_name;` : shows data in rows and selected columns in order.
- From : `from table_name` : like from which table_name
- Where : `where column="value"`.

## SQL Operators:

- Arithmetic Operators:
  - Addition: `select 10 + 5;`
  - Subtraction: `select 10 - 5;`
  - Multiplication: `select 10 * 5;`
  - Division: `select 10 / 5;`
  - Modulus (remainder): `select 10 % 5;`
- Relational Operators:
  - = : Equal to
  - != or <> : Not Equal to
  - > : Greater than
  - < : Less than
  - > = : Greater than or Equal to
  - <= : Less than or Equal to
- Logical Operators:
  - And : Both conditions are true
  - Not : Reverses the condition
  - Or : At least one condition must be true
- Special Operators:
  - Between : `Select * from students where age between 18 and 25;`
  - In : `Select * from students where class in ('BCA', 'BBA');`
  - Like : `Select * from students where name like 'A%';`
  - is null : `Select * from students where marks is null;`
  - is not null : `Select * from students where marks is not null;`
  - Exists : `select * from students Where exists (Select * from students where marks.rollno = students.rollno);` : Get common values in Two tables
- Bitwise Operators :
  - & : Bitwise AND
  - | : Bitwise OR
  - ^ : Bitwise XOR
  - ~ : Bitwise NOT
- Assignment Operator `:=` :
  - select : `Select @var := 5+3;` will display output
  - Set : `Set @var := 5+3:` will not display output (use select @var for output)

## Order by Clause:

- Used to sort the result-set by ascending or descending order.
- Use: `select * from table_name order by age (asc | desc);` default : Ascending.
- Order by where: `select * from table_name where course="BCA" order by age;`

# types of operators

- Basic operators
  - Set difference (- Sign )
  - Cartesian product (X sign)
  - Rename
  - Select ()
  - Projection (Л sign)
  - Union (∪ sign)
- Derived operators
  - Join
    - Inner
      - Conditional
      - Equi
      - Natural
    - Outer
  - Intersection (∩ sign)
  - Division

# Indexing:

- Improve the speed of searching data in a database table
- DB uses index structure to quickly locate items (select , where, join become faster)
- DB does not check every row.
- Simple index Query :

```mysql
create index IndexName for tableName(tableColumn);
```

- Unique index Query :

```mysql
create unique index index_name on table_name(column_name);
```

- Multiple Column index:

```mysql
create index index_name on table_name(column_name, column_name2);
```

- show index:

```mysql
show index from table_name;
```

- drop index:

```mysql
drop index index_name on table_name
```

## How MySql executes:

1. Go to index (index_name)
2. Find 'Rahul' quickly (binary search)
3. Get row address (id = 3)
4. Fetch data from table

## types of index:

1. Primary Index:

- automatically created on promary key
- unique + not null

2. Unique Index:

- do duplicate values allowed

3. Normal Index:

- improve search speed
- allows duplicates

4. Composite Index

- index on multiple columns

1. Ordered index:

- entries are stored in sorted order (asc/desc)
- syntax:

```mysql
create index index_name on table_name(column_name asc/desc);
```

3. Primary Index:

- automatically created on primary key
- unique + not null

4. Dense index:

- Every record in the table has an entry in the index
- Dense index = index entry fro each record

5. Sparse index:

- index is created for only some records not all
- sparse index = index entry for few records

6. Clustering Index:

- data in the table is stored in groups (clusters) based on a column
- index that groups similar records together

7. non-clustering index:

- data is not stored in order
- index is stored separately
- it keeps column value + pointer to actual row

8. B-Tree index:

-

9. secondary index:

- An index created on a column that is not used to sort the table
- Secondary index = extra index on non-sorted column

# functional dependency (FD)

- a function dependency describes a relationship between attributes in a table
- one attribute depends on a another attribute
- a functional dependency is said to exist when the value of one attribute uniquely determines the value of another attribute.
- written as : X --> Y (means X uniquely identifies Y)
  - X = Determinant (left side)
  - Y = Dependent (right side)
    this means: if you have the value of X then, you can find the value of Y. If two rows have the save value of X, then they must have the same value of Y.

- valid function dependency and invalid functional dependencies

  > [!WARNING] (rest search google)

## Types of function dependency:

1. Trivial functional dependency: when the dependent is a subset of the determinant: Eg: {Roll, Name} --> class
2. Non-Trivial functional dependency : when the dependent is not a part of the determinant. Formula: X --> Y (no subset)
3. Semi non-trivial functional dependency: this is a middle case between trivial and non trivial dependency (some parts of RHS is present is LHS but dependency is not fully trivial)
4. multivalued function dependency (MFD) : when one attribute determines multiple independent values. Dependent attributes do not depend on each other. Written as : X -->> Y
5. Transitive functional dependency: when one attribute depends on another through a third attribute. Rule: if A --> B and B --> C then A --> C
6. Fully functional dependency: when dependent attribute depends on the entire key; not a part of it. Eg: (StudentID, Subject) --> Marks (marks depend on both studentID and subject)
7. Partial functional dependency: when an non-key attribute depends on only part of a composite key. Eg: (StudentID, Subject ) --> StudentName (StudentName depends only on StudentID, only one at a time)

- benefits of functional dependency:

  > [!WARNING] (rest search google)

## Rules of functional dependency:

1. Reflexive property: (Trivial FD) : Y is a subset of X, then `X --> Y` is always true.
2. Augmentation property: if `X --> Y` is true, then adding the same attribute Z to both sides still keeps it valid
3. transitive property: if `X -> Y` and `Y -> Z` then `X -> Z` is also valid
4. Union property : if X -> Y and X -> Z, then you can combine then as: `X -> YZ`
5. Decomposition property: if `X -> YZ` , then you can split it as: `X -> Y` and `X -> Z`
6. Psueudotransitive property : if `X -> Y` and `YZ -> W`, then `XZ -> W` is valid
7. Composition property: if `X -> Y` and `A -> B`, then: `XA --> YB`

# What is closure

> [!WARNING] (rest search google)

# candidate key:

- is the attribute that can uniquely identify every row in a table
- find it by using closure
- candidate key = all possible choices
- primary key = one chosen key (if picked primary key all other candidate keys become alternate keys)

# Normalisation

- Normalisation is the process of organizing data in a database to:
  - reduce data redundancy (duplicate data)
  - remove insertion, deletion, and update anomalies
  - improve data consistency and integrity

- without normalization:
  - same data is repeated many times
  - updating data becomes difficult
  - data inconsistency occurs

## Anomalies:

- means problems or inconsistencies in a database that happen when data is not properly organized (i.e poor normalization)

- Types of anomalies:
  - Insertion anomaly: when you cannot insert data properly because some other data is missing
  - Update/ Modification Anomaly: updating data in one place requires updating it in multiple rows.
  - Deletion Anomaly: when deleting a record accidentally removes important data. (unintentional loss of data)

## Prime or non-Prime Attribute:

- Prime attribute: attribute belongs to a candidate key, it is prime
- Non-Prime attribute: attribute that is not part of any candidate key

## Types of Normalisation:

1. First Normal Form (1NF)
   - Each field/ column contains atomic (single) values
   - A column should contain values are of same data type
   - Each column should have a unique name
   - Order in which data is saved does not matter

2. Second Normal Form (2NF)
   - Rule 1: table must in 1NF
   - Rule 2: no partial dependency : non key column must depend on the whole key (if composite key)
   - Steps:
     - Identify primary key
     - Check dependency (must be no partial dependency)
     - Problem
     - check again
3. Third Normal Form (3NF)

- Table must already be in 2NF
- No transitive dependency
- If every non-prime attribute:
  - does not depend on another non-prime attribute
  - only depends on the candidate key

4. BCNF

- The table must already be in 3NF
- For ever functional dependency X -> Y

> `Note: superkey is is any combination of attributes (columns) that cam uniquely identify a row in a table`

# Keys

- attribute (or a set of attributes) in a table that is used to identify records uniquely or establish relationships between tables.

