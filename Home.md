#Welcome to the google-app-status wiki!

This script was created to actively monitor Google Apps statuses and provide a proactive notification in case of failure/downtime.  Package dependencies are listed below.  It was built and tested on Windows 10 using JetBrain's PyCharm Community Edition and Python 3.5.

## Dependencies
***

* Selenium (pip install selenium)
* PhantomJS (http://phantomjs.org/download.html)

##Workflow
***

Done:
* Scraping status of Apps Services from http://www.google.com/appsstatus
* Use a dictionary to store service reference
* Iterate through dictionary to check service statuses 
* Replaced print statement with notification command(s) via smtplib
* Created app credentials to allow the script to authenticate to Google's SMTP servers without multifactor authentication.

To-do:

* Test... test... test...... & polish

