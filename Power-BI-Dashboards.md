# Overview
- [Getting Azure Data](#getting-azure-data)
- [Dashboard - 1 - Demographics, Trends](#dashboard---1---demographics--trends)
- [Dashboard - 2 - Awaiting](#dashboard---2---awaiting)
- [Predictive analytics - ML1, ML2](#predictive-analytics---ml1--ml2)
- [Publishing the report](#publishing-the-report)
- [Limitations](#limitations)

# Getting Azure Data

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
10) Enter the rows as shown for the metrics table which is generated using python script in Azure ML Studio and press Load.
![Screenshot (32)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/5391df0b-4de2-4526-b792-3bd71126c09a)
11) Then again click on the report view as shown.
![Screenshot (33)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/22c892c4-a402-44dc-ae2a-9eb1cb8c21ec)
12) In all, we will have 10 tables which we will be using for report generations and creating dashboards as shown.
![Screenshot (34)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/e97f55d3-860d-4c6b-a98e-da32af64a2dc)


# Dashboard - 1 - Demographics, Trends
1) After gathering the required tables to be used, we will start creating dashboards. Our first dashboard will have 2 views which will be Demographics, and Trends.
2) First visual will be of Clustered column chart to show distribution of diversity. X - axis will be "diverse status" and y - axis will be count of "diverse status".
![Screenshot (35)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/fa2f6b50-8442-4eb3-9654-5aa458cf9a94)
3) Second visual will be a KPI to show the count of people who are waitlisted for social housing. First we will create a new measure by clicking on "New Measure" as shown in the picture in a red highlight box to calculate count of people who are waiting to get allocation. 
`AwaitingAllocation = COUNTROWS(FILTER(HousingApplication, HousingApplication[state]="Awaiting"))`
![Screenshot (38)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/df52c5f4-e4ec-415b-a22c-0d93409e0be5)
4) Next visual will be another KPI to show the count of people who are allocated social housing. Again, we will create new measure by clicking on "New Measure" as shown in the picture in a red highlight box to calculate count of people who are allocated social housing.
`AllocatedLiving = COUNTROWS(FILTER(HousingApplication, HousingApplication[state]="Allocated_Living"))`
![Screenshot (39)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/7db8a92e-9650-4f61-8b25-77f26643836a)
5) Next, we will show a clustered column chart to show Immigration status of people where x - axis will be "Citizenship status" and y - axis will be "Count of Citizenship status". 
![Screenshot (40)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/39e9a066-85e2-484a-b929-6b780b4e48fc)
6) Next visual is to show Gender Demographics to show the distribution of each gender as shown. The legend will be "Gender Type" and values will be "Count of Gender Type".
![Screenshot (41)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/319dc2f9-3dbd-4a69-997b-bdf4ba7755b0)
7) Next, is a map of canada in which user can select a province and drill down to see the cities in that province to get the demographics of that particular region.
![Screenshot (42)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/d3a01cba-4d39-45ce-b219-b8f27842fb38)
8) To drill down, select "click to turn on drill-down" as shown and then select the province which you want to drill down.
![Screenshot (43)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/14628538-5bb0-4f4d-97fe-0d13a6d0deba)
9) Then, we will create a new column by selecting table view and then clicking on new column.
`DisabilityType = LOOKUPVALUE(DisabilitySupportType[Type], DisabilitySupportType[DisabilitySupportTypeID],IndividualDisability[DisabilitySuportTypeID])`
![Screenshot (44)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/2c6a0661-6913-4866-aab3-ee129befd6d3)
10) Then, we will again go back to report view and we will use the created column to create a donut visual to show the disability needs of people. The legend will be "disability type" and values will be "Count of Disability support".
![Screenshot (45)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/d2ef8046-0604-4666-8379-f23f170de3d9)
11) Next, click on the plus at the bottom to create a new page to create "Trends" view.
![Screenshot (47)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/e92d3469-82d8-46d1-ab3b-1f619fa4795f)
12) Next, we will again go the table view and create a new column in individual table as shown.
`State = LOOKUPVALUE(HousingApplication[state], HousingApplication[householdID],Individual[householdID])`
![Screenshot (48)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/a27d3f5d-44c0-452e-af75-cc06ef3dafb5)
13) We will again go back to report view, and create a clustered column chart to show the demograhics of housing state. The x - axis will be "province" and "city", y - axis will be "count of state" and legend will be "state". We can also drill down to get count of a particular city in the same way as we did in the map by selecting "click to turn on drill down" and then selecting province which you want to drill down.
![Screenshot (49)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/0c729aeb-5fa8-409b-a06c-b3268652ec58)
14) Next is a matrix to show the stock of housing i.e, different types of housing and it's count. The rows will be "province" and "city", column will be "unit type" and values will be "count of unit type". We can also drill down to get count of a particular city in the same way as we did in the map by selecting "click to turn on drill down" and then selecting province which you want to drill down.
![Screenshot (50)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/bc934b5a-4769-4868-9872-9eef205041fa)
15) Next visual is of a line chart to show social housing allocation trend per year as shown. The x - axis will be "enter state date" and under that, we will use "year", y - axis will be allocated living.
![Screenshot (51)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/e9e6b0bb-9e34-494f-9bb6-917444f0a510)
16) Next is a pie chart visual to shown bedroom count demographics i.e, 1 bedroom count, 2 bedroom count and so on.
![Screenshot (52)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/778d0a83-1ffb-4ecf-b5e7-3488c72aa931)
17) Next is a line chart to show the trend in waitlist for social housing as shown. The x - axis will be "enter State date" and under that we will use "year", y - axis will be "Awaiting allocation".
![Screenshot (53)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/d5480b71-fbfb-4f79-83b3-71e2e6b04b0b)
18) Finally, we will name these two views as Demogrphics and Trends by double clicking on their view names at the bottom as shown.
![Screenshot (54)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/c3e2bd13-c43b-4100-86a7-2c4833c7ce69)

