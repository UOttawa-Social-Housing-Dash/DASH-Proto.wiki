## Functional Requirements

**User:** City Councilor 

**Category:** Demographic Information

**Requirements**

* **Req. No.: FR-001** 
* The dashboard should allow viewing of demographic details (e.g., age, marital status, gender, income, student/working status, disability, mental health conditions, origin location) of all the individuals who are unhoused or unhoused. Each visualization should be self explanatory, and include a short title, legend, name the X and Y axes, and label the data. 
* **Req. No.: FR-002:** 
* The dashboard should depict the age of individuals and categorize age into groups as 0-18, 19-34, 35-44, 45-54, 55-64 and 65+.
* **Req. No.: FR-003:** 
* The dashboard should depict the marital status of individuals. Marital status should be categorized as single, married, separated, and widowed. The categorization follows standards in Canada, Reference: https://www23.statcan.gc.ca/imdb/p3VD.pl?Function=getVD&TVD=1314707  
* **Req. No.: FR-004:** 
* The dashboard should depict the gender breakdown of individuals. Gender should be categorized as male, female, and non-binary person as standard in Canada. Reference: https://www23.statcan.gc.ca/imdb/p3VD.pl?Function=getVD&TVD=1326727  
* **Req. No.: FR-005:** 
* The dashboard should depict the employment status of individuals. Employment status should be categorized as student, worker, open to work, unemployed, and retired. 
* **Req. No.: FR-006:** 
* The dashboard should depict the disabilities of individuals. Disability should be categorized as cognitive, hearing, visual, service dog, wheelchair, walker, and mental health. These disabilities belong to standard categories as per Canadian definitions.
* **Req. No.: FR-007:** 
* The dashboard should depict the mental health conditions of individuals. Mental health conditions should be categorized as mood disorder, anxiety disorders, schizophrenia, personality disorders, eating disorders, gambling, and substance dependency. https://www.canada.ca/en/public-health/services/chronic-diseases/mental-illness.html 
* **Req. No.: FR-008:** 
The dashboard should depict the origin location of individuals. This is where an individual originated from in Canada or outside the country to be able to track their previous location. Origin location should be recorded as the city and province/territory of origin. 
* **Req. No.: FR-009:** 
The dashboard should enable filtering by each demographic data category. When a particular demographic category is selected on the dashboard, the rest of the demographics should be filtered to represent the exact population belonging to that demographic criteria. 


**User:** City Councilor 

**Category:** Housing Status

* **Req. No.: FR-010:** 
* The dashboard should display the number of people who are known to be housed and unhoused to help understand the severity of the problem. 
The visualization should display the aggregated number for each city. 

* **Req. No.: FR-011:** 
* The dashboard should track the retention rate of housed individuals in rental housing. The retention rate is calculated as = number of tenants that move out over 12 months/ number of housed in that housing type in a year x 100%. The visualization should specify the retention rate per type of housing for each year.

* **Req. No.: FR-012:** 
* For each housing type, the dashboard should provide insights into types of housing amenities that are best meeting people’s needs, helping maintain the most effective facilities. Housing amenities should include housing supports, furniture, food, technology, disability, addiction support etc. They should be categorized based on the housing amenities. 

* **Req. No.: FR-013:** 
The dashboard should track accommodation types to enable people with disabilities to overcome physical, technological, or informational barriers in housing. Aligned with Canadian standards, following types of accommodation are required: physical accommodation; communication accommodation; assistive accommodation through technological and human support; procedural accommodation through flexible work /educational schedules and alternate formats. Reference: https://www.canada.ca/en/employment-social-development/programs/disability/arc/reference-guide.html#h2.3-h3.1

* **Req. No.: FR-014:** 
* The dashboard should track the average duration of stay in rental and permanent housing units for each year. Duration of stay is calculated for an individual by using the start date and end date of an occupancy for a housing type, and taken as an average over the total number of individuals.

* **Req. No.: FR-015:** 
* The dashboard should track the reasons why people lost their housing (e.g., non-payment of rent, disturbing other tenants, damage, persistent late payment, illegal activity, overcrowding, ceases to qualify for subsidized housing, inability to pay bills, substance abuse) and indicate how many individuals lost housing under each reason.


**User:** Housing Case Manager 

**Category:** Housing Status

* **Req. No.: FR-016:** 
* The dashboard should provide access to client housing status (housed and unhoused) and the number of individuals for each type of housing status. 

* **Req. No.: FR-017:** 
* The dashboard should track the in and out status of shelter clients to identify the number of individuals booked in the shelter per year. Clients’ in or out status is calculated using the start date and end date of an occupancy for the housing type called ‘shelter’ and other 'types of shelters' such as emergency and women's shelters. 

* **Req. No.: FR-018:** 
* The dashboard should track housing locations with the city and province/ territory and associated landlord details (including landlord name, address and contact number) to prevent over-saturation and aid decision-making. 

* **Req. No.: FR-019:** 
* The dashboard should display permanent housing and rental housing unit prices for each city to provide insights into the housing market. 

**User:** Housing Case Manager 

**Category:** Programs and Services

