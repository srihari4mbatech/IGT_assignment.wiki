# Do Airline delay is predictable?

_Have you ever been stuck in an airport because your flight was delayed or cancelled and wondered if you could have predicted it if you'd had more data?_

<img src="https://github.com/srihari4mbatech/IGT_assignment/blob/master/delayed-flight-compensation-741863.jpg" alt="Flight Delayed" width="600" height="400">

**With this model we can predict flight delays with an accuracy of 92% with required data**
***
### Description of Data:
Flight arrival, departure timings of US commercial Airlines for 2008 and 2007 have been used in this analysis. This data contains 19 Airline carriers information.

This data set is available on public domain from 
[web page](http://stat-computing.org/dataexpo/2009/the-data.html). Size of total data is around 1.1GB for 2007 and 2008 and number of features in the dataset are 29.

Details of individual feature:
  * Type of each feature:
<img src="https://github.com/srihari4mbatech/IGT_assignment/blob/master/Pictures/Feature%20details.png" alt='Feature'>

  * Range bounds of important features:

<img src="https://github.com/srihari4mbatech/IGT_assignment/blob/master/Pictures/feature_description_2.png" alt="Describe1">
  * Percentage of Cancelled and non cancelled stare for each carrier:

<img src="https://github.com/srihari4mbatech/IGT_assignment/blob/master/Pictures/Percentage%20of%20cancelled.png" alt="Cancelled Flights">

<img src="https://github.com/srihari4mbatech/IGT_assignment/blob/master/Pictures/Percentage%20of%20non_cancelled.png" alt="Non Cancelled Flights">

### Description of Technology Stack:
  * Python with Pandas, Scipy, Numpy, Matplotlib and TensorFlow
  * Jupyter notebook
  * Google Cloud Platform VirtualMachine with below configuration:
    * 2 N1 High Memory Core processors with 13 GB RAM
    * 70 GB Hard Disk
  * GCP Datalabs environment to connect jupyter notebook to run on Virtual Machine
  * Machine Learning algorithm **DNNRegressor**

### Step by Step Approach to this problem:
  * Download files for 2008 & 2007 to hard disk of virtual machine of data labs: 
     Used bash command "Wget" to load data to local hard disk.
  * Load data of 2007 & 2008 to Pandas Dataframe 



***
### Problems and solutions of assignment:
  Q1. Which carrier performs better?
   * Better performing airline carrier Hawiian Airlines. [Supporting link](https://newsroom.hawaiianairlines.com/releases/hawaiian-airlines-is-most-punctual-airline-in-the-u-s-for-september). 5% of of flights daily average delays are crossing UCL and LCL limits for 2007 and 2008 year calculated. 
   * Worst performing airline carrier is Mesa Airlines. 38% of of flights daily average delays are crossing UCL and LCL limits for 2007 and 2008 year calculated.
   * I have used x_bar and R control charts methodology for each carrier and measured their percentage of delays crossing UCL and LCL, [Wiki Link of this method](https://en.wikipedia.org/wiki/X̅_and_R_chart).
   * I picked 25 samples for each day for the period of 2007 and 2008 and used x_bar and R control method to calculate x_bar mean, UCL and LCL values for each carrier. 

Bar chart of percentages for all the carriers is
<img src="https://github.com/srihari4mbatech/IGT_assignment/blob/master/Pictures/Carrier_performance.png" alt="Carrier Delayed">

  Q2. When is the best time of day/day of week/time of year to fly to minimise delays?
   * Best day of travel is Sunday with less chances of Departure delays and Arrival delays.

<img src="https://github.com/srihari4mbatech/IGT_assignment/blob/master/Pictures/Daily%20Delay%20performance.png" alt="Daily Delayed">

   * Best Month of travel is November to minimise delays.

<img src="https://github.com/srihari4mbatech/IGT_assignment/blob/master/Pictures/Month_Performance.png" alt="Monthly Delayed">

  Q3. Do older planes suffer more delays?
    
   * Used Chi-square test to find do manufacturing year has any dependence on the Departure delays of flights. 
  
   * Calculated frequency of flights with Departure Delay and applied Chi-square test. For this test Null hypothesis is "the delay is independent of year of manufacturing'
   * In this test p value is less than alpha of 0.05, so null hypothesis is rejected. Through this I can confirm Departure delays are not independent of year of manufacturing. So older planes do suffer delays.

  Q4. Can you detect cascading failures as delays in one airport create delays in others? Are there critical links in the system?

   * Through preparing links of travel from one airport to another airport and using mcmc approach we can answer this. But w.r.to availability of time I am attempting other questions.

   Workings of this section are available on the jupyter notebook. [Click to access it](https://github.com/srihari4mbatech/IGT_assignment/blob/master/IGT_Data_Analysis-Updated.ipynb).

***
  Q5. Create a model to predict flight delays?

   * We have to prepare two models one to predict Departure Delay and Arrival Delay. And these models will depend on models build for predicting Carrier Delay, Weather delay, NAS Delay, Security Delay and Late AirCraft Delay. However, I would like to pick one prediction problem, i.e, predicting departure delay and start working as proof of Concept.
   
   * Since we have target parameter its a supervised ML problem and target parameter is continuous numerical value, this belongs to regression problem.

   * I have considered limited features, without running any feature importance checking algorithm (like Decision Trees and random forest Algorithms) as POC of model 'CRSDepTime','CRSArrTime','UniqueCarrier','AirTime','Diverted','CarrierDelay',
'WeatherDelay','NASDelay','SecurityDelay','LateAircraftDelay','Month','DayOfWeek'. 

   * From 2008 data 
       * Cancelled flights information have been removed.
       * Rows which doesn't have DepDelay information also removed.

   
   * For this processed data calculated correlation values:

   **Correlation among features and with target parameter**
<img src="https://github.com/srihari4mbatech/IGT_assignment/blob/master/Pictures/Correlation.png" alt='Correlation matrix'>

   **Correlation matrix for the features considered**
<img src="https://github.com/srihari4mbatech/IGT_assignment/blob/master/Pictures/Correlation_matri.png">
  
   * Split the data as train test data using train_test_split of Scikitlearn 

   * I have used DNNRegressor algorithm from Tensor flow library to prepare a predictive model using machine learning approaches. Using TensorFlow minimises time of removing outliers, scaling of features. 

   *  Parameters provided to DNNRegressor algorithm are:
        * ProximityAdaGradOptimizer with learning rate as 0.05, l1_regularisation as 0.01 to optimise loss function. 
        * Hidden layers as 10,30,30,30,10.
        * Number of steps used in training the model are 2000.
   
   * Calculated Model accuracy score/ r2_score using scikitlearn library are 

<img src="https://github.com/srihari4mbatech/IGT_assignment/blob/master/Pictures/Test_train_results.png">

   Q6. How well does weather predict plane delays?

    * The correlation coefficient between weather delay and Departure delay is ~ 0.276. Which is third highly correlated     
      parameter with Departure Delay. However, I have generated random data for WeatherDelay, to check do predicted delay 
      from model will show how much of correlation. However, when all other parameters/features are kept constant the 
      resulted delay due only Weather Delay is very high and its correlation is 0.96.
   
       Since the generated model doesn't provide direct coefficients between target value and feature like f(x)= x1+x2+x3.    
       We can observe the influence of weatherdelay by generating predicted values. 

<img src="https://github.com/srihari4mbatech/IGT_assignment/blob/master/Pictures/Wealtherdelayipact.png">

   Workings of this section are available on the jupyter notebook. [Click to access it](https://github.com/srihari4mbatech/IGT_assignment/blob/master/IGT_delay_prediction.ipynb).