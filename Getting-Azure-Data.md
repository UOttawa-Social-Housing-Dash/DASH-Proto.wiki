1) Open Microsoft Power BI.
2) Click on Get Data.
![Screenshot (25)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/29d03505-9073-41b7-819a-6a8ad1c1e89e)
3) Click on Azure and select Azure SQL Database and then press connect.
![Screenshot (26)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/d55110cb-27f4-44bf-aff3-03d71278af98)
4) Then enter the Azure server URL which is - "dash-admin.database.windows.net", the connectivity mode must be "Import" and then press "OK".
![Screenshot (27)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/b88b97fa-87d1-409a-a245-3e51f5247b8f)
5) It will open a navigator tab in which select the tables which you want to use. Here we will be using 8 tables which are selected in the image below and then click on load.
![Screenshot (28)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/dcc33eae-24c5-4a15-a493-2fb0b6ff0b02)
6) Again follow the steps, select get data.
![Screenshot (25)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/3043c648-df8a-40ae-9c38-7975119bc968)
7) Select Azure and click on Azure SQL Database.
![Screenshot (26)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/23e94482-61d0-4766-88e8-d3f9438ac9cd)
8) Enter the same Azure server URL - "dash-admin.database.windows.net", the connectivity mode here should be DirectQuery, so click on DirectQuery and click on Advanced options and paste the SQL query here which is - 
`SELECT
    Ind.*,
    HA.applicationID, HA.registryID, HA.AfterMoveOutPlaceType, HA.BeforeSettlePlaceType, HA.state, HA.enterStateDate,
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
and then select "include relationship columns" and press "OK".
![Screenshot (29)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/fe32e55d-07a2-4fef-a1b1-6ef5e8f7effa)
9) Then click on the table view as shown and click on Enter Data. 
![Screenshot (31)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/62510812-8490-4352-b6ca-138a0e3fc933)
10) Paste the data of metrics which is generated using python script in Azure ML Studio into the enter data and press Load.
![Screenshot (32)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/5391df0b-4de2-4526-b792-3bd71126c09a)
11) Then again click on the report view as shown.
![Screenshot (33)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/22c892c4-a402-44dc-ae2a-9eb1cb8c21ec)
12) In all, we will have 10 tables which we will be using for report generations and creating dashboards as shown.
![Screenshot (34)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/e97f55d3-860d-4c6b-a98e-da32af64a2dc)
