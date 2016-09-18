To deploy this web app on a HTTP server, please follow the steps below:

1. Setup the database instance; 
The repository is built with SQL Server 2016. Ideally the scripts and codes can be used directly with SQL Server Express edition. 
Please run the script [acgallery_scripts.sql](https://github.com/alvachien/acgallery/blob/master/src/acgallery/acgallery_script.sql) on the database and ensure the script executed successfully.


2. [On Windows] Setup the IIS;
Please ensure the IIS has been setup in your server. 


3. Clone or download this repository;
You need clone or download this repository and build it. 
This repository was written with Visual Studio 2015 and .Net Core 1.0.
The project.json defines the dependence of this project from .Net perspective. The package.json defines the NPM package used. The gulp.js defines all necessary tasks to build up the UI part. 


4. [On Windows] Deploy the ASP.NET Core application to IIS;
Please refer to the [ASP.NET Core Official Documentation](https://docs.asp.net/en/latest/publishing/iis.html).


5. Others