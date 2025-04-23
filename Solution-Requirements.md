## Functional Requirements

Req. No. | Category | Subcategory | Requirement
-- | -- | -- | --
FR-001 | Registration and Login | User Access | The dashboard must enable decision makers to register using a username, password, and user type (Councilor, Housing Provider, Analyst), along with their full name, contact number, and verified ID by Q3 2025, and allow them to login securely.
FR-002 | Demographic Information | Age | The dashboard must display individual ages grouped into categories as Child (0-12), Teen (13-17), Young Adult (18-24), Adult (25-49), Older Adult (50-64) Senior (65+), and update this weekly.
FR-003 | Demographic Information | Marital Status | The dashboard must show marital status using Canadian-standard categories (single, married, separated, common law, widowed), with data refreshed every three months. Reference: https://www23.statcan.gc.ca/imdb/p3VD.pl?Function=getVD&TVD=1314707
FR-004 | Demographic Information | Gender | The dashboard must report gender data categorized as male, female, non-binary person, in accordance with Canadian standards, with 100% accuracy. Reference: https://www23.statcan.gc.ca/imdb/p3VD.pl?Function=getVD&TVD=1326727
FR-005 | Demographic Information | Employment Status | The dashboard should visualize employment status (student, worker, open to work, unemployed, retired) with updates every 3 months.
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

Req. No. | Category | Subcategory | Requirement
-- | -- | -- | --
NFR-001 | Privacy & Confidentiality | Privacy in Data Collection | The system must not capture or use an individual’s Full Name and SIN Number at any time in the database, ensuring complete anonymity of users. Compliance should be enforced through automated validation checks at data entry points.
NFR-002 | Privacy & Confidentiality | Data Identifiability | The system must ensure that personally identifiable information, including marital status, housing history, eviction reasons, and employment status, remains non-attributable to any individual, with verification mechanisms implemented.
NFR-003 | Privacy & Confidentiality | Data Retention | The system must automatically delete an individual’s personal data after X years, as per Canadian Privacy Laws (Office of the Privacy Commissioner of Canada, 2014). Data retention policies must be configurable by the organization, with automated alerts before data is purged. Reference: https://www.canada.ca/en/government/system/digital-government/digital-privacy-playbook/when-keep-delete.html
NFR-004 | Privacy & Confidentiality | Data Access Control | Access to sensitive victim information must be limited to a defined group of high-level supervisors, with access control rules configured and reviewed quarterly.
NFR-005 | Data Quality | Relevant Data Capture | The system must only collect the minimum necessary data from providers, aligned with predefined analysis requirements for decision-makers (Municipal, Provincial and Federal Government). Periodic audits must be conducted every 6 months to validate compliance.
NFR-006 | Privacy & Confidentiality | Data Aggregation | The system must present sensitive data (marital status, housing history, eviction reasons, employment status) only in aggregate reports, ensuring that no data points can identify a specific individual.
NFR-007 | Privacy & Confidentiality | Data De-anonymization Prevention | The system must implement technical safeguards (e.g., differential privacy, k-anonymity) to prevent reverse engineering of aggregated data to re-identify individuals, with effectiveness tested bi-annually.
NFR-008 | Privacy & Confidentiality | Personally Identifiable Data | The system must not store an individual’s exact date of birth in any visualizations, reports or exports. Instead, the system must store and share only the individual’s age range (e.g., Child (0-12), Teen (13-17), Young Adult etc. There must be defined policies for review every six months.
NFR-009 | Consent Management | Consent Collection | The system must require explicit, granular consent before sharing any individual's personal data with DASH. Users should provide consent via a checkbox, digital signature, or multi-step confirmation before data is shared. Consent logs must be stored for at least 5 years for compliance audits.
NFR-010 | Security | Data Scope | The system must collect only provincially mandated housing data and no more, validated via monthly field audits.
NFR-011 | Security | User permissions | The system must enforce role-based access control (RBAC), ensuring that: 1) Every user has a unique login ID. 2) Access permissions are assigned based on predefined roles. 3) Audit logs track user activity, showing who accessed or modified data, stored for at least 2 years.
NFR-012 | Security | Audit Logging | The system must maintain a secure audit trail capturing who accessed what data and when, with logs retained for at least 2 years.
NFR-013 | Security | Network Security | The system must restrict access to sensitive data by whitelisting approved IP addresses from trusted physical locations, and enforce network-level controls.
NFR-014 | Data Quality | Data Cleaning | The system must ensure clean, consistent data by implementing automated data scrubbing tools that correct misspellings, duplicates, and input errors upon data entry and during nightly ETL processes.
NFR-015 | Data Quality | Data Backup | The system must perform daily automated data backups with verification checks, ensuring backup recovery time objectives (RTO) within 6 hours.
NFR-016 | Data Quality | Relevant Data Capture | The system must be designed to capture exactly the data attributes required in the database, validated by monthly stakeholder reviews.
NFR-017 | Data Quality | Data Minimization | The system must avoid storing non-decision-critical data, with irrelevant data fields flagged and deprecated during biannual reviews.
NFR-018 | Data Quality | Real-Time Data | The system must capture and display real-time data updates, with latency not exceeding 5 seconds, for use in active decision-making environments.
NFR-019 | Usability | Drillable | The system must provide interactive, self-explanatory visualizations for demographic data, allowing users to drill down into details while maintaining privacy constraints. Graphical elements should be user-friendly, comply with WCAG 2.1 accessibility standards (W3C Web Accessibility Initiative, 2024), and have a response time of less than 2 seconds.
NFR-020 | Usability | Learnability | The system must be learnable within 1 hour through an onboarding interface with self-explanatory visuals, titled charts, clear legends, and labeled axes, verified through usability testing before final release.





