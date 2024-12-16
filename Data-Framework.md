## Data Framework for DASH DB v2 (Fall 2024) and Data Dictionary

The data framework for the DASH system is designed to centralize and organize social housing-related information, enabling stakeholders to access and analyze critical data for better-informed decisions. The framework consists of several interconnected tables, each serving a specific purpose within the system. These tables include information about individuals, housing units, housing applications, disabilities, and more.

### The complete data model for DASH DB v2 is depicted in the image below:

![Database Schema copy](https://github.com/user-attachments/assets/47065994-b227-4966-9112-bc0412ba6dd7)

## An explanation of the related tables and their responsibilities in the DASH DB v2:

### Individual Table

![Individual](https://github.com/user-attachments/assets/d8af4b18-c1d7-488b-b778-1696a3cdacc6)

**Responsibility:** Manages information about individuals.

**Reason for Existence:** To store information about individuals associated with homelessness or low-income population, or/and social housing ecosystem. 

**Relations**
This table refers to each individual. Each individual in the individual table should have one, unique individual ID, while the Individual Disability table store the household ID to track the status of each family.

**Data Dictionary**
*  individualID: Unique identifier for each individual. As a BIGINT, it allows for a very, large range of values accommodating a vast number of records. This field is the primary key of the table, ensuring each record is unique and identifiable.
* yearOfBirth: The year and month an individual was born. 
* yearOfDeath: The year and month an individual passed. 
* citizenshipStatus: The citizenship of an individual. These values include citizen, PR holder, temporary worker, student, and refugee. 
* genderType: The gender of an individual, including male, female or non-binary. 
* diverseStatus: This is the diversity status of an individual. It can be indigenous, veteran, women affected with violence, black, minority or none. 
* maritalStatus: The marital status of an individual. This includes single, married, separated, widowed, and common law. 
* incomeStatus: This is the income status of an individual. It can be employed, unemployed, student, retired.

### Household Table

> ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/456f46df-d1f8-400f-b819-c7ee8ea349ae)
 
> **Responsibility:** Manages information about households.

> **Reason for Existence:** To store information about households associated with individuals, occupations, and housing applications.

> **Relations**
> >This table refers to each family. Each individual in the individual table should have one household ID, while the housing application table and the occupation table store the household ID to track the status of each family.

 > > >![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/e722cd72-8a5a-42ff-b4f6-cc1f78578b1e)

 > **data dictionary**
> >*  householdID: Unique identifier for each household. As a BIGINT, it allows for a very, large range of values accommodating a vast number of records. This field is the primary key of the table, ensuring each record is unique and identifiable.

## HousingApplication Table


>![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/9341b346-dc9c-42fd-9da5-60333a64c9c7)


> **Responsibility:** Manages housing applications.

>**Reason for Existence:** To store information about housing applications, their states, and related details. When a household submits an application, this table is used to track it through the 'state' field. Each time the state changes, the date of entry into that state is recorded in the "enterStateDate" field. For example, when a household's application is approved, its state changes to "awaiting," and when the household settles in social housing, its state changes to "living," and so on. The household can also populate the fields "BeforeSettlePlaceType" and "AfterMoveOutPlaceType," which refer to the place of residence before settling in social housing and the destination after moving out of social housing.

> **Relations**

> >This table has 2 forien key.householdID (Foreign Key to the "household" table) .registryID (Foreign Key to the "HousingRegistry" table)

> > > ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/a406893a-b81c-40be-bc32-40f7a6b212e9)

> **Data Dictionary**
> > * applicationID: Acts as the unique identifier for each housing application.
> > * householdID : Links to the Household table, identifying the household associated with the housing application.
> > * registryID: Connects the application to an entry in the HousingRegistry table, indicating the registry to which it belongs.
> > * State: Represents the current state or status of the housing application.
> > * enterStateDate: The date when the application entered its current state.
> > * BeforeSettlePlaceType:Describes the type of place where the applicant resided before applying.
> > * AfterMoveOutPlaceType:Describes the type of place where the applicant  resides after moving out.

## HousingRegistry Table

>![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/fdf83ee8-0228-450a-a3f4-eb40f1d37990)

> **Responsibility:** Manages housing registries.

>**Reason for Existence:** To track housing registries associated with housing units and applications.Non-profit housing providers registered with Social housing registry.

> **Relations**

> > Housing providers can register more than one housing unit.

> > > ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/7e214db4-aaaa-47c6-98b8-faf85ee1fb57)

> **Data Dictionary**
> * registryID:Acts as the unique identifier for each entry in the HousingRegistry. The use of bigint as the data type suggests a capacity for a very large range of unique values, accommodating a vast number of entries.

## HousingUnit Table

