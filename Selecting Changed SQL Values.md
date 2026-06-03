#ibmi , #sql

FINAL TABLE is a type of subquery that can be used to retrieve data as it exists right after being applied. It can only be used with data change statements INSERT, UPDATE, and DELETE. The data modification query is done as a subquery of the FINAL TABLE. OLD TABLE operates similarly to FINAL TABLE but returns the state before the data modification occured.
In practice I have found the performance is poor and an [Atomic Query] is often a better option.
Resources: [TECH TIP: Using FINAL TABLE to Understand and Audit Data Change Statements](https://mcpressonline.com/programming/sql/tech-tip-using-final-table-to-understand-and-audit-data-change-statements), [Selecting updated values](https://www.ibm.com/docs/en/i/7.6.0?topic=statement-selecting-updated-values)

Examples:
SELECT EMPNO, SALARY
  FROM OLD TABLE (UPDATE EMPLOYEE 
                         SET SALARY = SALARY * 1.05 
                         WHERE EMPNO = '000280');

SELECT EMPNO, WORKDEPT, OLD_SALARY, SALARY AS NEW_SALARY
  FROM FINAL TABLE (UPDATE EMPLOYEE 
                         INCLUDE (OLD_SALARY DECIMAL(9,2)) 
                         SET SALARY = SALARY * 1.05, OLD_SALARY = SALARY
                         WHERE WORKDEPT = 'E21');                         

SELECT MAX(<column name>) AS MAX
FROM FINAL TABLE 
(
<INSERT STATEMENT>
);                         

See deleted values:
SELECT *
  FROM OLD TABLE (DELETE FROM EMPLOYEE
                          WHERE EMPNO = '000200'));

 See deleted values with delete timestamp:
 SELECT DELETE_TS, EMPNO, WORKDEPT, LASTNAME, FIRSTNME
  FROM OLD TABLE (DELETE FROM EMPLOYEE
                         INCLUDE (DELETE_TS TIMESTAMP) 
                         SET DELETE_TS = CURRENT TIMESTAMP
                         WHERE EMPNO = '000280');                         