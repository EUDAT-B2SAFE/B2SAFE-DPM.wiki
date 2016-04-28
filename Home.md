# B2SAFE-DPM wiki
The Data Policy Manager (DPM) tool is a software developed within the EUDAT project.

The DPM consists of a web interface for creating and managing the policies. The policies are defined in an [abstract language](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/tree/master/schema). Client scripts exist that allow users to download the policies and transform them into [executable workflows](https://github.com/EUDAT-B2SAFE/B2SAFE-core/wiki/Workflows).

---------------
Deployment
---------------
For the Web portal see [this readme](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/blob/master/web/README.md) file.
For the client (DPM agent), follow the next steps:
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
    $ rpm -ivh /home/irods/rpmbuild/RPMS/noarch/irods-eudat-b2safe-3.0-0.noarch.rpm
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

---------------
Quick start
---------------

### [Known limits]
### [License]