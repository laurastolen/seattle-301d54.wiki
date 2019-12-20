# Database Normalization
* it's a process of organizing a database into tables and column, so that each table is about a specific topic
    * idea is to reduce duplicate data and reduce problems that arise from duplicates
* to achieve this goal, we apply several established rules, during which new tables are formed and data moves from 'unruly to optimized'
## Reasons For Normalization
1. minimize duplicates data
2. minimize issues that arise from modifying data of which there are duplicates
3. simply queries
## Data Duplication and Modification Anomalies
* data that is duplicated (repeated across rows) increases storage, decreases performance, and is difficult to maintain when changes occur
### types of anomalies
1. insert anomaly: at times, we don't have all the information required to create a row, however we still have data that we want to record
2. update anomaly: when some data changes and needs to be changed across all rows where it's used, this can result in human errors that cause inconsistencies
3. deletion anomaly: deleting a row can result in removal of facts with implications beyond just that row's information
## Search and Sort Issues
* normalized data is easier to query
## Definition of Normalization
* there are three common forms of database normalization: first, second and third _normal form_ (aka 1NF, 2NF, 3NF)
* data must be normalized _in order_ through each form
* 1NF: data 'is stored in relational tables with each column containing atomic values. No repeating groups of columns'
* 2NF: 'the table is in first normal form and all the columns depend on the table's primary key'
* 3NF: 'the table is in second normal form and all of its columns are not transitively dependent on the primary key'

Attribution: 'Database Normalization (Explained in Simple English)', https://www.essentialsql.com/get-ready-to-learn-sql-database-normalization-explained-in-simple-english/