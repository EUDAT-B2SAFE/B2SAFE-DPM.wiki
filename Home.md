# B2SAFE-DPM wiki
The Data Policy Manager (DPM) tool is a software developed within the [EUDAT project](https://eudat.eu/).

The DPM consists of a central service, composed by a web UI and a [XML DB][3], and distribuited agents, implemented through a set of python scripts. The policies are defined in an [abstract language](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/tree/master/schema). Client scripts exist that allow users to download the policies and transform them into [executable workflows](https://github.com/EUDAT-B2SAFE/B2SAFE-core/wiki/Workflows). Currently the available client is an bridge with the [B2SAFE service](https://eudat.eu/services/b2safe). The service provides a [RESTful API][4] to download policies. You can upload a log history of the execution of your policy for audit purposes later.
<img src="https://raw.githubusercontent.com/wiki/EUDAT-B2SAFE/B2SAFE-DPM/images/DPM_architecture2.png" width="800">

The above picture shows the architecture of the Data Policy Manager. The web UI authentication is based on the [Shibboleth][6] protocol and it relies on the [B2ACCESS service](https://eudat.eu/services/b2access), while the authentication with the XML DB and the agent is based on username/password.

#### Roles
**community manager**: the responsible of the data of a community. He defines the policies for his community's data sets and checks their life cycle.  
**service integrator**: the person who need to integrate a third-party service with the DPM. She can rely on the [XML DB API][4].  
**system administrator**: the responsible of a B2SAFE service instance. She downloads the policies whose target are the data sets stored on her B2SAFE service and decides if they can be enforced by the system. She updates periodically the status of the policies and manages their life cycle.  
**service administrator**: the responsible of the central DPM service instance. He maintains the software stack and support the other users and administrators.

---------------
Deployment
---------------
For the Web UI see [this readme][1] file.  
For the XML DB, you can follow the documentation [here][5].  
For the client (DPM agent) [this readme][2] file.  

---------------
Configuration
---------------
#### Web UI
The Web UI is described [here](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/tree/master/web#deploying-the-dpm).  
#### XML DB
The basic configuration is explained in [here][5]. Moreover a specific DPM configuration is described in [DPM specific configuration of the XML DB](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/wiki/XML-DB-configuration).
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

---------------
Usage
---------------
Client: [typical usage pattern](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/wiki/Client-typical-usage)

### [Known Issues](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/wiki/Known-issues)
### [License](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/wiki/License)

[1]: https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/blob/master/web/README.md "web readme"
[2]: https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/blob/master/client/README.md "agent readme"
[3]: http://basex.org "BaseX"
[4]: http://docs.basex.org/wiki/REST "BaseX REST API"
[5]: http://docs.basex.org/wiki/Web_Application
[6]: https://shibboleth.net "Shibboleth"