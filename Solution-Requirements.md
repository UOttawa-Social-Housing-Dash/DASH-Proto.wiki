## Functional Requirements

Req. No. | Category | Subcategory | Requirement
-- | -- | -- | --
FR-001 | Registration and Login | User Access | The dashboard must enable decision makers to register using a username, password, and user type (Councilor, Housing Provider, Analyst), along with their full name, contact number, and verified ID by Q3 2025, and allow them to login securely.
FR-002 | Demographic Information | Age | The dashboard must display individual ages grouped into categories (0-18, 19-34, 35-50, 51-64, 65+, Unknown) by launch date, and update this daily.
FR-003 | Demographic Information | Marital Status | The dashboard must show marital status using Canadian-standard categories (single, married, separated, common law, widowed), with data refreshed weekly. Reference: https://www23.statcan.gc.ca/imdb/p3VD.pl?Function=getVD&TVD=1314707
FR-004 | Demographic Information | Gender | The dashboard must report gender data categorized as male, female, non-binary person, in accordance with Canadian standards, with 100% accuracy. Reference: https://www23.statcan.gc.ca/imdb/p3VD.pl?Function=getVD&TVD=1326727
FR-005 | Demographic Information | Employment Status | The dashboard should visualize employment status (student, worker, open to work, unemployed, retired) with monthly updates.
FR-006 | Demographic Information | Disability Status | The dashboard must categorize disability data based on Canadian definitions (e.g., memory, mobility, vision, etc.), ensuring 100% data validation upon entry.
FR-007 | Demographic Information | Mental Health | The dashboard should include mental health categories (e.g., mood, anxiety, schizophrenia) as defined by Canadian guidelines, with annual updates for accuracy. Reference: https://www.canada.ca/en/public-health/services/chronic-diseases/mental-illness.html
FR-008 | Demographic Information | Origin Location | The dashboard should log each person’s origin (city, province/territory, or country), updating entries within 48 hours of intake.
FR-009 | Demographic Information | Filters | The dashboard must support filtering by demographic attributes, and must reflect real-time filtered results within 2 seconds of selection.
FR-010 | Housing | Housed/Unhoused Count | The dashboard must show the number of housed/unhoused individuals per city with monthly aggregation, for better decision making.
FR-011 | Housing | Retention Rate | The dashboard must display housing retention rate by type, calculated annually using provided formula, with clear visual trendlines for the last 5 years. Formula: Retention rate = number of tenants that move out over 12 months/ number of housed in that housing type in a year x 100%.
FR-012 | Housing | Amenities Effectiveness | The dashboard must analyze housing amenities and their effectiveness using client data, and update this bi-annually. Housing amenities should include housing support, furniture, food, technology, disability, addiction support etc.
FR-013 | Housing | Accessibility Accommodations | The dashboard must track accommodation types with monthly updates, and ensure alignment with Canadian standards. Following types of accommodation are required: hearing aids, service dog, assistive technology, special education, walker, wheelchair, visual aid and other. Reference: https://www.canada.ca/en/employment-social-development/programs/disability/arc/reference-guide.html#h2.3-h3.1
FR-014 | Housing | Duration of Stay | The dashboard must calculate average stay durations in permanent/rental units annually, and show changes year-over-year visually. Duration of stay is calculated using the start date and end date of an occupancy for a housing type and averaged per person.
FR-015 | Housing | Eviction Reasons | The dashboard must summarize reasons for losing housing, with counts per reason refreshed monthly. Reasons include, non-payment of rent, disturbing other tenants, damage, persistent late payment, illegal activity, overcrowding, ceases to qualify for subsidized housing, inability to pay bills, substance abuse.
FR-016 | Housing | Landlord Information | The dashboard should store landlord details (name, contact, address), with verification for data accuracy semi-annually.
FR-017 | Housing | Shelter Status | The dashboard must track shelter in/out statuses with occupancy dates and types of shelters updated in real-time.
FR-018 | Housing | Housing Type and Location | The dashboard must map housing types and locations, with saturation indicators refreshed quarterly.
FR-019 | Housing | Housing Prices | The dashboard should list unit prices per city for both permanent and rental housing, with updates every 3 months.
FR-020 | Programs and Services | Client Success | The dashboard should evaluate program success (e.g., reduced alcohol use, decreased overdoses, and improved well-being) by aggregating post-program ratings semi-annually.
FR-021 | Programs and Services | Housing Outcome | The dashboard should show household statuses (stable, in-housing support, at-risk, inactive, etc.) and refresh data weekly. Inactive individuals are those without a status update.
FR-022 | Programs and Services | Central Service Tracking | The dashboard must track all client-used services in one place updated daily for operational efficiency. This includes technology, housing support, ID and documentation, employment, education, food.
FR-023 | Programs and Services | Program Analytics | The dashboard should provide analytics for program success, with measurable KPIs reviewed quarterly. The programs include physical health support, mental health support, addiction support, and wellbeing support.
FR-024 | Programs and Services | Financial Data Tracking | The dashboard should collect financial data by organization and category (such as spending on food and beverages, technology, furniture supplies, support services, health and wellness, education, employment, clothing and personal items, financial assistance, reintegration support and other resources), reviewed bi-annually for reporting.
FR-025 | Housing Info Tracking | Vacancy Tracking | The dashboard must track unit-level vacancies and feed data to a waitlist system in real-time, with vacancy statuses clearly shown. The vacancy status should be displayed as occupied, vacant, under maintenance.
FR-026 | Housing Info Tracking | Rent Data | The dashboard should show affordable unit rent fluctuations (e.g.; at 70–80% of market rent) and market rent comparison updated quarterly.
FR-027 | Housing Info Tracking | Eligibility Tracking | The dashboard must calculate the number of individuals eligible for supportive housing annually, categorized by an individual's housing application and registry application.
FR-028 | Housing Info Tracking | Eligibility History | The dashboard must retain annual housing eligibility records tied to registry ID with complete timestamped interactions.
FR-029 | Housing Info Tracking | Program KPIs | The dashboard should allow program managers to track KPIs and outcome data related to client interactions across various programs, aggregated monthly.
FR-030 | General | Visualization Standards | Dashboard visualizations should include titles, legends, labeled axes, and readable data labels to ensure clarity and comprehension.

