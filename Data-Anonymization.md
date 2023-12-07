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
16. Follow all ethical and legal standards.

# Limitations

1. Performance BI could be slow on the encrypted database.
2. If data is to be transferred across provincial or national borders, the system must ensure such transfers comply with all applicable laws and maintain the same level of protection as within Canada.
3. A lack of real-time data and the analysis of this data.
4. There is a likelihood of small errors and typos in the collected information, and the proposed hash function should be able to handle this.
5. If DASH operates across all the provinces, it needs to meet all of the provinces and territories' regulations provided above. 
6. Right now we have fake data, so it is really difficult to train the model.
7. We need to fake cross-table constraints - DB forth, and synthetic data does not make sense.
8. People outside of the University of Ottawa do not have access. For example, we cannot report multiple items.
9. Power BI cannot support bilingual reports at one time.
