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

# Mortality Rate Prediction
1. The first step involves calculating the 'ageAtDeath' feature by subtracting the 'yearOfBirth' from the 'yearOfDeath' for each data point.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/bdce495b-2d71-4219-b1d9-d18f190823f3)
2. Selecting relevant features for the machine learning model, including 'CitizenshipStatus', 'GenderType', 'diverseStatus', and 'yearOfBirth'. Utilizing the OneHotEncoder from scikit-learn to transform categorical variables ('CitizenshipStatus', 'GenderType', 'diverseStatus') into a binary matrix representation. Creating a new DataFrame, 'features_encoded_df', to store the encoded features along with the original 'yearOfBirth' values.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/38e25bee-a9a2-4b82-b05b-b0c0416fe797)
3. Splitting the dataset into training and testing sets using the train_test_split function from scikit-learn, with 80% of the data used for training and 20% for testing.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/7f8e4cc6-25c0-41f4-9a8b-744d6f477548)
4. The code utilizes a linear regression model, chosen for its simplicity and interpretability. The model is trained using the training data (X_train and y_train) using fit.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/57711290-ba1e-488f-b911-16965ca85255)
5. Making predictions on the test set (X_test) using the trained model and storing the results in y_pred. Calculating the Root Mean Squared Error (RMSE) to quantify the difference between the predicted and actual values in the test set. The RMSE provides a measure of the model's performance, indicating the average difference between predicted and actual values. A lower RMSE suggests a better fit of the linear regression model to the data.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/b0b5d7a3-cc38-4535-aa5e-9c0d2b227ed8)

# Wheelchair Analysis and Trends in Future Years
1. Counting the number of individuals in the dataset who require wheelchair assistance as a form of disability support. This is determined by checking the 'disability_support' column for entries containing the term 'Wheelchair' (case-insensitive).
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/e0b3365c-fbb6-45df-8229-1d14db503b60)
2. Summing up the values in the 'wheelchairAccessible' column to determine the total number of units or facilities that currently have wheelchair accessibility.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/d483e066-7d72-45a8-99b9-1cc088f214a2)
3. Next task is to project the potential demand for wheelchair accessibility in the future, considering the aging population and a specified percentage needing wheelchair support. The calculations provide insights into the potential need for additional wheelchair-accessible units over various time frames.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/2b640d8f-012f-4fe0-b88a-d50d0b987176)
4. A graphical representation of the trend is displayed on PowerBI Dashboards, featuring interactive elements facilitated by filters.

# Disability Support Requirement Analysis and Trends in Future Years
1. Utilizing the value_counts() function to count the occurrences of different values in the 'RequiresSupport' column, where 0 typically represents individuals who do not require disability support, and 1 represents those who do.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/7aa20098-7963-40c6-a625-7c223cb6440a)
2. Calculating and updating the projected needs for disability support over different time frames, considering both transitions into and away from support, providing a dynamic view of changing support requirements.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/9eec8fe3-2695-40fc-a3cc-53b59c4862de) 
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/ffb27af3-9772-49fe-8232-f6adab5c835b)
3. A graphical representation of the trend is displayed on PowerBI Dashboards, featuring interactive elements facilitated by filters.

# Housing Preference Trends over Years
Demonstrate the initial steps in analyzing housing preferences over time, particularly focusing on unit types. 
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/0190cb5c-1630-4455-9ec7-374cccb130da)

# Mortality Rate Analysis over Years
Mortality rates are calculated and sorted by the year of death, providing context for the housing data.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/3f41c119-469a-44fc-8700-e9f45449aa7c)

# Supervised Machine Learning - Predicting Stay or Withdrawal
In the realm of supervised learning, a series of models were developed to predict the likelihood of an individual remaining in the system for more than a specified number of years before being allocated housing.

1. Five different predictive models were trained to estimate the duration of stay within the system. 
2. All models underwent a rigorous validation process using a 5-fold cross-validation technique.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/bd43056e-ada6-4e42-aa22-461aab3fd195)
3. The accuracies of each model were carefully evaluated and are illustrated in the accompanying image.
\n ![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/276e569c-4ecb-4aed-ba91-dd913a555472)
4. Among the various models, the Gradient Boosting Algorithm emerged as the best performer based on accuracy metrics.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/64944d39-fd1f-42b5-bfd6-c42503843f27)
5. To gain a deeper understanding of the decision-making process, a decision tree graph of the gradient boosting model was plotted.
![decision_tree_2](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/6c47417d-12ac-4695-9624-d6258bc6f152)
> Note: This visualization aids in comprehending how the algorithm assesses and processes input variables to arrive at predictions.
6. For the Random Forest algorithm, an analysis was conducted to identify which features were most influential in the model's predictions.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/9f5d6ec8-1471-45ea-aca6-19587605da53)
> Note: Understanding feature importance helps in recognizing the key factors that impact an individual’s duration in the housing system.

# Unsupervised Learning 
In the domain of unsupervised learning, a K-means clustering algorithm was utilized to categorize data into two distinct clusters. These clusters represent two different states: 'stay' and 'withdraw'. 

1. The K-means algorithm was trained to form two clusters.
This algorithm operates by partitioning the dataset into 'k' (in this case, 2) clusters. Each cluster is defined by its centroid, which is the arithmetic mean of all data points belonging to that cluster.The centroid functions as a focal point, minimizing the sum of squared distances between it and all points in the cluster.

![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/5d430c9c-044b-42f4-a31c-e3ac9254ada6)

2. The distribution of data within these clusters was plotted to visually understand how the algorithm categorized the data.
This visualization helps in identifying patterns and the nature of data segmentation between 'stay' and 'withdraw' categories.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/7107d297-c44b-4bb0-a227-979bc97ffd88)

![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/efdb0304-bdf9-4bec-9d94-d343652622b2)
> Note: The clusters formed are not effective due to the entirely random nature of the data, resulting in inadequate clustering.


3. To evaluate the model's effectiveness, two completely new examples were introduced.
The algorithm calculated the distance of these examples from each centroid.
Based on these distances, the examples were allocated to the nearest centroid, thereby identifying the cluster to which each example most likely belongs.
This process illustrates the model's ability to categorize new data based on the established clustering parameters.
![image](https://github.com/UOttawa-Social-Housing-Dash/DASH-Proto/assets/56780486/1b46f2e6-5ded-463a-a791-135205d8b8b3)

# Future Directions
Unsupervised learning is particularly suitable in this context as the target variable (e.g., stay or withdraw) is not fixed.
It allows exploration of broader questions, such as how individuals' requirements might change over time or the need for modifications in housing units based on trends in disability support.
Unsupervised learning can offer valuable insights into complex datasets, revealing trends and patterns that might not be immediately apparent in a supervised framework.