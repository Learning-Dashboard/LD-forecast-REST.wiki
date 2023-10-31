# How to Deploy Learning Dashboard Forecasting service
## Requisites
The requisites to deploy Learning Dashboard Forecast Rest are:
* A web server, e.g. Tomcat
* Oracle Java JRE
* MongoDB
* R Server
    * [Download](https://cran.r-project.org/bin/) and install R in the machine where the R server will be deployed. For Linux, version 3.4.4 is recommended, and for Windows, version 3.5.3. For Linux, the libraries libssl and libcurl may be needed to install the R packages, install the corresponding ones for your distro. For Windows, Rtools may be needed.
    * (Optional step) For Linux, the installation of the "prophet" package can be speeded up installing the "rstan" binaries beforehand. [RStan on Linux ( Section "Installing from the repository")](https://github.com/stan-dev/rstan/wiki/Installing-RStan-on-Linux)

## Deployment Steps
The installation package should contain 5 war files and one text file containing some R scripts:
* **qrapids-forescast-rest-X.Y.X.war**
* **TimeSeriesFunctions-X.Y.X.R** 

The steps to deploy the application are the following:

1. Deploy **qrapids-forescast-rest-X.Y.X.war** in your Web Server

2. Copy **TimeSeriesFunctions-X.Y.X.R** to an accesible folder (RSCRIP_FOLDER). **Note**: You can use the APACHE version of the scripts (included in the installation package), including only one forecasting method, or use the GPL version of the scripts containing the complete set of forecasting methods, both available in the [forecast-R_script repository](https://github.com/learning-dashboard/LD-forecast-Rscript)

3. Configure R script file, setting the correponding values in the following application.properties file: <br>
`Rserve.host=<RSERVER IP>`<br>
`Rserve.port=<RSERVER PORT>`<br>
`Rscripts.location=<RSCRIPT_FOLDER>/TimeSeriesFunctions-X.Y.X.R`

4. Installing the required R packages from an R console, depending on the .R script file you have deployed:<br>

5. If you deployed the .R script file (APACHE version) from [LD-forecast-R_script](https://github.com/learning-dashboard/LD-forecast-R_script):<br>
`install.packages("devtools")`<br>
`library(devtools)`<br>
`install_version("prophet", version="0.4")`<br>
`install_version("Rserve", version="1.7-3.1")`<br>
`install_version("mongolite", version="2.7.2")`<br>

6. If you deployed the .R script file (GPL version) from [LD-forecast-R_script](https://github.com/learning-dashboard/LD-forecast-R_script) repository:<br>
`install.packages("devtools")`<br>
`library(devtools)`<br>
`install_version("forecast", version="8.7")`<br>
`install_version("prophet", version="0.4")`<br>
`install_version("Rserve", version="1.7-3.1")`<br>
`install_version("mongolite", version="2.7.2")`<br>
`install_version("forecastHybrid", version="4.2.17")`<br>

7. Now, the R server is ready to be run from the R console:
`library(Rserve)`<br>
`Rserve()`<br>

By default, Rserve will start the server listening on the 6311 port. You can change it if you prefer to use another port with the parameter **port** (and setting the corresponding one in the application property Rserve.port):<br>
`Rserve(port=6312)`

Check if you have the indexes for each product you have configured for the **LD-eval**. The MongoDB collections accessed by this component are indexes containing metrics and factors (see detailed information at [MongoDB Collections](https://github.com/learning-dashboard/LD-learning-dashboard/wiki/Elasticsearch-Indexes))
