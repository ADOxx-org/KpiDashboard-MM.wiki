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

![](https://user-images.githubusercontent.com/29372157/27425799-76c5405a-56ee-11e7-841f-7bfce03f3520.png)
![](https://user-images.githubusercontent.com/29372157/27425727-4351a31c-56ee-11e7-93a7-04bd3e96a323.png)