* **Req. No.: FR-020:** 
* The dashboard should track a client’s success in Support Program areas such as reduced alcohol use, decreased overdoses, life satisfaction, and overall wellbeing for public reporting and changing perceptions of homelessness. The success is evaluated on a rating assigned to their progress in the program, after completion. 

* **Req. No.: FR-021:** 
* The dashboard should display the status of individuals / households in a occupied housing unit for outcome reporting to funders. The housing status outcome should be recorded as stable, in housing support, at risk, unstable, or inactive. Inactive individuals are those without a status update. 

* **Req. No.: FR-022:** 
* The dashboard should track all support services offered (e.g., technology, housing support, ID and documentation, employment, education, food) by shelters and housing providers used by clients in one centralized location.  

* **Req. No.: FR-023:** 
* The dashboard should provide features to analyze program statistics and success rates for reporting to the City and Funders. The programs include physical health support, mental health support, addiction support, and wellbeing support. These programs should be assigned measurable statistics.

* **Req. No.: FR-024:** 
* The dashboard should allow tracking of financial data by each organizations (i.e. shelter, housing providers), such as spending on food and beverages, technology, furniture supplies, support services, health and wellness, education, employment, clothing and personal items, financial assistance, reintegration support and other resources, for inclusion in City and Funder reports. 


**User:** The Analyst

**Category:** Housing Information Tracking

* **Req. No.: FR-025:** 
* The dashboard should allow housing providers to track vacancies at the unit level (e.g., Unit 304). For this purpose, the system must automatically feed vacancy data into the waitlist system for real-time updates. 
The vacancy status should be displayed as occupied, vacant, under maintenance.

* **Req. No.: FR-026:** 
* The dashboard should track and display rent data for various types of affordable housing units set at 70-80% of the average market rent. The system must calculate and display a comparison between actual rent and market rent, separately. 

* **Req. No.: FR-027:** 
* The dashboard should track and display client eligibility data for supportive housing programs by means of an individual's housing application and registry application. The dashboard should display the number of individuals who are eligible for housing under each application for each year.

* **Req. No.: FR-028:** 
* The dashboard should maintain a client’s eligibility history and record interactions for each year. These individuals have a housing application in place or have applied to the registry and have a registry ID. 

* **Req. No.: FR-029:** 
* The dashboard should allow program managers to track key performance indicators related to client interactions across various programs. The system should allow the collection of outcome data on programs and services. 

* **Req. No.: FR-030:** 
* The system dashboard should support real-time updates to the demographic data displayed on the dashboard to ensure all data is up to date. 


## Non-Functional Requirements


Req. No. | Category | Requirement
-- | -- | --
NFR-001 | Confidentiality | An individual’s personal information including ID and SIN Number should not be captured by the system.
NFR-002 | Confidentiality | An individual’s marital status, housing history, eviction reasons, employment status should not be personally identifiable.
NFR-003 | Privacy | The system should destroy an individual’s personal data after a specified period as per the Canadian Privacy Laws. Refer to - https://www.canada.ca/en/government/system/digital-government/digital-privacy-playbook/when-keep-delete.html
NFR-004 | Confidentiality | The system should provide access to sensitive data about victims of domestic abuse, only to a specific group of people at the high supervisory level of the organization. Only a small group of people should be able to view and access this information.
NFR-005 | Confidentiality | The system should capture only the data that is required for decision makers in Funding entities such as Government (Municipal, Provincial and Federal) and Housing Providers.
NFR-006 | Confidentiality | The system should query and display sensitive data in an aggregate manner to avoid personal identification of a person.
NFR-007 | Confidentiality | The system should not be able to reverse engineer aggregated data to view sensitive individual data.
NFR-008 | Confidentiality | The system should not share the data of birth of an individual or a specific date related to the individual’s personal data. Rather the age or age ranges are shared.
NFR-009 | Consent Management | An individual should provide consent to share their information or file with the DASH system. The consent should be implicit or explicit depending on the data handled.
NFR-010 | Security | The system should collect housing data that is only mandated by the province for the purpose of housing individuals.
NFR-011 | Security | Each person inputting and accessing an individual’s data should have a separate username and password to login and access data.
NFR-012 | Security | The system should be able to track who accessed what data and on which date and time, in an audit trail.
NFR-013 | Security | The system should add an additional layer of security to be able to access authorized data, by whitelisting own IP addresses from authorized physical locations, networks and computers.
NFR-014 | Data Quality | The system should ensure data quality to ensure accurate decision making. This can be achieved by cleaning, scrubbing and transforming information. For example, fix spelling mistakes, missing data, outliers, user input errors, duplicate clients etc.
NFR-015 | Data Quality | The system should reduce the loss of data from planned or unplanned events.
NFR-016 | Data Quality | The system should maintain only the data that is required for decision making and not additional that do not aid decisions.
NFR-017 | Data Quality | The system should capture and store the exact data that is required for specific analysis to aid decisions.
NFR-018 | Data Quality | The system should capture and maintain real-time data.
NFR-019 | Usability | The system should enable automated, drillable charts and graphs for demographics
NFR-020 | Usability | The system should be easily learnable in less than an hour and aided by visualizations which are self-explanatory with appropriate chart titles, legends, and named axes.






--