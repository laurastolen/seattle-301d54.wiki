# SQL
* Structured Query Language or SQL allows users to search and manipulate 
relational databases
* there are many SQL databases such as Postgres, Oracle, SQLite, etc, all of which support the same SQL language, though their implementation and features may differ
### What's a relational database?
* a relational database is a collection of related tables (schemas), each of which has a fixed number of columns and unlimited rows
* learning to manipulate these databases allows us to answer complex questions about the data they contain
### Queries
* queries are another name for _SELECT_ statements, which are statements that declare what data we're trying to retrieve from the database. In a select, we say what we want, where to find it, and how/if to transform it prior to returning it.
* convention is to write keywords in all caps
* basic queries indicate which columns you want, and from which table: `SELECT columnA, columnB FROM myTable`
* we can add a filter or constraint by adding a WHERE clause.
    * WHERE clauses can also contain logical operators for increased complexity, as well as the operators 
        * BETWEEN...AND...
        * NOT BETWEEN...AND...
        * IN...
        * NOT IN...
    * if the columns contain text, there are many text-specific operators. Examples include LIKE (case insensitive exact string comparison), NOT LIKE (case insensitive exact string INequality), % (use in a string to match zero or more characters), and others
* note that all strings must be in quotes to differentiate them from SQL keywords 
### filtering and sorting results
* the DISTINCT keyword allows us to discard rows that have a duplicate column value
* to sort results by a certain column, in ascending or descending order, use the ORDER BY clause with the column name, then ACS or DESC
* we can add the LIMIT or OFFSET clauses as well, which will limit the results to a specified subset
### inserting rows
* the _database schema_ describes the structure of the table and the data types contained in each column (eg integer, string, etc)
* to insert data, use the INSERT statement, declaring which table to write into, the columns to fill and at least one row of data
### updating rows
* data is updated via the UPDATE statement (be sure to match data type according to the schema)
* be careful! people make mistakes when writing update statements
    * you can write the constraint and test it in a SELECT first, to make sure it works as intended
* Example: `UPDATE tableName SET columnName = "whatever", otherColumn = "anotherThing" WHERE id = 5;`
### deleting rows
* use the DELETE FROM statement, and the WHERE clause
* without a WHERE, you'd remove everything from the table :(
    * be extra careful with DELETE
### creating tables
* we need to create a new table when we have new entities and relationships to keep track of
* use the CREATE TABLE statement (+ optional IF NOT EXISTS)
* we also have to declare the schema, that is, what each column name is and what data type it'll contain
    * there are many additional constraints that we can include to limit what can go in each column or specific more info about the column
### altering tables
* use ALTER TABLE to add/remove columns or change table constraints
* add columns: ALTER TABLE table_name ADD column_name _datatype_ DEFAULT default_value;
* remove columns: ALTER TABLE table_name DROP column_name
* rename table: ALTER TABLE table_name RENAME TO new_name
### dropping tables
* using DROP TABLE statement _removes an entire table and it's metadata_, if you're really sure you want to do that. Removes the table schema from the DB entirely
    * compare to DELETE which does not do so