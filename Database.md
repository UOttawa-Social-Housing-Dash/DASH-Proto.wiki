# Overview
- [Cloud Technology Creation](#cloud-technology-creation)
  * [Azure Account Setup](#azure-account-setup)
  * [Connecting SQL database to Microsoft SQL Server Management Studio](#connecting-sql-database-to-microsoft-sql-server-management-studio)
- [Migrating the DB to a New Server (Fall 2024)](#migrating-the-db-to-a-new-server-fall-2024)
- [Enhancing the SQL Database from v1 to v2 based on Solution Requirements](#enhancing-the-sql-database-from-v1-to-v2-based-on-solution-requirements)
- [Database Design and Relationships](#database-design-and-relationships)
  * [1. Data Modeling](#1-data-modeling)
  * [2.Normalization](#2normalization)
  * [3.Data Validation and Constraints](#3data-validation-and-constraints)
  * [4. Scalability Considerations](#4-scalability-considerations)

# Cloud Technology Creation
## Azure Account Setup
 
The first step involved setting up a Microsoft Azure account on [Azure Portal](https://portal.azure.com/#home), which required the creation of a secure and manageable cloud environment. The team created an Azure subscription, configured access controls, and established billing and monitoring mechanisms. 
The Process of setting Up:
>  Select SQL servers

![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/7306e69b-a66b-4358-b830-5cde641ea4e2)

 > Create New Server with the basic setup
  We set the server name as "dash-admin"

![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/792db077-770f-4730-a726-77c909f60657)
> > Select  authentication method
To edit the database, it's essential to connect to a SQL management tool, such as SQL Server Management Studio (SSMS).
In the "Create SQL Database Server" window, opt for "SQL authentication" as the chosen authentication method. See the image below for reference:

![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/fe1b149b-9eda-4236-8b99-e618aad0c201)

 (Please note that for accounts not linked to Microsoft, Azure Active Directory (Azure AD) authentication will not be available as an option. Therefore, you should depend on SQL authentication as the alternative method.)

> Select SQL database

![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/e283a817-f36c-4615-9d63-2b40fa91acfb)

> Create New Database with the basic setup
  We set the server name as "dash-admin" and the database"dash-project (dash-admin/dash-project)"

![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/73b8fbb3-93e9-46f2-b009-1ff72ee9f5ba)

This is the information regarding the creation of the database.

![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/bb14a057-7312-4981-9d52-a32b0912883b)

-The server name "dash-admin.database.windows.net" will be needed to connect a management tool to the server.

-The database password becomes visible during its initial creation, but it's important to note that you can reset it using this interface.

-The essential connection string required for the application to establish a connection is accessable in this information page.

-When creating a new database, it's recommended to optimize cost efficiency by selecting the DTU-based purchasing model and setting it to "basic" in the Compute and Storage configuration.

##  Connecting SQL database to Microsoft SQL Server Management Studio
To edit the database, it's essential to connect to a SQL management tool, such as SQL Server Management Studio (SSMS).These spteps are requied  for connecting Azure SQL database  to Microsoft SQL Server Management Studio.
>Granting Access to Your Database
> > After the database has been created, you can access it. Select The SQL database (dash-project (dash-admin/dash-project))

![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/f4fd1216-5562-4cca-a2dd-4672aed59be7)

> > navigate To  “Set server firewall”

![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/44ffba97-7790-4a10-a2fb-edfc590ee4d4)

> > In public access choose "Selected Networks"

![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/38a68f08-71c4-43a1-91c9-870c6f36af62)

> >  Add a Firewall Rules and Save.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/aa9e3166-116c-40f6-a18d-b4ca96977d13)

> > connect to microsoft sql server management studio
Find the server name in the connection string. 

![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/0cb237a8-30ff-42d6-a95f-8bd6003dd889)

Use the username and password created in "Select  authentication method" step



![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/601cda3c-19a0-4dd8-8ee2-8b9f3f7bd3e3)

> We can create tables and edit them by SSMS.

![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/27364ff8-f4be-48c6-97e5-b46a409de236)


# Migrating the DB to a New SQL Server in Azure (Fall 2024)

As the first version database (source) was in a different Azure account, we created a new dedicated Azure account for the DASH project.
Then, the SQL database was migrated to a new SQL Server (target) under a new Azure account. This section explains the process followed for migration. 

## Exporting the DASH DB version 1

* First, a copy of the DASH database schema version 1 was exported from the previous set up. 
* For this, the database through SQL Server Management Studio, and exported using the 'Export as Data-Tier Application'. This generated a .bacpac file. 
* This file can be found under the database folder in this documentation (i.e. 'Dash-Backup.bacpac). 
* A useful example for the process is given at this link - https://manage.accuwebhosting.com/knowledgebase/3925/How-to-create-or-export-BACPAC-file-using-SSMS.html

## Creation of the new SQL Server

* Thereafter, the SQL Server was created in the new Azure Account. The following steps were followed:
* Thereafter, login to the Azure account and make sure that you are in the Home page. Click on the 'create new resource'.
* Search through the resources to find 'SQL Server (Logical Server) and create a logical SQL Server.
* Then, specify the configurations as follows: 

* Specify the Azure subscription from the drop down. 
* Select the resource group. This is the resource group you create when you set up the server.
* Create a server name and specify the location. The closest location is selected for a faster service. 

<img width="1116" alt="1" src="https://github.com/user-attachments/assets/f1903dc7-b60c-4487-8a31-bb28dc9c0b2f" />

* Specify the authentication method as 'SQL Authentication'. 
* Then create a server admin login and password. You will use these credentials to access the database. Go to next.

<img width="1114" alt="2" src="https://github.com/user-attachments/assets/fdebdbe7-63be-471c-8163-bf77f8ccdb9e" />

* Specify your workload environment as 'Production'. No SQL elastic pool. 
* Computer storage is given as 'Basic - 2GB Storage as this is a prototype'. 
* Backup storage redundancy is selected as Geo-redundant backup storage. Go to next.

<img width="1182" alt="Screenshot 2024-11-12 at 5 34 20 PM" src="https://github.com/user-attachments/assets/5dc92265-4a20-4613-bdaa-505981973673" />

* Review the settings you added as shown in the diagram below. Then create the database. The database will start deploying.

<img width="1351" alt="4" src="https://github.com/user-attachments/assets/deb30b36-599f-4123-b07e-ce64ec087f4a" />

* Once deployed, the following confirmation screen is displayed. 

<img width="1351" alt="6" src="https://github.com/user-attachments/assets/bf4e0e6f-f490-4d72-9a90-84e289921b40" />

* You have created a logical SQL Server. 

## Importing the DASH DB version 1 to the new SQL Server

* Open the SQL Server Management Studio (SSMS) and connect to the new SQL Server by providing the server name, username and password.
* Once you connect to the Server, right click on the 'Database', and select 'Import to Data-Tier Application'. You will see the following screen. 
* Select the .bacpac location of the file exported from the previous SQL database server. Go to next.

![Import 1 2](https://github.com/user-attachments/assets/f12107c4-97b4-42f6-994c-e48afb3d387a)

* Specify the database settings for the new database. Add the new database name and the database size as shown below. The name here follows the version as it is v2. 
* Specify the database size as 2GB as we are setting up a prototype. Go to next.

![Import 2](https://github.com/user-attachments/assets/2745aaff-c44b-4804-98cf-0a7c3bd13540)

* Verify specified settings in this view. Then click 'Finish'.

![Import 3](https://github.com/user-attachments/assets/78b59255-3c07-413a-9658-cedff6b50cb1)

* The operation will run to import the database schema including tables and data. This will take some time. 
* On successful import, you will see the following screen with success for each stage in the import process. 

![Import 4](https://github.com/user-attachments/assets/7642c833-e51d-42eb-9d1a-837185ec43c9)

* Once imported, verify the import by expanding the database structure on the left and viewing the tables. You should be able to see the existing tables, and data in the tables as shown below. 

![Import 5](https://github.com/user-attachments/assets/397c9b23-0339-481a-84f0-55e26bee04c1)


# Enhancing the SQL Database from v1 to v2 based on Solution Requirements

* The imported SQL database v1 was enhanced to accommodate solution requirements from the interviews from Case 1. 
* The enhanced SQL database is called v2. The new tables and attributes were created using SSMS.

## The following Tables and Attributes were added to DASH DB v2. 

### New Columns Added to Existing Tables

* Table: **Individual**
* Attributes added: maritalStatus, incomeStatus

* Table: **Housing Unit**
* Attributes added: marketPrice

* Table: **Occupation**
* Attributes added: occStatusType, occType, monthlyRental

* Table: **IndividualDisability TABLE**
* Attributes added: disabilityStatusType

* Table: **HousingRegistry**
* Attributes added: registryStartDate


### New Tables Added

* Table added: **HousingAmenity**
* Attributes added: amenityID, housingUnitID, amenityType

* Table added: **HousingDeparture**
* Attributes added: departureReasonID, occupationID, departureReasonType



# Database Design and Relationships

We actively worked on acquiring expertise in the art of designing database tables and creating appropriate relationships to ensure they are well-suited for use in analytics tools. Key achievements in this area include:

## 1. Data Modeling

It started by thoroughly analyzing the data requirements of the DASH system. This involved identifying key entities, attributes, and their relationships. The data modeling process resulted in the creation of a comprehensive database schema that accurately represents the social housing offers and demands. Entity-Relationship Diagrams (ERDs) were used to visually depict these relationships.

## 2.Normalization

Normalization is a fundamental concept in database design. The team applied normalization techniques to eliminate data redundancy and ensure data integrity. By breaking down data into smaller, related tables and establishing appropriate relationships, the database was optimized for efficiency and maintainability.

## 3.Data Validation and Constraints

To ensure data accuracy and consistency, the team implemented data validation rules and constraints within the database schema. This included defining data types, unique constraints, and foreign key relationships. These measures contributed to the reliability of the data stored in the DASH system.

## 4. Scalability Considerations

In addition to designing the database schema for current requirements, the team considered future scalability needs. This involved making design choices that would allow the system to accommodate growing data volumes and evolving analytics requirements.

> This is The First version of Database diagram provided for DASH project in Fall 2023.

![drawSQL-dash-project-export-2023-10-21](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/2d3eaa75-7e7d-4cdd-b481-e26808c1b7ad)

# DASH DB v2

This is the data model for the DASH DB v2 as deployed in Fall 2024. 

![Database Schema](https://github.com/user-attachments/assets/3b8a36e3-8026-415b-aeae-31c946a844b8)



