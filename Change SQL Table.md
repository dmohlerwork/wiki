#ibmi , #sql
An ALTER TABLE statement is used to change the definition of an SQL table. Most common uses are to add columns, change columns, and drop columns but it can change many properties of a table.
IBMi documentation: [ALTER TABLE ](https://www.ibm.com/docs/en/i/7.6.0?topic=statements-alter-table)


# Add Row Change Timestamp
Updated whenever the row is changed.  
```
ALTER TABLE <library name>.<table name>
    ADD COLUMN LASTUPDATED TIMESTAMP
        GENERATED ALWAYS
        FOR EACH ROW ON UPDATE AS ROW CHANGE TIMESTAMP
        NOT NULL;
```


