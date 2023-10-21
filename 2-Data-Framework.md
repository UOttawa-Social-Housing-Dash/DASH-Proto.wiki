The data framework for the DASH system is designed to centralize and organize social housing-related information, enabling stakeholders to access and analyze critical data for better-informed decisions. The framework consists of several interconnected tables, each serving a specific purpose within the system. These tables include information about individuals, housing units, housing applications, disabilities, diverse statuses, and more. 
This is an  overview of the related tables and  their responsibilities:
## Individual Table 

> ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/dc943209-d160-4483-a7a4-2290db8f73bb)

> **Responsibility:** Manages information about individuals.

> **Reason for Existence:** To store detailed information about individuals, including their demographic data.

> **Relations**
> > This table has 1 foreign key (household ID).Since each individual is associated with one household ID, and multiple individuals can belong to the same household, a many-to-one relationship between the individual table and the household table has been designed. "Individual" refers to each member of a family, and "household" refers to that family.
> > > ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/34723204-59ae-4488-a6cb-12e907eb7b2e)

> > As each individual can have multiple disabilities and require various types of disability support, the 'individual' table should establish a connection to the 'disabilitySupport' table using a junction table called 'individualDisability'. Similarly, the same process applies to 'DiverseStatus,' and it should be connected using a junction table named 'IndividualDiverseStatus.
 
> > >![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/c90f7c84-a647-49f6-8fb0-ac67dc8337bc)

## individualDisability Table 
> ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/2fb9a0fc-8b49-453d-9aa5-08951a63f42a)

>**Responsibility:** Manages disability Support of individuals.

>**Reason for Existence:** To store information about an individual's disabilities, linking them to specific disability support types.

> **Relations**

> >As each individual can have multiple disabilities and require various types of disability support, the 'individual' table should establish a connection to the 'disabilitySupport' table using a junction table called 'individualDisability'.To design a database where an individual can have more than one disability, we should normalize the database design by creating a many-to-many relationship between individual Table and disabilitySupport table. We can create a junction table that links the these two tables.

> > > ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/ad72d0bb-ae57-476e-8957-9e16b9427d3f)

## individualDiverseStatus Table 
> ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/1b2a3da1-c6be-4203-b8f6-5841b6c490f8)

>**Responsibility:** manages the diverse status of individuals.

>**Reason for Existence:** To store information about an individual's diverse status, linking them to specific types of diversity.

> **Relations**

> >As each individual can have multiple diversities, the 'individual' table should establish a connection to the 'DiverseStatus' table using a junction table called 'individualDiverseStatus'.To design a database where an individual can have more than one diversity, we should normalize the database design by creating a many-to-many relationship between individual Table and DiverseStatus table. We can create a junction table that links the these two tables.

> > > ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/36d481fa-4ef3-483d-aaa5-947756613e48)



