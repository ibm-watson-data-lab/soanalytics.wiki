* Log in to http://datascience.ibm.com/analytics
* Create a new project named _Stack Overflow analysis_
* Add the _tag analysis_ notebook from URL 
  * URL: https://raw.githubusercontent.com/ibm-cds-labs/soanalytics/master/notebooks/so-tag-analysis.ipynb
  * Open the notebook in edit mode
  * Locate the second input cell and enter the appropriate read-only credentials for the Cloudant SO repository
   ```
    # @hidden_cell
    # Enter your Cloudant host name
    host = '--myhostname--'
    # Enter your Cloudant user name
    username = '--myusername--'
    # Enter your Cloudant password
    password = '--mysecretpassword--'
    # Enter your source database name
    database = '--mydatabasename--'
   ```
* Run the notebook `Kernel` > `Restart & Run all`

* Add the _user analysis_ notebook from URL 
  * https://raw.githubusercontent.com/ibm-cds-labs/soanalytics/master/notebooks/so-who-is-asking.ipynb
  * Open the notebook in edit mode
  * Locate the second input cell and enter the appropriate read-only credentials for the Cloudant SO repository
   ```
    # @hidden_cell
    # Enter your Cloudant host name
    host = '--myhostname--'
    # Enter your Cloudant user name
    username = '--myusername--'
    # Enter your Cloudant password
    password = '--mysecretpassword--'
    # Enter your source database name
    database = '--mydatabasename--'
   ```
* Run the notebook `Kernel` > `Restart & Run all`