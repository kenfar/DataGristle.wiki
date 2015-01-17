## Usage Scenarios:
   * Changed data capture - rather than rely on triggers, change dates, or messaging this utility allows one to compare the before and after file or exported-table records and identify exactly what is new, deleted, changed and the same.  And there's no risk of any changes being missed due to incorrect date updating logic, non-logged transactions, etc.
   * Accurate CSV diffing - rather than use the inaccurate diff utility, one can very accurately identify exactly what is different between two csv files for a variety of reasons: for finding missing data, regression testing, etc.
   * Versioning data getting loaded into a data warehouse - this tool can perform the changed data capture and split all change types (insert, delete, change, same) into separate files for different load options.  It can ignore columns (such as ids and last-loaded timestamps), and it can perform post-delta transformations (such as increment an id column, add a delete flag and add from and to timestamps).

## Alternatives:
   * One could use the unix diff utility - if you can tolerate inaccuracies caused by inability to parse csvs, inability to distinguish a new record from a changed record, inability to ignore columns, and lack of post-comparisons transformations.
   * Custom SQL - can accurately and quickly do the job, but it requires all data to be loaded into a database, and a lot of custom and error-prone SQL written for each set of tables to be compared.
   * ETL tool - large ETL tools can also perform this kind of delta comparison.  However, they tend to be costly, bulky, and a lot to learn for just one simple function.
