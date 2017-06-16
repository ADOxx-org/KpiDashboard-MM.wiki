# ADOxx KPI WEB DASHBOARD

Generally, a Dashboard is a user interface that allows the user to organize and present information in a way to provide at-a-glance view of KPIs (Key Performance Indicators) with the objective of gauging the overall performance of a department or organization as whole. KPI can be described as a measurable value that shows the effectiveness of achieving some set goals or objectives of a business. With the help of KPIs, organizations are able to evaluate their success at achieving targets at various levels of business.

The ADOxx Web Dashboard is a web-based ADOxx component that gives the user the possibility to create a cocKPIt, using Key Performance Indicators and Goals that helps visualize real time values. The user has a set of configurable widgets which makes it possible to customize their visualizations depending on organization’s set goals and objective.
The dashboard comprises of three main components: the KPI Model, the Web Interface and the DataSource Wrapper.

## KPI MODEL
This is component is based on the Adoxx.org platform which allows for the definition of a meta-model and the creation of an actual model to represent aspects of the KPI required by the dashboard. In defining the meta-model, classes and their relations are created in the Adoxx development platform as well respective class attributes created.


### Classes	
* Goal	
* KPI	
* DataSource	
* Algorithm	

### Relations
* depend_on_goal
* goal_has_algorithm
* evaluated_with_KPI
* has_datasource
* depend_on_KPI


In general, a KPI model consists of:

#### 1. KPI Object
A KPI object which describes the KPI and all its available information such as the value and other information which can be present (for instance, the measured unit of the value or the instant time at which the value was recorded). A KPI is considered as a series of data which can be viewed as a table with at least one column (i.e. the value) and at least one row depending on the availability of the data.

#### 2. Goal Object
The Goal object provides information about how the KPI value is evaluated. The Goal must be specific and dependent on the business model. For example, a Goal can be defined as the threshold that a KPI can attain in order to allow something or a particular value that the same KPI have to assume in order to allow something else. The goals can be grouped based on their behavior or level of business (e.g. operational goals or strategic goals).

#### 3. Algorithm Object
An algorithm object contains all the mechanisms and instructions needed to evaluate a goal or a KPI. This object is required in order to evaluate a goal but can be avoided for a KPI when its datasource return a ready to use dataset. When a datasource return a dataset or a single data that have to be managed in a complex way, an algorithm object have to be associate to the related KPI.

#### 4. Datasource Object
The Data Source object in the end gives the possibility to define how and where the KPI have to be obtained. There will be different Datasource objects each one with its own configuration parameters, like a SQL datasource object that will require the information to connect the database and the query to obtain the data, or an excel datasource with information of the path or url of the excel file and the information of the cells where to get the data, etc. 



The KPI meta-model requires that a KPI object can be connected with only one datasource but the same datasource instead can have multiple KPI connected that will retrieve the data in the same way. A KPI can also be dependent on some other KPIs that will be required in order calculate its value (in such a case a datasource connection can be avoided), and can be associated to one or more goals to evaluate them. 

A goal may also require the result of other goals (that will become its sub-goals) in order to evaluate its status. The goal in order to be evaluated must be associated with an algorithm object while a KPI can be associated to an algorithm in order to operate on complex data returned by the datasource or in order to process the connected KPIs.

Finally, the ADOxx modeling platform allows for a JSON object to be generated out of the KPI model and the output is exported to be provided to the Dashboard core part of the Web Dashboard component. This approach gives the possibility to define a personalized KPI model type that inherits the KPI meta-model and will be recognized as valid model by the dashboard.
