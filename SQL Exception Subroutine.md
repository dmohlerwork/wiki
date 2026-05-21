#ibmi , #tirerack , #rpgle , #sql
This is a subroutine I created and use in my SQL RPG programs. It provides a way to handle errors and troubleshoot SQL easier. It uses SQL Get Diagnostics, SQLCODE, and other features of embedded SQL to send a message to QSYSOPR with the error when there is a runtime exception. All the examples in this presentation use it. Unfortunately, I don’t have a way to create a message that can handle a reply. It does use separate messages for QA and Live so they can be distinguished. It would be great if IBM would create an equivalent for SQL like what exists for RPG error handling. It also does not log the SQL statement that sent it, due to limitations on message size.

Setup

Code block:
// SQL Exception Variables
Dcl-S SQLErrorStatement   Char(300);
Dcl-S SQLErrorMessage     Char(512);
Dcl-S SQLErrorLength      Packed(3:0); 
Dcl-S messageID           Char(7);
