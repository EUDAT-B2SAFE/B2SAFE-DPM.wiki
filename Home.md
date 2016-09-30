# B2SAFE-DPM wiki
The Data Policy Manager (DPM) tool is a software developed within the [EUDAT project](https://eudat.eu/).

The DPM consists of a web interface for creating and managing the policies. The policies are defined in an [abstract language](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/tree/master/schema). Client scripts exist that allow users to download the policies and transform them into [executable workflows](https://github.com/EUDAT-B2SAFE/B2SAFE-core/wiki/Workflows). Currently the available client is an bridge with the [B2SAFE service](https://eudat.eu/services/b2safe). The service provides a RESTful API to download policies. You can upload a log history of the execution of your policy for audit purposes later.

---------------
Deployment
---------------
For the Web portal see [this readme][1] file.  
For the client (DPM agent) [this readme][2] file.  

---------------
Configuration
---------------
Web server: look [here](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/tree/master/web#deploying-the-dpm).  
#### Client  
The DPM agent can be scheduled periodically relying on the local unix crontab or controlled via iRODS, by using the msiExecCmd iRODS command. 
The typical install path is a subdirectory under the `/opt/eudat/b2safe-dpm-client` and linked in the `iRODS/service/bin/cmd` directory to point to the scripts.

Such a organization would look something like this:
```
 iRODS/server/bin/cmd/runPolicyManager.py -> /opt/eudat/b2safe-dpm-client/cmd/PolicyManager.py 
   
 /opt/eudat/b2safe-dpm-client/cmd
 /opt/eudat/b2safe-dpm-client/conf
 /opt/eudat/b2safe-dpm-client/output
 /opt/eudat/b2safe-dpm-client/rules
 /opt/eudat/b2safe-dpm-client/test

 /var/log/irods
```

Inside the `/opt/eudat/b2safe-dpm-client/conf` directory are three files:  
1) `config.ini`: this file holds center specific properties and should be configured for each center.  
2) `usermap.json`: this file contains the map between the global (EUDAT wide) identity of the user and the local identity on
the center's B2SAFE instance.  
3) `credentials.json`: this file contains the user name and password to connect to the policy DB.

---------------
Quick start
---------------
Web server: [definition of the policy](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/wiki/Quick-start:-definition-of-a-specific-data-policy)  
Client: [enforcement of the policy for the B2SAFE service](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/wiki/Quick-start:-enforcement-of-a-data-policy)

### [Known limits](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/wiki/Known-limits)
### [License](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/wiki/License)

[1]: https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/blob/master/web/README.md "web readme"
[2]: https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/blob/master/client/README.md "agent readme"