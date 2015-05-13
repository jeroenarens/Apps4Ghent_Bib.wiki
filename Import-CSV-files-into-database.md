1. Get database_library_final.zip from the source files provided.

2. Install PostgreSQL (version at least 9.3) and create database . For simplicity you can use database and username as 'postgres'.

3. Before the import you have to edit 'fullimport.csv'. At the beginning, under the section 'Paths to CSV files' you have to provide ABSOULTE paths to files.

4. After editing you run command:
    psql -d postgres -U postgres -f fullimport.sql

You will be prompted for password for 'postgres' user. It will take about 15 minutes to complete.