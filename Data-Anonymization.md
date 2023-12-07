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