# Dashboard - 2 - Awaiting
1) Next dashboard will be demographics about people who are in awaiting state, i.e, people who still have not been allocated social housing.
2) First we will create a new measure to calculate the waittime of each individual. The measure will be 
`waittime = DATEDIFF(HousingApplication[enterStateDate],TODAY(),YEAR)`
![Screenshot (56)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/f9f7e9a9-a196-4a23-9a4d-22a20498c641)
3) First, we will create a KPI to show the average waittime for individuals. The field will be "waittime" and we will use it's average by selecting average from the dropdown as shown.
![Screenshot (57)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/4ecb719d-a827-469a-96b2-a6743cc1910f)
4) Next is a pie chart to show the citizenship status demographics of people who are in awaiting state. The legend will be "CitizenshipStatus" and values will be "Count of State".
![Screenshot (58)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/1baea53f-f931-4782-a357-420ae1054ac4)
5) Next again is a KPI to show the average age of people who are in awaiting state.
![Screenshot (59)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/93c8ddd1-742b-4fa8-ab67-17631453a545)
6) Next again is a pie chart to show the gender demographics of people who are in awaiting state. The legend will be "GenderType" and values will be "Count of State".
![Screenshot (61)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/44a10f6d-7ffe-4835-8b28-d6804ca75f88)
7) Next is a 100% stacked column chart to show the count of houses who have features available. Here, we only have feature of wheelchair so we will show that. The Y - axis will be "Count of Wheelchair accessible" and legend will be "Wheelchair accessible".
![Screenshot (62)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/13969c5a-4dc4-4275-8a55-cfb1aa7f66c0)
8) Next visual is a donut chart to show the diversity demographics of people. The legend will be "diverseStatus" and values will be "Count of State".
![Screenshot (64)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/5fb446bd-f1af-47d2-8cac-c114c2fef48c)
9) Finally, we will name this report as "Awaiting".

# Predictive analytics - ML1, ML2
1) Next is the visuals to show the predictive analytics. We have 2 views to show the analytics.
2) First visual is to show mortality rate prediction. We will use a python script visual to show this visual.
![Screenshot (69)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/56f3846c-5091-4bad-9216-9c3ba735dba0)
3) Next visual is to show mortality rate analysis. We will use a python script visual to show this visual.
![Screenshot (70)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/937c586c-9449-4823-b8d6-e1baf1a4d927)
4) Next visual is to show Housing preferences over time. We will use a python script visual to show this visual.
![Screenshot (71)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/a0c2e3c5-9fe5-4290-88c0-1b71cc02c4f5)
5) Next visual is to show wheelchair need analysis and trends. We will use a python script visual to show this visual.
![Screenshot (72)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/305a1dda-aacb-4b58-9763-3dc4d1f01f47)
6) Next visual is to show Disability support requirement analysis and trends. We will use a python script visual to show this visual.
![Screenshot (73)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/3f167620-de92-4d4d-ab7b-382254fd3f9e)
7) Next visual is to show type of disability support required. We will use a python script visual to show this visual.
![Screenshot (74)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/82b09719-b179-46c4-94f6-d67bfb234970)
8) We will name this view as ML-1.
9) We will create another view. Our first visual will be comparison between accuracies of different supervised models. We will use a python script visual to show this visual.
![Screenshot (75)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/eca45798-719c-4ecd-a5a2-debd7c687368)
10) Next visual will be K-means prediction cluster. We will use a python script visual to show this visual.
![Screenshot (77)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/df6c7cc2-323a-4f4c-9739-5fd617e6860b)
11) Next visual will be K-means example prediction cluster. We will use a python script visual to show this visual.
![Screenshot (78)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/74e9aa0d-f2f0-4ed8-8ac1-f8aa67b91366)
12) Next visual is an image of decision tree.
![Screenshot (80)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/73aef457-edf6-4fc2-97cb-9235b896969a)
13) We will name this visual as ML-2.