>![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/d5610922-3c61-4b07-bf4d-6cd31c6ce2df)

> **Responsibility:** Manages housing units and their attributes.

>**Reason for Existence:** To store detailed information about housing units available for social housing.

> **Relations**

> >This table has 1 foreign key (registryID), which is a foreign key referencing the 'HousingRegistry' table.

> > > ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/4f280310-6904-4a43-bcb7-9d19da8ba09c)

> **Data Dictionary**
> > * housingUnitID: Serves as the unique identifier for each housing unit. The bigint type allows for a very large range of values, accommodating a vast number of entries.
> > * unitType: Describes the type of housing unit.
> > * registryID: Links to an entry in the HousingRegistry table, indicating the registry the unit is associated with.
> > * address: Provides the full address of the housing unit.
> > * city: The city where the housing unit is located.
> > * province: The province where the housing unit is located.
> > * postalCode: The postal code of the housing unit's location.
> > * numberOfBedrooms: Specifies the number of bedrooms in the housing unit.
> > * wheelchairAccessible: Indicates whether the housing unit is wheelchair accessible (1 for yes, 0 for no).


## Occupation Table

>![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/2992a6cf-9316-47f0-8f7a-1134c8d06865)


> **Responsibility:** Records occupation details.

>**Reason for Existence:** To store information about individuals' occupations and their association with households and housing units.This table stores information about the allocation of Household IDs to HousingUnit IDs during the period from the start to the end date of occupation.


> **Relations**

> > This table has 2 forien key.Foreign Key to the "household" table and Foreign Key to the "housingUnit" table.

> > > ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/e5410d5a-a735-4f17-ab9c-1f22f62aecfd)

> **Data Dictionary**
> > * registryID: Connects each occupation record to an entry in the HousingRegistry table.
> > * OccupationID: Serves as the unique identifier for each occupation record.
> > * startDate: The date when the occupation of the housing unit started.
> > * endDate: The date when the occupation of the housing unit ended.
> > * householdID: Links to the Household table, identifying the household involved in the occupation.
> > * housingUnitID: Associates the occupation record with a specific housing unit from the HousingUnit table.

## Individual Table 

> ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/dc943209-d160-4483-a7a4-2290db8f73bb)

> **Responsibility:** Manages information about individuals.

> **Reason for Existence:** To store detailed information about individuals, including their demographic data.

> **Relations**
> > This table has 1 foreign key (household ID).Since each individual is associated with one household ID, and multiple individuals can belong to the same household, a many-to-one relationship between the individual table and the household table has been designed. "Individual" refers to each member of a family, and "household" refers to that family.
> > > ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/34723204-59ae-4488-a6cb-12e907eb7b2e)

> > As each individual can have multiple disabilities and require various types of disability support, the 'individual' table should establish a connection to the 'disabilitySupport' table using a junction table called 'individualDisability'. Similarly, the same process applies to 'DiverseStatus,' and it should be connected using a junction table named 'IndividualDiverseStatus.
 
> > >![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/c90f7c84-a647-49f6-8fb0-ac67dc8337bc)

> **Data Dictionary**

> > * individualID: Serves as the unique identifier for each individual.
> > * yearOfBirth: The year of birth of the individual.
> > * householdID: Links to the Household table, identifying the household to which the individual belongs.
> > * CitizenshipStatus: Indicates the citizenship status of the individual.
> > * yearOfDeath: The year of death of the individual. Must be greater than the year of birth.
> > * GenderType: Describes the gender of the individual.
> > * diverseStatus: Provides information about the diverse status of the individual.


## individualDisability Table 
> ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/2fb9a0fc-8b49-453d-9aa5-08951a63f42a)

>**Responsibility:** Manages disability Support of individuals.

>**Reason for Existence:** To store information about an individual's disabilities, linking them to specific disability support types.

> **Relations**

> >As each individual can have multiple disabilities and require various types of disability support, the 'individual' table should establish a connection to the 'disabilitySupport' table using a junction table called 'individualDisability'.To design a database where an individual can have more than one disability, we should normalize the database design by creating a many-to-many relationship between individual Table and disabilitySupport table. We can create a junction table that links the these two tables.

> > > ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/ad72d0bb-ae57-476e-8957-9e16b9427d3f)

> **Data Dictionary**
> > * IndividualDisabilityId: Serves as the unique identifier for each record in the IndividualDisability table.
> > * individualID: Links to the Individual table, identifying the individual associated with the disability record.
> > * DisabilitySuportTypeID: Associates the record with a specific type of disability support, linking to the DisabilitySupportType table.

## individualDiverseStatus Table 
> ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/1b2a3da1-c6be-4203-b8f6-5841b6c490f8)

