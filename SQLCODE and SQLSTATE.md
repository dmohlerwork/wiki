#ibmi , #rpgle , #sql
SQLCode and SQLSTATE provide similar information, but SQLState is more detailed. SQLCode is more commonly used due to being easier to check. Both have internal standalone variables that are populated after an SQL statement is ran in an SQL RPG program. More information is available at https://www.ibm.com/docs/en/i/7.6.0?topic=codes-sqlcode-sqlstate-concepts 

Listing of SQLStates, SQLState description, and corresponding SQLCodes can be found using this query. Note that multiple SQLStates may correspond to a single SQLCode and vice versa.
`SELECT * FROM QSYS2.SQLSTATE_INFO;`

# SQLState
SQLState is a 5 character string. The format is CCSSS, where CC is the class code and SSS is the subclass code. SQLState is also available as SQLSTT.
SQLState[1:2] = '00' indicates statement successful
SQLState[1:2] >= '03' indicates an error.
SQLState[1:2] = '01' indicates a warning.
SQLState[1:2] = '02' indicates no data.

Complete class codes can be found here https://www.ibm.com/docs/en/i/7.6.0?topic=codes-listing-sqlstate-class 
Complete values for SQLState are listed here https://www.ibm.com/docs/en/i/7.6.0?topic=codes-listing-sqlstate-values

# SQLCode
I have not found a complete listing of SQLCodes and descriptions in DB2 for i. However there a table function that can return a description for many SQLCodes. SQLCode is also available as SQLCod.
`SELECT * FROM TABLE(SYSTOOLS.SQLCODE_INFO(<SQLCODE>));`


SQLCode Classifications
SQLCode < 0 indicates error, execution was not successful.
SQLCode = 100 indicates that operation had no data. For a select query this would mean no rows were returned, for an update query it indicates no rows were changed.
SQLCode > 0 and not 100 indicates a warning, execution was successful.

