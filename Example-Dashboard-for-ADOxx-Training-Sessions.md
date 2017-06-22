## ADOxx Training Sessions Dashboard Example  

Here, we try to explain how the dashboard can be set up and deployed using an example of an excel datasource with a sample ADOxx Training session data in order to visualize the data on the dashboard using a few widgets.  

**Requirements**      
**1**. Eclipse IDE with a web application server installed (e.g. JBoss Tomcat web server)  
**2**. ADOxx Development and Modeling environments  

### PROJECT SET-UP  
    I. ADOxx Environment  
On the ADOxx Development Platform:       
**1. _Import KPI library into the ADOxx development environment – (“Library Management” -> “Libraries” -> “Management” -> “Click Import” -> “browse to library file location”)_**  

**a)** ![](https://user-images.githubusercontent.com/29372157/27424177-fc5592ac-56e8-11e7-9236-18997be0b88d.png)    
**b)** ![](https://user-images.githubusercontent.com/29372157/27424250-432dd2d4-56e9-11e7-876a-7554c1c15c8e.png)    
  
  
**2. _Create new user for the imported library – (Go to “User Management” - > “User List” -> “Add” -> enter Username and password -> Click “User group” -> Double click “ADOxx” -> “OK”)_**  
**a)** ![](https://user-images.githubusercontent.com/29372157/27424862-594895a2-56eb-11e7-88bd-e19ad6c13ba0.png)    
**b)** ![](https://user-images.githubusercontent.com/29372157/27424883-701e8584-56eb-11e7-8914-3c0578f71dd7.png)  
    

**3. _Import into the file management the AdoScript file “KPIDashboardUtils.asc” (i.e. script to convert the KPI into a JSON representation required Web interface) – (Go to “Extras” -> “File Management” -> “Import” -> browse to file location and import)_**  
**a)** ![](https://user-images.githubusercontent.com/29372157/27425047-f9a7ca2c-56eb-11e7-8fe2-8affe5f0d088.png)    
**b)** ![](https://user-images.githubusercontent.com/29372157/27425075-12816bde-56ec-11e7-87e0-8c18d52598ad.png)    
    

**4. _Copy the following Adoscript code into the library attributes 'Add ons': - (Go to “Library Management” -> “Settings” -> select the library -> click “Library attributes” -> then click “Add-ons”)_**    
#############################################################################    
ON_EVENT "AppInitialized"
{
    EXECUTE file:("db:\\KpiDashboardUtils.asc")
}

ITEM "Generate Web Dashboard Json" acquisition:"Extras" modeling:"Extras" analysis:"Extras" simulation:"Extras" evaluation:"Extras" importexport:"Extras"
EXPORT_KPI_MODEL_IN_JSON
#############################################################################    
    
On the ADOxx Modeling Toolkit:    
**5. _Open the modeling environment the new user credentials_**    
**6. _Import the “TrainingDaysKPIModel.adl” file provided (this contains a predefined KPI model) – (Go to “Import/Export” -> “Model” -> “ADL Import” -> “Models/Attribute profile”)_**    

![](https://user-images.githubusercontent.com/29372157/27425573-b1d7f3d2-56ed-11e7-8bf4-690f4a23d10e.png)    

***
    
The “TrainingDays-KPI” model comprises of two distinct KPI models on one modeling area. Below are the screenshots of the models:    
#### 3 Goals, 3 KPI, 1 Datasource and 4 Algorithm objects for excel sheet 2
![](https://user-images.githubusercontent.com/29372157/27425799-76c5405a-56ee-11e7-841f-7bfce03f3520.png)    

#### 1 Goals, 2 KPI, 1 Datasource and 3 Algorithm objects for Excel sheet 1
![](https://user-images.githubusercontent.com/29372157/27426841-cb98c4e6-56f1-11e7-8546-959193918a14.png)
    

The KPI model evaluates some data from the participants of the training usually organized by the ADOxx.org team. The data is excel sheet provided by the datasource wrapper with information about number of participants per training in a particular year and details of each participant.    
    
In the first part the model consists of 2 Goals, 3 KPI, 1 Datasource and 4 Algorithm objects which have Notebook attributes of the classes.    
    
Let’s now set the attributes for each one of the instances of the classes.    
***
A. Datasource “Excel sheet 2”    

        i. Double click on the object representation  
![](https://user-images.githubusercontent.com/29372157/27427763-00e25056-56f5-11e7-8faa-73558e9494d5.png)    

       ii. Click on “Configure Fields” to call the java helper class which allows the attribute values to be set
![](https://user-images.githubusercontent.com/29372157/27427773-074bd69c-56f5-11e7-8295-b576867eac4b.png)    

      iii. Set “Dashboard REST Endpoint” with  http://127.0.0.1:8080/dashboard/rest -> Click “Ok”    
![](https://user-images.githubusercontent.com/29372157/27427781-0e50dfa0-56f5-11e7-8182-dcf7595b7179.png)

       iv. Select “excel-datasource” -> Click “Ok”     
![](https://user-images.githubusercontent.com/29372157/27427789-14a7ce40-56f5-11e7-89ad-8c2cfb6a96da.png)    

        v. Fill in configuration parameters to connect and extract data from excel sheet -> Click “Ok”     
![](https://user-images.githubusercontent.com/29372157/27427801-1b907dce-56f5-11e7-836b-3232bcbd27cd.png)    

       vi. Enter User Inputs (if required); for example, excel password or user email, etc. -> Click “Ok” to finish 
![](https://user-images.githubusercontent.com/29372157/27427815-21c4e586-56f5-11e7-9763-1b528c4f47ce.png)     

**Note:** Datasource class attributes will be set as shown below:
![](https://user-images.githubusercontent.com/29372157/27429633-94f10ff8-56fa-11e7-806d-56cd8453bfc2.png)     
     
***
B) The 3 KPI Objects must be configured as shown below (from bottom up)     
     
     KPI 1 (Single session attendance)
![](https://user-images.githubusercontent.com/29372157/27430382-335416f2-56fd-11e7-87fa-ea158703dd00.png)
![](https://user-images.githubusercontent.com/29372157/27430782-be2046ce-56fe-11e7-97f3-a56bcb54c08d.png)    
![](https://user-images.githubusercontent.com/29372157/27430847-016e46d8-56ff-11e7-90fd-25ddf124fc3a.png)    
![](https://user-images.githubusercontent.com/29372157/27430948-5e4e4312-56ff-11e7-8f5b-b7c8e13d54a9.png)
    
     KPI 2 (Yearly attendance)    
![](https://user-images.githubusercontent.com/29372157/27431059-f17d9886-56ff-11e7-8eb9-44eacaf4a64a.png)
![](https://user-images.githubusercontent.com/29372157/27431083-03fb903a-5700-11e7-9e06-785170847ce2.png)
![](https://user-images.githubusercontent.com/29372157/27431087-094e46d6-5700-11e7-828a-c14a9736346c.png)    
    
    KPI 3 (Average yearly attendance)
![](https://user-images.githubusercontent.com/29372157/27431239-a5872540-5700-11e7-9c38-4d5b072db3f3.png)
![](https://user-images.githubusercontent.com/29372157/27431245-aae1bf50-5700-11e7-920d-29b22bffeaa8.png)
![](https://user-images.githubusercontent.com/29372157/27431249-ae7a0140-5700-11e7-96a1-24fe47bdc1d9.png)
!![](https://user-images.githubusercontent.com/29372157/27431259-b618a37a-5700-11e7-9c3d-4d1015f16604.png)

***
C) The 5 Algorithm objects configuration is described as follows:    
    
    Algorithm 1 (Group by year)
![](https://user-images.githubusercontent.com/29372157/27431494-9bd83538-5701-11e7-97b7-8a7a2cc85776.png)
![](https://user-images.githubusercontent.com/29372157/27431500-a02db14e-5701-11e7-9205-8c0567f0768c.png)
![](https://user-images.githubusercontent.com/29372157/27431540-c1b65df2-5701-11e7-953d-2cc78e9dba6b.png)

    Algorithm 2 (Calculate average)
![](https://user-images.githubusercontent.com/29372157/27431701-458dfcac-5702-11e7-924f-4ad9dc141d58.png)
![](https://user-images.githubusercontent.com/29372157/27431727-5cad83d0-5702-11e7-9038-5518bb655803.png)
![](https://user-images.githubusercontent.com/29372157/27431714-50b8998e-5702-11e7-94a8-e67fcbd98fbd.png)    

**Note:**
    The rest of the 3 Algorithms follows the above set ups and can be viewed by double-clicking the object on the model.    
     
***
D) There are 3 Goals to be evaluated in the upper KPI model which required only a goal description to be set usually in a question form.    
**1)** ![](https://user-images.githubusercontent.com/29372157/27432106-b1bdea08-5703-11e7-844c-d7638a14c8fd.png)
**2)** ![](https://user-images.githubusercontent.com/29372157/27432110-b5588646-5703-11e7-8c14-63fe9777b77e.png)
**3)** ![](https://user-images.githubusercontent.com/29372157/27432113-b921816a-5703-11e7-9a96-9f254074d4dc.png)

***
E) The second part of the KPI model consists of 1 Goal, 2 KPI, 3 Algorithms and 1 Excel Data source as depicted in the diagram below.    
In this scenario, the Excel is assumed to be password protected therefore the “userRequiredInputFieldList” value is set with a password variable.    
![](https://user-images.githubusercontent.com/29372157/27432325-9358e13e-5704-11e7-8df2-ec75c0683178.png)

***
F) Now the required JSON file to be provided to the Web Dashboard can be generated and exported. Do this by:    
* **_Click “Extras” on the menu bar -> Click “Generate Web Dashboard JSON”_**
![](https://user-images.githubusercontent.com/29372157/27432343-a47ff182-5704-11e7-970c-8b9004cbc379.png)    
     
* **_Select the model to be exported -> Browse to a location to save exported file_**
![](https://user-images.githubusercontent.com/29372157/27432360-b0069b6e-5704-11e7-9e3b-7a90616631db.png)

***    
    
    II.	Eclipse IDE
1. Import of the Dashboard war file and create new Dashboard project in eclipse.
    * **_Go to “File” -> Click “Import” -> Locate and select “war file” in the wizard_**    
![](https://user-images.githubusercontent.com/29372157/27432904-1e489512-5707-11e7-9440-4dfe609d4926.png)
    * **_Browse and Select the Web dashboard war file_**    
![](https://user-images.githubusercontent.com/29372157/27432923-30c71b96-5707-11e7-858c-df490aade0c2.png)
    * **_Give the project a name, select a runtime environment and click “Finish”_**    

2. Deploy the project on a server    
![](https://user-images.githubusercontent.com/29372157/27432930-39f69b74-5707-11e7-9ebc-c5a705d2d7a5.png)    

***    
    
    III. Web Dashboard JSON model import and visualize KPI widgets    
1. With the dashboard project deployed, enter the url : "http://127.0.0.1:8080/dashboard/dashboard.html#" in your web browser to view the home page.    
![](https://user-images.githubusercontent.com/29372157/27433491-d6526776-5709-11e7-9d09-fb0e9e2c43c8.png)

2. Click the highlighted button to locate and import KPI model export file.    
a) ![](https://user-images.githubusercontent.com/29372157/27433497-de23134c-5709-11e7-9eff-b17599239a74.png)
b) ![](https://user-images.githubusercontent.com/29372157/27433505-e2d87bf2-5709-11e7-88f2-52a62f775a6c.png)    

3. There 3 widgets are provided as shown below. Select any widget to configure and visualize the KPI information as given by the model.
![](https://user-images.githubusercontent.com/29372157/27433811-0dc5b090-570b-11e7-8a8d-3238b9253cb1.png)    
    
***    
## KPI DASHBOARD
    High-level visualization of the dashboard for monitoring and comprehend the data provided below:    

![](https://user-images.githubusercontent.com/29372157/27433875-553b637a-570b-11e7-8b66-9bf0ec657911.png)