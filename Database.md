# Cloud Technology Creation
## Azure Account Setup

The first step involved setting up a Microsoft Azure account on [Azure Portal](https://portal.azure.com/#home), which required the creation of a secure and manageable cloud environment. The team created an Azure subscription, configured access controls, and established billing and monitoring mechanisms. 
The Process of setting Up:
* Select SQL database

![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/e283a817-f36c-4615-9d63-2b40fa91acfb)

* Create New Database whith the basic setup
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
* 

