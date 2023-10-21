The data framework for the DASH system is designed to centralize and organize social housing-related information, enabling stakeholders to access and analyze critical data for better-informed decisions. The framework consists of several interconnected tables, each serving a specific purpose within the system. These tables include information about individuals, housing units, housing applications, disabilities, diverse statuses, and more. 
This is an  overview of the related tables and  their responsibilities:
## Individual Table 

> ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/dc943209-d160-4483-a7a4-2290db8f73bb)

> **Responsibility:** Manages information about individuals.

> **Reason for Existence:** To store detailed information about individuals, including their demographic data.

> **Relations**
> > This table has 1 foreign key (household ID).Since each individual is associated with one household ID, and multiple individuals can belong to the same household, a many-to-one relationship between the individual table and the household table has been designed. "Individual" refers to each member of a family, and "household" refers to that family.
> > > ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/49d5545f-202b-47b0-8a9a-31c903b517d9)

> > As each individual can have multiple disabilities and require various types of disability support, the 'individual' table should establish a connection to the 'disabilitySupport' table using a junction table called 'individualDisability.' Similarly, the same process applies to 'DiverseStatus,' and it should be connected using a junction table named 'IndividualDiverseStatus.
 
> > >![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/c90f7c84-a647-49f6-8fb0-ac67dc8337bc)