# Publishing the report
1) Save the report and name as required.
2) Next, click on home and click publish.
![Screenshot (81)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/5aca711e-c3ff-4e48-91bb-19709c7ebd24)
3) Click on myworkspace to select a destination.
![Screenshot (82)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/d1585a10-328d-40f2-b939-401acc11d2f5)
4) Our visual is published, you can click on the link to open the published report.
![Screenshot (83)](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/41386141/b63160cf-d565-4798-a459-090282e0d711)

# Limitations
1) The python script visuals cannot be seen in the published report as it uses local python environment to show the visual in the system and it does not have access to python environment when published, so python script visuals are not shown in the published report.

# PowerBI Dashboards - DASH v2 Update Dec 2024

1) Open Microsoft Power BI and open the v2 file "DASH v2 - Project Prototype.pbix". This file is available in the GitHub repository.
2) The different dashboards are available under the tabs. 

## Demographics Dashboards

Demographics Dashboard 1:
1. Individual Diversity Status visualization displays the number of individuals on the y-axis and the diversity status in the x-axis.
2. The Gender pie chart indicates the female, male and non-binary individuals as a number and percentage of the whole.
3. The Age of individuals is indicated as a categorical variable derived from date of birth, as it is required to remain anonymous. The number of individuals in each of the age ranges are shown in this chart.
4. The citizenship status is shown as a bar chart, indicating the number of individual in the x-axis and citizenship status in the y-axis.
The total number of records are shown to indicate how many individuals are in the database at this point.
![Demographics 1](https://github.com/user-attachments/assets/cf2e48bb-24e3-4c8d-8f6d-fe30e6fc463f)

Demographics Dashboard 2:
1. Income status of individuals is shown as the number of individuals in y-axis against the income status in x-axis. 
2. The marital status pie chart displays the number of individuals or percentage of individuals under each marital status.
3. Disability status type pie chart depicts the number or percentage of individuals having each disability status type. 
4. Disability support type shows the number of individuals in x-axis using each disability support type in the y-axis. 
![Demographics 2](https://github.com/user-attachments/assets/ef9d3f89-3c7f-40dc-9b26-24c053912449)

## Housing Market Dashboard
1. The Number of Housing Units by type indicate the housing types in the x-axis and the number of units in the y-axis. 
2. The Housing locations by province are indicated in a map visualization, for which each province can be drilled to identify the number of housing locations for each province. 
3. The Average Market Price for housing types are indicated in a bar chart for permanent housing units, by unit type. 
4. The Average Market Rental Price for housing types are indicated in a bar chart for rental housing units, by unit type. 
5. When the average monthly rental is at 75% of the market pricing, it is indicated using a bar chart with rental price in the y-axis against the unit type in the x-axis. 
![Housing Market](https://github.com/user-attachments/assets/3d3d7f18-93f6-4843-8b9a-766938d19f24)

## Housing Status Dashboard
1. The count of people in the housing registry and with housing applications are indicated in the y-axis and the year in x-axis, in the form of a bar chart. 
2. The Shelter in/out status is depicted in a pie chart with the status count or percentage separated as either in or out. 
3. The number of individuals housed or unhoused is depicted in a bar chart with the number of individuals in the y-axis and the province or territories in the x-axis.
4. The housing vacancy status in indicated in bar charts as occupied or vacant, with the Vacancy Status in the y-axis and the number of units in the x-axis, for each housing type. 
![Housing Status](https://github.com/user-attachments/assets/19e1446f-a5d9-494d-b9b0-12453cba34a5)

## Duration of Stay and Departures Dashboard
1. Average Duration of Stay for Shelters and Transitional Housing is depicted in a bar chart with the duration of stay in years in the y-axis and the unit type in the x-axis. 
2. Average Duration of Stay for Permanent Housing is depicted in a bar chart with the duration of stay in years in the y-axis and the unit type in the x-axis. The housing units are permanent.
3. Average Duration of Stay for Rental Housing is depicted in a bar chart with the duration of stay in years in the y-axis and the unit type in the x-axis. The bar charts are subdivided into small multiples by year. 
4. Reasons for Occupancy Departures are depicted in a bar chart with the number of individuals in the y-axis and the reasons for departure in the x-axis. The bar charts are subdivided into small multiples by year. 
![Duration of Stay and Departures](https://github.com/user-attachments/assets/19a2ff6c-5198-43ee-ba8b-a3a48cc96d61)

## Housing Amenities Dashboard
1. The Housing Amenity Types available in housing units is depicted in a pie chart which indicates the number or percentage of the housing amenities, which are also listed in the legend.
2. The Effectiveness of the Housing Amenities by Housing Type are depicted in a bar chart. The number housed are indicated in the y-axis while the housing types are indicated in the x-axis. For each housing type, the total number of housed individuals is subdivided based on the effectiveness score for each housing unit. Furthermore, the bar charts are separated into multiples on the basis of the housing amenity type.
![Housing Amenities](https://github.com/user-attachments/assets/475ea499-0350-43cd-bb0b-510592176458)


