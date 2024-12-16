# Introduction
**dbForge Data Generator** is a powerful tool for populating SQL databases with large volumes of test data. It is designed to help developers and database administrators simulate a real-world environment for testing and analysis purposes. This tool is known for its ease of use and ability to generate realistic data sets quickly and efficiently. 

- [System Requirements](#system-requirements)
- [Installation](#installation)
- [Data Constraints](#data-constraints)
- [Using the Tool](#using-the-tool)
- [Limitations](#limitations)

# System Requirements
* Operating System: Windows 7 or later.
* Database Compatibility: Microsoft SQL Server Management Studio (SSMS) 2012 or higher.

# Installation
1. Visit [Devart's website](https://www.devart.com/dbforge/sql/data-generator/) to download the dbForge Data Generator tool.
> Note: Signing up is required to download the trial version.
2. The tool offers a 30-day free trial, allowing users to explore its features fully.
> Note: Post-trial, a license purchase is necessary for continued use.

# Data Constraints
Before using dbForge Data Generator, it's necessary to add data constraints within the tables.
Constraints within a database table ensure that the data adheres to specific rules, making the generated data more realistic.
For example, in the 'Individual' table, it is necessary to ensure that 'yearOfDeath' is always after 'yearOfBirth'. Such constraints help in maintaining logical consistency in database.

# Using the Tool
1. Launch dbForge Data Generator
2. Click on 'New Data Generation'.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/a03828bc-ec49-4191-b555-b2b7ae26dc5b)

3. Choose 'Connection' and select 'Manage'.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/b35d451d-3010-44cf-933d-0d3de530b5a4)

4. Click 'New' to enter server name and login credentials. Select the 'dash-project' database and click 'Connect'.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/7ab34860-c151-47fc-9b54-7a2496138209)

5. After connecting, click 'Next' and configure the data generation properties, like the number of rows (e.g., 1000) and data types. Click 'Open' to begin data generation.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/f61f78c1-a6ee-4a2d-9fca-b49386482178)
> Note:  Ensure 'Truncate data from table before generation' is set and 'Null values' are not set for this project. 

6. Once the configuration is complete, the dialogue shows the database tables loaded on the left side of the interface. Tables marked with a tick indicate those selected for data generation. The bottom dialog box displays a preview of the data that will be inserted into the database.
The right-side dialog shows the properties of each selected table, allowing you to review and make any final adjustments before proceeding.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/31ec2caf-1f19-4dd7-b3c6-792292fddbdf)

7. To insert particular values into a specific column (e.g., the 'state' column in the 'HousingApplication' table), first select the 'state' column from the list on the left side of the interface. Upon selection, the properties for that column will be displayed on the right side.
In this case, the generator type selected is a 'Weighted List'. This is chosen because it allows for emphasizing certain values more than others by assigning different weights. This feature is particularly useful when certain states need to be represented more frequently.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/894da213-07e1-4c9c-a8c5-ecd389fe2211)

8. For other columns, such as 'id' and 'postalCode', different generator types are used.
The 'id' column typically uses an 'ID' generator, which sequentially generates unique identifiers.
The 'postalCode' column utilizes a built-in generator type named 'CA Post Code'. This generator comes with pre-loaded values corresponding to different provinces, which can be accessed and selected from the generator type dropdown menu. This feature is useful for ensuring realistic and geographically accurate data for the 'postalCode' column.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/b9e407d3-e7ef-4b3c-b583-cb2dfb68081a)

9. dbForge Data Generator supports a variety of generator types for each column.
Users can explore these options via the dropdown menu, selecting the one that best suits their data generation needs.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/5499cf05-953a-45b8-aef3-b640fc8a1330)

10. After configuring the generator for each column and table, it's important to check the preview of the data in the dialog at the bottom of the interface.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/ea0d3830-5d6c-44c7-9850-c6b47f67c23c)
> Note: This step ensures that the data is correctly configured and looks as expected before inserting it into the database.

11. To start the data insertion process, click the green arrow icon.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/f744efee-a3d2-43c1-ae30-316ace4d5b8e)

12. Choose the option 'execute the data population script against the database' and click 'Next'.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/ba364e5c-b061-43c2-8c66-03dd12eae95e)

13. The next screen presents options like backing up the database and disabling foreign keys if required.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/e607a59c-9d71-4bf4-9fce-d4df2dcf8347)
> Note: For this project, no changes are needed, so simply click 'Next'.

14. No additional scripts are needed, proceed by clicking 'Next'.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/d87382be-17c2-4cfb-a652-fbe7264e4d3c)

15. Here a summary is shown where data population and warnings can be reviewed. A warning may appear regarding the lack of database backup and the truncation of data. 
In this case, as the old data is not needed and overwriting is not an option, proceed by clicking 'Generate'.
The software will then populate the database with the configured data.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/d6053cb8-94dc-4439-ab70-7ad0536368a0)

# Limitations
It's important to acknowledge certain limitations of the tool. One significant limitation is its handling of cross-table constraints, particularly when these constraints involve complex relationships between different tables.dbForge Data Generator may struggle with constraints that require coordination between two different tables.
For example, suppose there's a need to align the 'yearOfDeath' column in an 'Individual' table with the 'enterStateDate' in a 'HousingApplication' table. The tool might not be able to automatically enforce a constraint that ensures the 'yearOfDeath' in the 'Individual' table corresponds logically with the 'enterStateDate' in the 'HousingApplication' table.

# DASH Data Generation for DASH DB v2

* After the DASH DB v2 enhancements were implemented, a new set of data was generated into the tables. It was necessary to generate data for all tables and columns, as the tool was incapable of populating only the new tables and columns.
* In this process, the above process was followed. However, several column data and data types were altered to accommodate Canadian Standards in information captured, for example gender types, housing types, marital status etc.
* The database tables and attributes are explained in the Database Framework page of the WIKI.