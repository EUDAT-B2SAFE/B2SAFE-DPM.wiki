# B2SAFE-DPM wiki
The Data Policy Manager (DPM) tool is a software developed within the [EUDAT project](https://eudat.eu/).

The DPM consists of a web interface for creating and managing the policies. The policies are defined in an [abstract language](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/tree/master/schema). Client scripts exist that allow users to download the policies and transform them into [executable workflows](https://github.com/EUDAT-B2SAFE/B2SAFE-core/wiki/Workflows). Currently the available client is an bridge with the [B2SAFE service](https://eudat.eu/services/b2safe). The service provides a RESTful API to download policies. You can upload a log history of the execution of your policy for audit purposes later.

---------------
Deployment
---------------
For the Web portal see [this readme][1] file.  
For the client (DPM agent) [this readme][2] file.  
 
 follow the next steps:
- clone the b2safe project as any user, NOT root.  
    ```
    $ git clone https://github.com/EUDAT-B2SAFE/B2SAFE-DPM.git
    ```
- go to the directory where the packaging files are:
    ```
    $ cd B2SAFE-DPM/client/packaging
    ```
##### RPM

- create package:
    ```
    $ ./create_rpm_package.sh
    ```
- login as root and install package:
    ```
    $ rpm -ivh /home/irods/rpmbuild/RPMS/noarch/irods-eudat-b2safe-dpm-client_1.0-0.noarch.rpm
     Preparing...                        ########################################### [100%]
     1:irods-eudat-b2safe-dpm-client     ########################################### [100%]
    ```
##### DEB

- create package:  
    ```
    $ ./create_deb_package.sh
    ```
- login as root or use sudo to install package:  
    ```
    $ sudo dpkg -i  /home/irods/debbuild/irods-eudat-b2safe-dpm-client_1.0-0.deb  

    Selecting previously unselected package irods-eudat-b2safe-dpm-client.
    (Reading database ... .... files and directories currently installed.)
    Preparing to unpack .../irods-eudat-b2safe-dpm-client_1.0-0.deb ...
    Unpacking irods-eudat-b2safe-dpm-client (1.0-0) ...
    Setting up irods-eudat-b2safe-dpm-client (1.0-0) ...
    ```  

The package DPM client has been installed in /opt/eudat/b2safe-dpm-client.

---------------
Configuration
---------------
Web server: look [here](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/tree/master/web#deploying-the-dpm).  
Client: look [here](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/blob/master/client/README.md#configuration).  

---------------
Quick start
---------------
Web server: [definition of the policy](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/wiki/Quick-start:-definition-of-a-specific-data-policy)  
Client: [enforcement of the policy for the B2SAFE service](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/wiki/Quick-start:-enforcement-of-a-data-policy)

### [Known limits](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/wiki/Known-limits)
### [License](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/wiki/License)

[1]: https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/blob/master/web/README.md "web readme"
[2]: https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/blob/master/client/README.md "agent readme"