## Non-Functional Requirements




Req. No. | Category | Requirement 
-- | -- | -- 
NFR-001 | Confidentiality | An individual’s personal information including Full Name and SIN Number must not be captured and used by the system. Instead, it should maintain anonymity of individuals. 
NFR-002 | Confidentiality | An individual’s marital status, housing history, eviction reasons, employment status must not be personally identifiable. 
NFR-003 | Privacy | The system must destroy an individual’s personal data after a specified period as per the Canadian Privacy Laws. The duration of storing and accessing such data should be defined by the organization and purged accordingly. Refer to - https://www.canada.ca/en/government/system/digital-government/digital-privacy-playbook/when-keep-delete.html 
NFR-004 | Confidentiality | The system must provide access to sensitive data about victims of domestic abuse, only to a specific group of people at the high supervisory level of the organization. Only a small group of people should be able to view and access this information. 
NFR-005 | Confidentiality | The system must capture only the data that is required for decision makers in Funding entities such as Government (Municipal, Provincial and Federal) and Housing Providers. 
NFR-006 | Confidentiality | The system must query and display sensitive data such as marital status, housing history, eviction reasons, employment status in an aggregate manner to avoid personal identification of a person. 
NFR-007 | Confidentiality | The system must not be able to reverse engineer aggregated data to view sensitive individual data. 
NFR-008 | Confidentiality | The system must not share the data of birth of an individual or a specific date related to the individual’s personal data. The system can instead store and share the age or age ranges of an individual. 
NFR-009 | Consent Management | An individual must provide consent to share their information or file with the DASH system. The consent should be explicit depending on the data handled. 
NFR-010 | Security | The system must collect housing data that is only mandated by the province for the purpose of housing individuals. 
NFR-011 | Security | Each person entering and accessing an individual’s data must have a separate username and password to login and access data. 
NFR-012 | Security | The system must be able to track who accessed what data and on which date and time, in an audit trail. 
NFR-013 | Security | The system must add an additional layer of security to be able to access authorized data, by whitelisting own IP addresses from authorized physical locations, networks and computers. 
NFR-014 | Data Quality | The system must ensure data quality to ensure accurate decision making. This can be achieved by cleaning, scrubbing and transforming information. For example, fix spelling mistakes, missing data, outliers, user input errors, duplicate clients etc. 
NFR-015 | Data Quality | The system must reduce the loss of data from planned or unplanned events, by maintaining a backup of data every 24 hours. 
NFR-016 | Data Quality | The system must capture and store the exact data that is required for specific analysis to aid decisions. 
NFR-017 | Data Quality | The system must not capture and store additional data that do not facilitate decisions. 
NFR-018 | Data Quality | The system must capture and maintain real-time data for decision-making. 
NFR-019 | Usability | The system must enable automated, drillable charts and graphs for demographics. 
NFR-020 | Usability | The system should be easily learnable in less than an hour and aided by visualizations which are self-explanatory with appropriate chart titles, legends, and named axes. 



