#ibmi

Start Journal Physical File (STRJRNPF) command can be used to start journalling for a physical file/SQL table. This is mostly useful for creating SQL tables, because these are often not journalled by default.

Resources: [Start Journal Physical File (STRJRNPF)](https://www.ibm.com/docs/en/i/7.6.0?topic=ssw_ibm_i_76/cl/strjrnpf.html)

Start journalling file with storing record after the change and omit open and close operations:
`STRJRNPF FILE(MYLIB/MYTABLE) JRN(MYLIB/MYJRN) IMAGES(*AFTER) OMTJRNE(*OPNCLO)`
