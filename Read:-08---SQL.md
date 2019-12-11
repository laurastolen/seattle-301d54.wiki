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