#ibmi , #sql

Create or replace is often the right approach to table creation if done programmatically. IBMi documentation: [CREATE TABLE](https://www.ibm.com/docs/en/i/7.6.0?topic=statements-create-table)

Create table using select:
CREATE (OR REPLACE) TABLE <optional library>.<new table name>
AS
(
    Select * 
    From
    <optional library>.<source table name>
) DEFINITION ONLY/WITH DATA/WITH NO DATA;

Create table using column definitions:
CREATE TABLE <library>.<table name> 
(
<column name> <SQL Data Type> (NOT NULL),
<column name> <SQL Data Type> (NOT NULL),
(PRIMARY KEY(<column name>))     
);

For data types see [IBMi SQL Data Types].

# IBM i
Note that this creates a SQL table. A DDS file requires compilation and cannot use the SQL data types.