#rdi , #ibmi

If RDi freezes when opening try these steps. Recommend that user close members before closing RDi (especially when changing passwords) and not have RDi open when changing password.

# Check Profiles are Enabled
Check if TRDev and TRProd profiles are enabled for the user. Use `WRKUSRPRF <username>`. 

# Can’t Connect to IBM Server After Password Change
Error message may display a message like “array index out of range” upon opening RDi or first accessing the connection.

https://www.ibm.com/support/pages/apar/SE79991

Solution:  
Open RDi preferences (Window -> Preferences)  
Navigate to Remote Systems -> Passwords.  
Clear all passwords related to the connection having issues.  
Close all windows and members. Restart RDi.  
Enter the new password. Select the option to save the password.   
Test the connection by expanding Library List or User Libraries.

# Clear Cache
Try opening RDi with `-clean` option.
If user had files open when closing program, try clearing the cache.  
Source: https://www.ibm.com/support/pages/apar/SE77334  
Close RDi  
Backup and delete cache located at:  
`<your-workspace-path>\RemoteSystemsTempFiles\<your-hostname>\QSY
S.LIB\<your-lib>.LIB\<your-file>.FILE`

Default workspace path is:
`C:\Users\<username>\IBM\rationalsdp\workspace`

When RDI is restarted, respond with selecting Close to the dialog prompt for "File Not Accessible".

# Open Offline
Open this file. Connection information will vary.

`<your-workspace-path>.metadata\.plugins\org.eclipse.rse.core\profiles\PRF.47rptherrp10_0\H.mbimint_127\node.properties`

Change “03-attr.offline=false” to true.  
Open RDi and close any open member. Do not connect when prompted.  
Close RDi. Change “03-attr.offline=true” back to false. Alternatively, uncheck Offline option in RDi.  
Open RDi. Confirm that connections work. Enter new password if prompted.

# Reset Password
This should only be used as a last resort.  

Change the user’s password to the previous password.  
Open RDi and close the open member.  
Close RDi.
Change the password to the new user's password on 5250 session.  
Open RDi and enter new password when prompted.  

