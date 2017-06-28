# **ADOxx KPI WEB DASHBOARD**

***
Generally, a Dashboard is a user interface that allows the user to organize and present information in a way to provide at-a-glance view of KPIs (Key Performance Indicators) with the objective of gauging the overall performance of a department or organization as whole. KPI can be described as a measurable value that shows the effectiveness of achieving some set goals or objectives of a business. With the help of KPIs, organizations are able to evaluate their success at achieving targets at various levels of business.

The ADOxx Web Dashboard is a web-based ADOxx component that gives the user the possibility to create a cocKPIt, using Key Performance Indicators and Goals that helps visualize real time values. The user has a set of configurable widgets which makes it possible to customize their visualizations depending on organization’s set goals and objective.
The dashboard comprises of three main components: the KPI Model, the Web Interface and the DataSource Wrapper.  

**ARCHITECTURE**

![](https://user-images.githubusercontent.com/29372157/27329302-05c4f6be-556a-11e7-9024-572287f4addc.png)
***

## KPI MODEL
This is component is based on the ADOxx meta-modeling platform which allows for definition of meta-models and the creation of actual models to represent aspects of the KPI required by the dashboard. In defining the meta-model, classes and their relations are created in the Adoxx development platform as well respective class attributes created.


### Classes	
* Goal	
* KPI	
* DataSource	
* Algorithm	

### Relations
* depend_on_goal
* goal_has_algorithm
* kpi_has_algorithm
* evaluated_with_KPI
* has_datasource
* depend_on_KPI  

A KPI model can then be created on the ADOxx modeling platform with objects of classes and relations.  

**ADOxx Example KPI Model:**  
![](https://user-images.githubusercontent.com/29372157/27332781-338eeb6e-5578-11e7-8031-48d34d868a74.png)  

#### 1. KPI Object
A KPI object which describes the KPI and all its available information such as the value and other information which can be present (for instance, the measured unit of the value or the instant time at which the value was recorded). A KPI is considered as a series of data which can be viewed as a table with at least one column (i.e. the value) and at least one row depending on the availability of the data.

#### 2. Goal Object
The Goal object provides information about how the KPI value is evaluated. The Goal must be specific and dependent on the business model. For example, a Goal can be defined as the threshold that a KPI can attain in order to allow something or a particular value that the same KPI have to assume in order to allow something else. The goals can be grouped based on their behavior or level of business (e.g. operational goals or strategic goals).

#### 3. Algorithm Object
An algorithm object contains all the mechanisms and instructions needed to evaluate a goal or a KPI. This object is required in order to evaluate a goal but can be avoided for a KPI when its datasource return a ready to use dataset. When a datasource return a dataset or a single data that have to be managed in a complex way, an algorithm object have to be associate to the related KPI.

#### 4. Datasource Object
The Data Source object in the end gives the possibility to define how and where the KPI have to be obtained. There will be different Datasource objects each one with its own configuration parameters, like a SQL datasource object that will require the information to connect the database and the query to obtain the data, or an excel datasource with information of the path or url of the excel file and the information of the cells where to get the data, etc. 

***
The KPI meta-model requires that a KPI object can be connected with only one datasource but the same datasource instead can have multiple KPI connected that will retrieve the data in the same way. A KPI can also be dependent on some other KPIs that will be required in order calculate its value (in such a case a datasource connection can be avoided), and can be associated to one or more goals to evaluate them. 

A goal may also require the result of other goals (that will become its sub-goals) in order to evaluate its status. The goal in order to be evaluated must be associated with an algorithm object while a KPI can be associated to an algorithm in order to operate on complex data returned by the datasource or in order to process the connected KPIs.

Finally, the ADOxx modeling platform allows for a JSON object to be generated out of the KPI model and the output is exported to be provided to the Dashboard core part of the Web Dashboard component. This approach gives the possibility to define a personalized KPI model type that inherits the KPI meta-model and will be recognized as valid model by the dashboard.

***
## DETAILED STRUCTURE OF THE KPI META-MODEL
### A.	Classes with Attributes:

***

**1.	DataSource** : abstract class to be used as superclass for all the different types of datasources.  Has attributes “ds_type”,  “ds_config”, “structuredOutput” and “userRequiredInputFieldList”.   
The Datasource is configured automatically by the use a java helper class which helps to set the parameters in order to return data by the specific datasource wrapper module. This is realized by a dialog window for inputting values for each datasource class attribute.
* ds_type: The type of the datasource as the unique name of the datasource wrapper module to use.  With the helper class, the user can select which data source to configure, for instance , a MySQL datasource as shown below:  
![](https://user-images.githubusercontent.com/29372157/27330635-273e73c4-556f-11e7-9f8c-4b7965b50dec.png)

* ds_config: The JSON configuration required by the datasource wrapper module. Configuration could be for different types of Datasources. Configuration helper shown below:     
![](https://user-images.githubusercontent.com/29372157/27330719-777fce46-556f-11e7-9538-9e5867aeb4a2.png)
* structuredOutput: true if the return data is a JSON representing a table, false when return a general output JSON.
* userRequiredInputFieldList: in case user detail(s) is/are required (e.g. email, password). Java helper dialog box for setting any user details is shown below:  
![](https://user-images.githubusercontent.com/29372157/27330867-fb6a6234-556f-11e7-84d4-fd9993dbf93c.png )  


**2.	KPI**: has class attributes “Id”, “Description” and “Fields”
* Id
* Description: detailed description of the KPI
* fields: list of field names as returned by the DataSource or Algorithm instance in a model; indeed we can have other field then the corresponding value, like the field "Instant" that will retrieve the datetime related to when the value has been recorded, or a field "source" that return the entity who generate the value. The fields are used by the dashboard to know the data present inside each KPI.   
The fields have to be generated by the datasource or by the algorithm objects. In case of REST datasource as example the datasource cannot return the fields directly but they have to be generated in the algorithm script that take as input the datasource output and will process it.  
A java helper in this case also helps to configure the KPI by a dialog window as show below:  

![](https://user-images.githubusercontent.com/29372157/27332976-03e08d72-5579-11e7-9ab7-24df12d6f85c.png)

**3.	Goal**: has attributes “Id” and “Description”
* Id
* Description: detailed description of the goal

**4.	Algorithm**: has class attributes “Id”, “Description” and “Code”
* Id
* Description: small textual description of the algorithm implemented
* Code: text area to put JavaScript code. At the beginning should be present a commented part that show all the variables available to be manipulated. These variables in case of association with a KPI, will be related to the data returned by the datasource and the dependent KPI, while in case of association with a goal, will be related to the dependent sub goal and KPI.   
While an algorithm associated with a kpi must return an array of fields values, an algorithm for a Goal must return a status that can be "REACHED", "NOT REACHED", "NOT EVALUABLE" (the last case happen when there are not all the condition to evaluate the goal like expire time not yet reached).

***

### B.	Relations:
* **has_datasource** (KPI-to-Datasource):  a KPI can be connected to maximum one datasource.
* **depend_on_kpi** (KPI-to-KPI):  a KPI can depend on one or many other KPIs.
* **kpi_has_algorithm** (KPI-to-Algorithm): a KPI can be connected to maximum one algorithm.
* **evaluated_with_kpi** (Goal-to-KPI): a goal can require on one or many KPIs to be evaluated.
* **depend_on_goal** (Goal-to-Goal): a goal can depend on one or many other goals.
* **goal_has_algorithm** (Goal-to-Goal): a goal has to be connected to only one algorithm.

***
## KPI DATASOURCE WRAPPER

The datasource wrapper is a Java component that contains several modules used to get data from the different type of datasource. It contains implementation classes for the above mentioned datasources which are exposed through an interface by inheriting methods from the interface.  
It gets as input the type of the datasource and its configuration in a JSON format a provided by the JSON object generated from the KPI model component. The input is recognized by the module and returns a specific JSON with the value returned by the service. Each datasource module should implement an interface which contains methods that will return the module type, a brief documentation for the JSON as input and a method to process the configuration.  

Interface abstract methods:
* **getUniqueName()**: returns the unique name of the component/datasource
* **getDescription()**: returns a JSON object containing a small description of the module in different languages
* **getConfigurationDescription()**:return the configuration JSON required by the module in order to work correctly. This JSON object must contain a JSON object for each parameter needed to be configured and each parameter must contain a JSON object for its description in different languages and a JSON string for passing the value of the parameter (that in this method will be empty).
* **obtainData()**: This method calls the managed service using the provided configuration and returns the service output in a structured way. The configuration JSON as returned by the “getConfigurationDescription” method, but with the value field set. Returns a JSON object representing a table of data when possible, else a general output. In case of the table representation it must containing an array that describe the data columns and an array with a JSON object for each row.
* **isDataStructured()**: Returns true if the obtainData method return a JSON representing a table, false when return a general output JSON

It will return the output in this specific JSON format:

    {  
        columns : ['value', 'instantTime', 'field3']  
        data : [  
            {  
               value : '...',  
               instantTime : '...',  
               field3 : '...'  
           },{  
               value : '...',  
               instantTime : '...',  
               field3 : '...'  
           },{  
               value : '...',  
               instantTime : '...',  
               field3 : '...'  
           }  
       ]  
     }  


For a MySQL module as example, the columns will be the fields in the SELECT query and the data array will contain every row returned. The same idea can be applied to MSSQLServer, SPARQL, Excel sheets and services that return data in a known way.  

In order to support services like REST that are to general to be fixed to a specific output format we provided a specific interface that must return a JSON like this:  

    {  
       dataFormat : '…',  
       data : '…'  
    }  

The main component in either cases will check the correctness of the format of the module output.  
  
## Datasource Wrapper Modules  
The wrapper has available for now 5 modules which allow the user to connect to the particular data source or database and it is implemented by an interface. The module mainly gets the connection parameters, retrieves, and transforms the retrieved data and then return the output in a specific JSON format. The available datasource modules are:  

* **excel-datasource** : is used to connect and extract data from a Excel sheet. Require the parameters: 
    * **file** : url/path of the Excel sheet,
    * **sheet number** : page of the Excel sheet,
    * **password** : (optional) in case the Excel file is password protected,
    * **cells_series** : comma separated list or rage of columns or rows that represent the set or the single cell/s that describe a series of data (e.g.  "1;A" means my dataset is in the column "A" with its name in the row "1" ; "A;2" means my dataset is in the row "2" with its name in the column "A"; "1;A,C-F" means i have 5 dataset in the columns "A" and from "C" to "F" with their names in the row "1"; "A;2,6-4" means i have 4 dataset in the rows "2" and from row 6 to 4, so "2", "6", "5", "4", with their names in the column "A"). Each serie names specified will be available as kpi fields.
    * **cells_values** : is a range that indicate where are the data for each series (e.g. "2-4" means all the data for each serie, supposed to be specified in columns, can be found from the row "2" to "4"; "4" means there is only one value in the row "4" for all the series).

* **mysql-datasource** : is used to connect to a datasource of type MySQL. Require the parameters:  
    * **host** : used to specify the Host,
    * **port** : used to specify the Port Number,
    * **database** : used to specify the Name of Database,
    * **username** : used to specify the Database Username,
    * **password** : used to specify the Database Password,
    * **query** : used to specify the SELECT query to perform. Each SELECT name specified will be available as kpi fields.

* **mssqlserver-datasource** : is used to connect to a datasource of type Microsoft SQL Server and requires the parameters:
    * **host** : used to specify the Host,
    * **port** : used to specify the Port Number,
    * **database** : used to specify the Name of Database,
    * **username** : used to specify the Database Username,
    * **password** : used to specify the Database Password,
    * **query** : used to specify the SELECT query to perform. Each SELECT name specified will be available as kpi fields.
  
* **triplestore-datasource** : is used to connect data from a Triple Store exposing query endpoint. Requires the parameters:
    * **endpoint** : url of the triplestore query service,
    * **sparql_query** : used to specify the SELECT query to perform. Each SELECT name specified will be available as kpi fields.

* **rest-datasource** : is used to get data from a REST service. Parameters to be set are:  
    * **endpoint** : url of the REST service,
    * **method** : POST/GET,
    * **requestedContentType** : e.g. "application/x-www-form-urlencoded",
    * **querystring** : e.g. "?param1=val&param2=val&param2",
    * **postData** : (OPTIONAL) data to post,
    * **additionalHeaders** : (OPTIONAL) Additional headers to append to the request, separated by "\n" (e.g. "Accept: application/json\nAuthorization: Basic YTphQGE=")

The DataSource Wrapper will check the correctness of the format of the module output once it has been returned.



