# Extracting SSIS Package Projects to Visual Studio Solutions

## Determine Your Starting Point 

### Project Deployed Packages

__Assumption__:  You have an environment with SSIS packages which have been published 
to an Integration Services Catalog on a SQL Server with the _Project Deployment_ method.

#### Setup Working Environment

* Create a folder on your computer or network to hold the `.ispac` file(s)
* If you need a Visual Studio _solution_ for multiple _projects_, create a blank solution
* You'll need an account to connect to the host SQL Server with `ssis_admin` role in the `SSISDB` database

#### Collect the Project(s)

Using SSMS:

* Connect to the SQL Server hosting the SSIS packages and expand it in Object Explorer
* Expand Integration Services Catalog to the project you wish to extract:

![Integration Services Catalog][ssisCatalog]

* Right click the project and click `Export...`
* Navigate to the folder you created above and name the export file, then click `Save`

#### Extract the `.ispac` in Visual Studio

* Open Visual Studio
* If using an existing solution, or a blank one created above, open the solution
    * Otherwise a solution will automatically be created to wrap the project
* In the `Solution Explorer` view, right click the solution
    1. Add > New Project...
    1. Use the filter to find the `Integration Services Import Project Wizard` project template
    1. Name the project (likely same as the project `.ispac` file from above)
    1. Follow the wizard



[ssisCatalog]:https://github.com/willsql4food/acb_kb/wiki/Images/SSIS/ssms-integration-services-catalog.png