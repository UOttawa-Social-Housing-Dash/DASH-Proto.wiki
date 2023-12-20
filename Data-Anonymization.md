# Overview
- [Hash Function Requirements](#hash-function-requirements)
- [Data Anonymization requirements](#data-anonymization-requirements)
- [Limitations](#limitations)
- [Canadian data governance frameworks from information providers](#canadian-data-governance-frameworks-from-information-providers)
  * [Canada-wide](#canada-wide)
  * [Provincial](#provincial)

# Hash Function Requirements 

1. The hashing function must handle variability in input data, such as common misspellings or variations in name recording, especially relevant in homelessness data collection.
2. It should produce unique IDs for each person, avoiding the situation where two different people result in the same computed ID.
3. The function must prevent the recovery of the initial value parameters, including protection from statistical attacks, potentially requiring the use of multiple keys.
4. The hashed ID should be computed at the source before transmission, meaning organizations cannot simply send data files but need to run a process first.
5. Address secure computation methods to ensure that the protection of pseudonymous data is upheld and no direct access to sensitive data is possible during analytical processes.
6. Manage the cryptographic keys under both basic and strong pseudonymization, including storage, handling, and potential destruction protocols to ensure irreversibility when required.
7. The data sent to DASH should be encrypted and transmitted using a secure protocol.
8. Data stored in the database should be encrypted.
9. The comparison between two IDs must be efficient enough for practical use.
10. The selected hash function is proposed to be NAME+LAST NAME+Month_Year of Birth.

# Data Anonymization requirements

1. Use one-way hashing, format-preserving encryption, or privacy-preserving for linking cross-source data while going through an intermediate source anonymization.
2. Data minimization should be observed throughout to collect only relevant data that could be transformed.
3. Follow privacy laws such as PIPEDA, PHIPA, HIA, or any other local privacy laws that are applicable.
4. Carry out frequent risk assessment of re-identification capabilities and adapt methods and policies accordingly.
5. Provide a holistic approach to anonymization that informs the statistical estimators of identifiability and data transformations directly applied to data.
6. Transmission of secured data, for example, HTTPS, TSL or VPN protocols should be used for keeping the information integrity and confidentiality during data transit.
7. Use strong encryption standards such as AES, Triple DES, RSA to encrypt data stored in a database.
8. Keep detailed audit trails and carry out continuous monitoring to identify any unauthorized access or discrepancies in data management.
9. Ensure stringent access control, implement the principle of least privilege, and establish an adequate incident response for possible data breaches.
10. Use an appropriate risk-based anonymization procedure after conducting an analysis on the potential for identifiability estimates and driving the data transformations required for the access or publication of a data set below the identifiability threshold only for secondary purposes.
11. Data governance framework should establish the ethical use of data with societal perspective and data subject rights.
12. Follow the laws when conducting cross-border or cross-provinces transfers of data among the states.
13. Use homomorphic encryption-based secure computation techniques for analyses while maintaining privacy by leaving underlying source data undecrypted.
14. Delete fields or convert them into tokens, pseudonyms, or fake data. Unique fields can be eliminated using data transformations based on publicly known traits.
15. In the case of cryptographic keys, the storage and usage must comply with basic pseudonymization, while strong pseudonymization requires irreversible destruction of keys in a legal context involving secondary usage.
16. Set up the K-anonymity of the data that ensures that each individual is indistinguishable from at least k-1 other individuals in the dataset. This value will represent the smallest group size in which a data subject's information can be ‘hidden’ to preserve anonymity. a higher K-value is recommended to ensure robust privacy.
17. Follow all ethical and legal standards.

# Limitations

1. Performance BI could be slow on the encrypted database.
2. If data is to be transferred across provincial or national borders, the system must ensure such transfers comply with all applicable laws and maintain the same level of protection as within Canada.
3. A lack of real-time data and the analysis of this data.
4. There is a likelihood of small errors and typos in the collected information, and the proposed hash function should be able to handle this.
5. If DASH operates across all the provinces, it needs to meet all of the provinces and territories' regulations provided above. 
6. Right now we have fake data, so it is really difficult to train the model.
7. We need to fake cross-table constraints - DB forth, and synthetic data does not make sense.
8. People outside of the University of Ottawa do not have access.
9. Power BI cannot support bilingual reports at one time.
10. There is a possibility of missing information for the Hash function, e.g. not everyone can tell the month or year of birth, and the field can be blank.
11. PowerBI dashboard does not have the indicators (the targets against which metrics are assessed) for specific stakeholders.

# Canadian data governance frameworks from information providers

## Canada-wide
1. [Personal Information Protection and Electronic Documents Act (PIPEDA)](https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/) - is the federal privacy law for private-sector organizations. It sets out the ground rules for how businesses must handle personal information during their commercial activity. – will be changed to the [Consumer Privacy Protection Act (CPPA)](https://www.dataguidance.com/opinion/canada-overview-bill-c-27-and-its-proposed-changes)

2. [DND/CAF Data Governance Framework](https://www.canada.ca/en/department-national-defence/corporate/reports-publications/data-governance.html) - a structured approach designed to manage and utilize large amounts of data. It focuses on transitioning data access from a 'need to know' to a 'need to share' basis, emphasizing data integration, orchestration, and interoperability.
 
3. [Canadian Cybersecurity Framework](https://www.cyber.gc.ca/en/education-community/academic-outreach-cyber-skills-development/canadian-cyber-security-skills-framework): Developed by the Canadian Centre for Cyber Security, this framework provides standards and guidelines for organizations to follow in order to protect their systems and data from cyber threats.
4. [The Canadian Tri-Council Policy Statement: Ethical Conduct for Research Involving Humans (TCPS 2):](https://ethics.gc.ca/eng/tcps2-eptc2_2022_introducing-presentation.html) This is important for researchers handling personal data. It provides guidelines for the ethical conduct of research involving human participants, including data governance.
5. [CANASA](https://www.canasa.org/CANASA) - is a national not-for-profit organization dedicated to advancing the security industry. [VK1] 
6. [SCE](https://www.cse-cst.gc.ca/en) – Communication Security Establishment

## Provincial

1. Personal Health Information Protection Act:
 
* Ontario: [Personal Health Information Protection Act (PHIPA)](https://www.ontario.ca/laws/statute/04p03) 
* British Columbia: [Personal Information Protection Act (PIPA)](https://www.bclaws.gov.bc.ca/civix/document/id/complete/statreg/03063_01) for private sectors and the [Freedom of Information and Protection of Privacy Act (FIPPA)](https://www.bclaws.gov.bc.ca/civix/document/id/complete/statreg/96165_00) for public sectors.
* Manitoba: [The Personal Health Information Act (PHIA)](https://www.gov.mb.ca/health/phia/index.html).
* Newfoundland and Labrador: [The Personal Health Information Act (PHIA)](https://www.gov.nl.ca/hcs/phia/).

2. Health Information Act:

* Alberta: [Health Information Act (HIA)](https://www.alberta.ca/health-information-act) 
* Saskatchewan: [The Health Information Protection Act (HIPA)](https://www.saskatchewan.ca/residents/health/accessing-health-care-services/your-personal-health-information-and-privacy).
* Prince Edward Island: [The Health Information Act (HIA).](chrome-extension://efaidnbmnnnibpcajpcglclefindmkaj/https:/www.princeedwardisland.ca/sites/default/files/legislation/h-01-41-health_information_act.pdf)
* Northwest Territories: [The Health Information Act (HIA).](chrome-extension://efaidnbmnnnibpcajpcglclefindmkaj/https:/www.justice.gov.nt.ca/en/files/legislation/health-information/health-information.a.pdf)
* Nunavut: [The Health Information Act](https://gov.nu.ca/health/information/new-public-health-act)
* New Brunswick: [The Personal Health Information Privacy and Access Act (PHIPAA)](https://laws.gnb.ca/en/document/cs/P-7.05).
* Yukon: [The Health Information Privacy and Management Act (HIPMA)](https://yukon.ca/healthprivacy).

3. Quebec Act [An Act Respecting the Protection of Personal Information in the Private Sector and the Health Information Act](https://www.legisquebec.gouv.qc.ca/en/document/cs/P-39.1/20180713).



