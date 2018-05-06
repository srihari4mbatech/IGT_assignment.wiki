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

***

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
  * Load data of 2007 & 2008 to Pandas Dataframe.
  * Clean the data and prepare to required level of granularity.
  * Analyse with charts and analytical functions using matplotlib and pandas.
  * Prepare descriptive analysis of the data.
  * Identify target and more important parameters.
  * Prepare data for model ready.
  * Build model and evaluate it.
  * Predict and present the output.
  * Deploy the model and check the performance on various parameters.

***

## Production Deployment of Model:

Using Flask Api micro webframework, we can build REST Api;and generate predicted values from trained model. Then we can display on a Web-platform built on any platform.

Methodology:
   * Start Flask web server, when this get started model gets trained on the provided data.
   * User/Web platform send Rest API request to Flask server.
   * Intern function which has model in it converted json data to be feeded to model.
   * Model uses this information and predicts delay value and sends to web platform.

   **DataFlow Diagram**
<img src="https://github.com/srihari4mbatech/IGT_assignment/blob/master/Pictures/Dataflow_preduction.png" alt="DataFlow Diagram">

Looking forward to your inputs