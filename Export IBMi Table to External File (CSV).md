#ibmi
Large CSVs from an SQL query require a special export procedure. Downloading via ACS Run SQL Scripts will not work.

Create table from query:
```
create table yourlib/yourfile as 
(  
---- your query ----
) with data;
```

Copy to IFS file. Recommend using an existing shared IFS directory.   
Windows share `\\trprod\acom\DMOHLER` 
IBMi path `/acom/dmohler`

```
CPYTOIMPF FROMFILE(yourlib/yourfile ) TOSTMF('/outputfile.csv') STMFCODPAG(*PCASCII) RCDDLM(*CRLF)
```