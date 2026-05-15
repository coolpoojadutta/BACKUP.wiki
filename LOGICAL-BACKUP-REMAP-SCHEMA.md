1: Check What Tables Are in the Schema
SELECT table_name FROM dba_tables WHERE owner='HR';
Layman’s explanation: This is like asking Oracle: “Show me all the suitcases (tables) that belong to HR.” You’ll get a list such as EMPLOYEES, DEPARTMENTS, JOBS, etc.

2: Check the Structure of a Specific Table. Example: EMPLOYEES table
sql> DESC HR.EMPLOYEES;
Layman’s explanation: This shows the columns (like name, job_id, salary) and their data types. It’s like looking at the packing list of what’s inside the suitcase.

3: Check the Contents of the Table
sql> SELECT * FROM HR.EMPLOYEES FETCH FIRST 10 ROWS ONLY;
Layman’s explanation:  This shows sample rows of data. It’s like opening the suitcase and peeking at the first few items inside.

<img width="752" height="867" alt="image" src="https://github.com/user-attachments/assets/f22a3109-18ba-40eb-8560-4d4140f9f981" />


4: Run IMPDP with REMAP_SCHEMA
Now import HR’s schema into POOJA:
impdp system/oracle DIRECTORY=DPUMP DUMPFILE=hr_schema.dmp LOGFILE=hr_schema_remap_schema.log REMAP_SCHEMA=HR:POOJA
DIRECTORY=DPUMP → where the suitcase is stored.
DUMPFILE=hr_schema.dmp → the suitcase file.
REMAP_SCHEMA=HR:POOJA → tells Oracle: “Unpack everything from HR’s suitcase into POOJA’s suitcase.”
LOGFILE → checklist of what happened.
👉 In plain words: You’re unpacking HR’s suitcase into POOJA’s suitcase, so all tables, constraints, indexes, triggers, etc. are recreated under POOJA without name conflicts.

<img width="967" height="815" alt="image" src="https://github.com/user-attachments/assets/e5444480-a6b8-491e-8b64-65ea193d8bfe" />


5. 5: Verify Import
Check tables under POOJA:
sql> SELECT table_name FROM dba_tables WHERE owner='POOJA';
👉 You should now see EMPLOYEES, DEPARTMENTS, JOBS, etc. under POOJA.
Check data:
sql> SELECT * FROM POOJA.EMPLOYEES FETCH FIRST 5 ROWS ONLY;
👉 Confirms the data was imported correctly.


<img width="832" height="862" alt="image" src="https://github.com/user-attachments/assets/8637ce8c-f023-4c5d-82ef-feacc9e2d96b" />