>**Responsibility:** manages the diverse status of individuals.

>**Reason for Existence:** To store information about an individual's diverse status, linking them to specific types of diversity.

> **Relations**

> >As each individual can have multiple diversities, the 'individual' table should establish a connection to the 'DiverseStatus' table using a junction table called 'individualDiverseStatus'.To design a database where an individual can have more than one diversity, we should normalize the database design by creating a many-to-many relationship between individual Table and DiverseStatus table. We can create a junction table that links the these two tables.

> > > ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/36d481fa-4ef3-483d-aaa5-947756613e48)

















# Data Framework for DASH DB v1 (Fall 2023)

The data framework for the DASH system is designed to centralize and organize social housing-related information, enabling stakeholders to access and analyze critical data for better-informed decisions. The framework consists of several interconnected tables, each serving a specific purpose within the system. These tables include information about individuals, housing units, housing applications, disabilities, diverse statuses, and more. 
This is an  overview of the related tables and  their responsibilities:

## Overview
- [Household Table](#household-table)
- [HousingApplication Table](#housingapplication-table)
- [HousingRegistry Table](#housingregistry-table)
- [HousingUnit Table](#housingunit-table)
- [Occupation Table](#occupation-table)
- [Individual Table](#individual-table)
- [individualDisability Table](#individualdisability-table)
- [individualDiverseStatus Table](#individualdiversestatus-table)

## Household Table

> ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/456f46df-d1f8-400f-b819-c7ee8ea349ae)
 
> **Responsibility:** Manages information about households.

> **Reason for Existence:** To store information about households associated with individuals, occupations, and housing applications.

> **Relations**
> >This table refers to each family. Each individual in the individual table should have one household ID, while the housing application table and the occupation table store the household ID to track the status of each family.

 > > >![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/e722cd72-8a5a-42ff-b4f6-cc1f78578b1e)

 > **data dictionary**
> >*  householdID: Unique identifier for each household. As a BIGINT, it allows for a very, large range of values accommodating a vast number of records. This field is the primary key of the table, ensuring each record is unique and identifiable.

## HousingApplication Table


>![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/9341b346-dc9c-42fd-9da5-60333a64c9c7)


> **Responsibility:** Manages housing applications.

>**Reason for Existence:** To store information about housing applications, their states, and related details. When a household submits an application, this table is used to track it through the 'state' field. Each time the state changes, the date of entry into that state is recorded in the "enterStateDate" field. For example, when a household's application is approved, its state changes to "awaiting," and when the household settles in social housing, its state changes to "living," and so on. The household can also populate the fields "BeforeSettlePlaceType" and "AfterMoveOutPlaceType," which refer to the place of residence before settling in social housing and the destination after moving out of social housing.

> **Relations**

> >This table has 2 forien key.householdID (Foreign Key to the "household" table) .registryID (Foreign Key to the "HousingRegistry" table)

> > > ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/a406893a-b81c-40be-bc32-40f7a6b212e9)

> **Data Dictionary**
> > * applicationID: Acts as the unique identifier for each housing application.
> > * householdID : Links to the Household table, identifying the household associated with the housing application.
> > * registryID: Connects the application to an entry in the HousingRegistry table, indicating the registry to which it belongs.
> > * State: Represents the current state or status of the housing application.
> > * enterStateDate: The date when the application entered its current state.
> > * BeforeSettlePlaceType:Describes the type of place where the applicant resided before applying.
> > * AfterMoveOutPlaceType:Describes the type of place where the applicant  resides after moving out.

## HousingRegistry Table

>![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/fdf83ee8-0228-450a-a3f4-eb40f1d37990)

> **Responsibility:** Manages housing registries.

>**Reason for Existence:** To track housing registries associated with housing units and applications.Non-profit housing providers registered with Social housing registry.

> **Relations**

> > Housing providers can register more than one housing unit.

> > > ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/7e214db4-aaaa-47c6-98b8-faf85ee1fb57)

> **Data Dictionary**
> * registryID:Acts as the unique identifier for each entry in the HousingRegistry. The use of bigint as the data type suggests a capacity for a very large range of unique values, accommodating a vast number of entries.

## HousingUnit Table

>![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/d5610922-3c61-4b07-bf4d-6cd31c6ce2df)

> **Responsibility:** Manages housing units and their attributes.

>**Reason for Existence:** To store detailed information about housing units available for social housing.

> **Relations**

> >This table has 1 foreign key (registryID), which is a foreign key referencing the 'HousingRegistry' table.

> > > ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/4f280310-6904-4a43-bcb7-9d19da8ba09c)

> **Data Dictionary**
> > * housingUnitID: Serves as the unique identifier for each housing unit. The bigint type allows for a very large range of values, accommodating a vast number of entries.
> > * unitType: Describes the type of housing unit.
> > * registryID: Links to an entry in the HousingRegistry table, indicating the registry the unit is associated with.
> > * address: Provides the full address of the housing unit.
> > * city: The city where the housing unit is located.
> > * province: The province where the housing unit is located.
> > * postalCode: The postal code of the housing unit's location.
> > * numberOfBedrooms: Specifies the number of bedrooms in the housing unit.
> > * wheelchairAccessible: Indicates whether the housing unit is wheelchair accessible (1 for yes, 0 for no).


## Occupation Table

>![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/2992a6cf-9316-47f0-8f7a-1134c8d06865)


> **Responsibility:** Records occupation details.

>**Reason for Existence:** To store information about individuals' occupations and their association with households and housing units.This table stores information about the allocation of Household IDs to HousingUnit IDs during the period from the start to the end date of occupation.


> **Relations**

> > This table has 2 forien key.Foreign Key to the "household" table and Foreign Key to the "housingUnit" table.

> > > ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/e5410d5a-a735-4f17-ab9c-1f22f62aecfd)

> **Data Dictionary**
> > * registryID: Connects each occupation record to an entry in the HousingRegistry table.
> > * OccupationID: Serves as the unique identifier for each occupation record.
> > * startDate: The date when the occupation of the housing unit started.
> > * endDate: The date when the occupation of the housing unit ended.
> > * householdID: Links to the Household table, identifying the household involved in the occupation.
> > * housingUnitID: Associates the occupation record with a specific housing unit from the HousingUnit table.

## Individual Table 

> ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/dc943209-d160-4483-a7a4-2290db8f73bb)

> **Responsibility:** Manages information about individuals.

> **Reason for Existence:** To store detailed information about individuals, including their demographic data.

> **Relations**
> > This table has 1 foreign key (household ID).Since each individual is associated with one household ID, and multiple individuals can belong to the same household, a many-to-one relationship between the individual table and the household table has been designed. "Individual" refers to each member of a family, and "household" refers to that family.
> > > ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/34723204-59ae-4488-a6cb-12e907eb7b2e)

> > As each individual can have multiple disabilities and require various types of disability support, the 'individual' table should establish a connection to the 'disabilitySupport' table using a junction table called 'individualDisability'. Similarly, the same process applies to 'DiverseStatus,' and it should be connected using a junction table named 'IndividualDiverseStatus.
 
> > >![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/c90f7c84-a647-49f6-8fb0-ac67dc8337bc)

> **Data Dictionary**

> > * individualID: Serves as the unique identifier for each individual.
> > * yearOfBirth: The year of birth of the individual.
> > * householdID: Links to the Household table, identifying the household to which the individual belongs.
> > * CitizenshipStatus: Indicates the citizenship status of the individual.
> > * yearOfDeath: The year of death of the individual. Must be greater than the year of birth.
> > * GenderType: Describes the gender of the individual.
> > * diverseStatus: Provides information about the diverse status of the individual.


## individualDisability Table 
> ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/2fb9a0fc-8b49-453d-9aa5-08951a63f42a)

