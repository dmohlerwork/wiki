#ibmi , #rdi, #tire_rack

# IBM I Search
This is the most reliable search method that I have found.  
In RDI, navigate to "Search" -> "IBM i...".  
Enter text to be found in "Search string:" field.  
Change "Connection:" to be `trdev.tirerack.com`.  

In the Target section:  
Change "Library:" field to be `*ALL`. If the specific library is known, that can be used instead to speed up the search. `*LIBL` does not work correctly for me.    
Change "File:" to be one particular kind. Common options: `QRPGLESRC`, `QDDSSRC`, `QCLSRC`, `QCLLESRC`. Searching `*` for file type does not work correctly for me.   
Change "Member filter" to be `*`.    
"Columns" should have "All columns" selected.  
Press Search.  
Search will take a while to complete depending on how many libraries/files are included.

