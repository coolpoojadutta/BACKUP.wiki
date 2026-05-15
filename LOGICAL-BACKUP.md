#EXPDP SIDE

1. Create Physical Directory
Make a real folder on your computer where Oracle can place backup files.
On Linux/Unix: mkdir -p /u02/dpump
Give Oracle user permission: chmod 755 /u02/dpump
Change ownership to Oracle: chown oracle:oinstall /u02/dpump
This is like creating a storage room for your suitcase.

<img width="817" height="241" alt="image" src="https://github.com/user-attachments/assets/c76e8649-0ef5-4154-83cf-0245ab17128f" />


2. Create Logical Directory in Oracle 
Tell Oracle about the folder using a logical name.
Connect as SYSTEM user in SQL*Plus
Run: CREATE OR REPLACE DIRECTORY dpump_dir AS '/u02/dpump';
Grant access: GRANT READ, WRITE ON DIRECTORY dpump_dir TO system;
This is like giving Oracle a map to find your storage room

<img width="782" height="577" alt="image" src="https://github.com/user-attachments/assets/50c4fae1-6114-43a5-97a5-ac5ffbf8009f" />


3. Query All Schemas

<img width="512" height="832" alt="image" src="https://github.com/user-attachments/assets/7494570e-45df-4459-9bc3-5532902c1339" />


4. Run Export Command :
Use Data Pump to pack database objects into a dump file.
Example: expdp system/password SCHEMAS=HR DIRECTORY=dpump_dir DUMPFILE=hr_schema.dmp LOGFILE=hr_schema.log
SCHEMAS=HR means you’re exporting the HR schema
DUMPFILE is the suitcase file
LOGFILE records what happened during export

<img width="1352" height="810" alt="image" src="https://github.com/user-attachments/assets/a9ddb2e5-ff50-4c5a-aa4f-a7167359e2b6" />

5. Verify Export :
Confirm that the dump file and log file were created correctly.
Check /u02/dpump for hr_schema.dmp

<img width="657" height="102" alt="image" src="https://github.com/user-attachments/assets/19e3fbcd-1bf7-436f-ba5b-8fb92ec38498" />



#IMPDP SIDE
1. Create Physical Directory (OS-level Root)
2. Create Logical Directory in Oracle and Grant 

3. Ensure Dump File Exists
Check that the dump file from export (hr_schema.dmp) is in /u02/expdp:
ls -l /u02/expdp/hr_schema.dmp
Layman’s explanation: This is like checking that your suitcase is actually in the storage room before you try to unpack it.

<img width="747" height="57" alt="image" src="https://github.com/user-attachments/assets/1156f557-d7c7-4d54-b3f6-9ac1a65311d4" />


4. Run IMPDP (Import)
impdp system/oracle DIRECTORY=DPUMP SCHEMAS=HR DUMPFILE=hr_schema.dmp LOGFILE=hr_schema_imp.log
DIRECTORY=DPUMP → tells Oracle where the suitcase is.
SCHEMAS=HR → says “unpack the HR schema.”
DUMPFILE=hr_schema.dmp → the suitcase file.
LOGFILE=hr_schema_imp.log → the unpacking checklist.
Layman’s explanation: This is like opening your suitcase in the new house and putting everything back where it belongs.

<img width="1392" height="926" alt="image" src="https://github.com/user-attachments/assets/ff94f986-906d-4d90-b75f-43c7f382b4cb" />
<img width="1342" height="867" alt="image" src="https://github.com/user-attachments/assets/58b36284-4039-43b2-bac2-e6ec2595fd89" />

5. Verify Import
Check the log file: cat /u02/expdp/hr_schema_imp.log
Look for “successfully completed.”

<img width="977" height="771" alt="image" src="https://github.com/user-attachments/assets/f2c3d5e2-9cee-4e40-915a-f267167bed62" />



