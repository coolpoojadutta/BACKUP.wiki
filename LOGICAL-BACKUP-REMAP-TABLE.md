IMPDP with EXCLUDE=CONSTRAINT so we can successfully import the HR.EMPLOYEES table into a new table called POOJA_EMPLOYEES without hitting the constraint name conflict.

1: Check What Tables Exist 
sql> SELECT table_name FROM dba_tables WHERE owner='HR';
This shows all tables in the HR schema (EMPLOYEES, DEPARTMENTS, JOBS, etc.).

2: Check Structure of EMPLOYEES
sql> DESC HR.EMPLOYEES;
This shows the columns (EMPLOYEE_ID, FIRST_NAME, LAST_NAME, etc.) and their data types. Think of it as the packing list of the suitcase.

3. Step 3: Check the Data
sql> SELECT * FROM HR.EMPLOYEES FETCH FIRST 5 ROWS ONLY;
This shows a few rows of data inside the table.

<img width="977" height="892" alt="image" src="https://github.com/user-attachments/assets/4a3631f1-6d6d-4356-acb1-3fe6df24cbe5" />



4: Run IMPDP with EXCLUDE=CONSTRAINT
Now import the table into a new name, skipping constraints:

impdp system/oracle DIRECTORY=DPUMP DUMPFILE=hr_schema.dmp LOGFILE=hr_schema_remap.log TABLES=HR.EMPLOYEES REMAP_TABLE=HR.EMPLOYEES:POOJA_EMPLOYEES EXCLUDE=CONSTRAINT

DIRECTORY=DPUMP → where the suitcase is stored.
DUMPFILE=hr_schema.dmp → the suitcase file.
TABLES=HR.EMPLOYEES → which suitcase to unpack.
REMAP_TABLE=HR.EMPLOYEES:POOJA_EMPLOYEES → unpack into a new suitcase called POOJA_EMPLOYEES.
EXCLUDE=CONSTRAINT → skip constraints so Oracle doesn’t try to reuse names that already exist.

👉 In plain words: You’re unpacking the EMPLOYEES suitcase into a new suitcase called POOJA_EMPLOYEES, but you’re leaving out the labels (constraints) to avoid conflicts.


<img width="1907" height="692" alt="image" src="https://github.com/user-attachments/assets/455727dc-51a8-4651-9784-8f1cd7c1de11" />



5: Verify Import
sql> SELECT table_name FROM dba_tables WHERE owner='HR';
You should now see POOJA_EMPLOYEES.

Check data:
sql> SELECT * FROM HR.POOJA_EMPLOYEES FETCH FIRST 5 ROWS ONLY;
👉 This confirms the new suitcase exists and has the same items as the original.

<img width="1307" height="672" alt="image" src="https://github.com/user-attachments/assets/8833932f-b3a7-421e-bea9-09c93950a7bd" />


