# Introduction
**Azure Machine Learning (ML Azure)** offers a smooth and uninterrupted method for maintaining ongoing synchronization with a database. This procedure includes establishing a workspace, configuring data assets, incorporating data from SQL databases, and leveraging the data to construct algorithms for predictive purposes.

# Getting Data
1. Visit [ml.azure.com](https://ml.azure.com/).
2. Click on 'Create Workspace'.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/71ca2026-0aa4-40ae-a7bc-6e190bc10154)
3. Enter a name for the workspace, such as 'dashproject' and select a resource group. Click 'Create'.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/7da64dee-5131-4e00-b475-97164977417b)
4. Once in the workspace, access the 'Data' section from the left panel under 'Assets'.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/2410a2a7-bea5-4e90-a658-cd417187f98f)
5. Click 'Create' under 'Data Assets'.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/c2e94a87-2800-4d2f-974e-1ceab7b4f581)
6. Name the data asset. Select 'Tabular' under 'Type' and click 'Next'.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/9412c61f-1468-4d57-bcd9-e67ce9dad268)
7. Choose 'From SQL databases' as the data source. Click 'Next'.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/89c2a4ae-157a-4049-a900-c4b80bcbe570)
8. Click 'Create new datastore'.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/6cc845e5-b9b0-46d6-a789-adbdc3fcfa63)
9. Name the datastore (e.g., 'dash'). Select 'Enter manually' for the account selection method. Input the server name, database name.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/27e36fa1-d0aa-4d73-8536-93dcacf75160)
10. select 'SQL authentication', and enter credentials. Click 'Create'.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/0d7dc0aa-4857-45ce-986a-3d3482d5f726)
11. Choose the newly created datastore. Click 'Next'.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/bcb0c962-c712-4f4b-9d54-5fac2fa041d7)
12. Paste the provided SQL query to join data into a single table.
`SELECT
	Ind.*,
	HA.applicationID, HA.registryID, HA.state, HA.enterStateDate, HA.BeforeSettlePlaceType, HA.AfterMoveOutPlaceType,
	HU.housingUnitID, HU.unitType, HU.adress, HU.city, HU.numberOfBedroom, HU.postalCode, HU.provience, HU.wheelchairAccessible,
	COALESCE(ds.disability_support, 'No Disability Support') AS disability_support
FROM 
	Individual Ind
INNER JOIN 
	HousingApplication HA ON Ind.householdID = HA.householdID
INNER JOIN 
	HousingUnit HU ON HA.registryID = HU.registryID
LEFT JOIN 
	(SELECT 
			i.individualID AS individual_id,
			STRING_AGG(ds.type, ' | ') AS disability_support
		FROM
			Individual i
		JOIN
			(SELECT DISTINCT
				 d.individualID,
				 ds.type
			 FROM
				 IndividualDisability d
			 JOIN
				 DisabilitySupportType ds ON d.DisabilitySuportTypeID = ds.DisabilitySupportTypeID) ds
		ON i.individualID = ds.individualID
		GROUP BY i.individualID) ds
ON Ind.individualID = ds.individual_id;`
Click 'Run Query', then 'Next'.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/46c528ce-eab8-44c8-845f-a27b4c3e598e)
13. For this project, do not change the schema. Click 'Next'.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/a351da91-8737-4b18-b300-c6c52c2d3f54)
14. Review the settings. Click 'Create'.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/27ac2d21-96bf-4771-8450-c369df1a632d)
15. Now to use this data, click 'Consume'.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/c94a28d4-861c-40eb-917a-2445d52d54b5)
16. Copy the provided code to import the data in a Jupyter notebook.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/52696c24-b0c6-4140-b7f0-38908006868d)


