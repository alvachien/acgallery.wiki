To deploy this web app on a HTTP server, please follow the steps below:

1. Setup the database instance; 
The repository is built with SQL Server 2016 and has been tested with Azure SQL and SQL Server 2016 both. Ideally the scripts and codes can be used directly with SQL Server Express edition (without testing so far).
 
Please run the script [DBSchema.sql](https://github.com/alvachien/acgalleryapi/blob/master/src/acgalleryapi/Sqls/DBSchema.sql) on the database and ensure the script executed successfully.

If you are using some other databases, like MySql, it's not a huge efforts because the SQL used here can be easily changed to suit the database product.

2. [On Windows] Setup the IIS;
Please ensure the IIS has been installed and configured in your server. 

3. Clone or download this repository;
You need clone or download this repository and build it. 

This repository was written with Visual Studio 2015 and .Net Core 1.0.

The project.json defines the dependence of this project from .Net perspective. The package.json defines the NPM package used. The gulp.js defines all necessary tasks to build up the UI part. 


4. [On Windows] Deploy the ASP.NET Core application to IIS;
Please refer to the [ASP.NET Core Official Documentation](https://docs.asp.net/en/latest/publishing/iis.html).


5. Others

