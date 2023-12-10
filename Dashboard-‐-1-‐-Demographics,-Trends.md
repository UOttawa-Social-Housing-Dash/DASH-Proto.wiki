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