>**Responsibility:** Manages disability Support of individuals.

>**Reason for Existence:** To store information about an individual's disabilities, linking them to specific disability support types.

> **Relations**

> >As each individual can have multiple disabilities and require various types of disability support, the 'individual' table should establish a connection to the 'disabilitySupport' table using a junction table called 'individualDisability'.To design a database where an individual can have more than one disability, we should normalize the database design by creating a many-to-many relationship between individual Table and disabilitySupport table. We can create a junction table that links the these two tables.

> > > ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/ad72d0bb-ae57-476e-8957-9e16b9427d3f)

> **Data Dictionary**
> > * IndividualDisabilityId: Serves as the unique identifier for each record in the IndividualDisability table.
> > * individualID: Links to the Individual table, identifying the individual associated with the disability record.
> > * DisabilitySuportTypeID: Associates the record with a specific type of disability support, linking to the DisabilitySupportType table.

## individualDiverseStatus Table 
> ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/1b2a3da1-c6be-4203-b8f6-5841b6c490f8)

>**Responsibility:** manages the diverse status of individuals.

>**Reason for Existence:** To store information about an individual's diverse status, linking them to specific types of diversity.

> **Relations**

> >As each individual can have multiple diversities, the 'individual' table should establish a connection to the 'DiverseStatus' table using a junction table called 'individualDiverseStatus'.To design a database where an individual can have more than one diversity, we should normalize the database design by creating a many-to-many relationship between individual Table and DiverseStatus table. We can create a junction table that links the these two tables.

> > > ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/133979058/36d481fa-4ef3-483d-aaa5-947756613e48)



