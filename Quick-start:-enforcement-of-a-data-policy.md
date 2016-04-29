# Enforcement of a data policy

In order to download a policy, locally to a B2SAFE running instance, it is necessary to authenticate the client and the DPM REST admin interface. This is accomplished through the generation of a temporary token:

    $ curl -u c.cacciari@cineca.it:c\@cc\!\@r\! "https://dpm-eudat.norstore.uio.no:9443/token" > token  

The position of this token is a configuration parameter(tokenFile) in _/opt/eudat/b2safe-dpm-client/conf/config.ini_:  
 
    [Logging]
    logfile: file.log
    # supported INFO, DEBUG
    loglevel: DEBUG

    [DpmServer]
    scheme : http
    hostname : <dpm hostname>
    port : <dpm port>
    path : /search/policy
    uploadPath : /policy/log
    tokenFile : <path to token json file>
    tokenPath : /token
    
    [AccountMapping]
    file: <path to user map file>
    
    [Center]
    id: <centre server hostname>
    
    [Community]
    id : <community name>  

Once generated, the token default time to live is 10 minutes.  
Then it is possible to download all the policies from the DPM Web DB, which match the _Center_ and _Community_ tags set in _/opt/eudat/b2safe-dpm-client/conf/config.ini_:  

    $ cmd/PolicyManager.py -t -v -T cli -c conf/config.ini -sp conf/policy.template.xsd http  

The client downloads the policies from the host defined in the section _DpmServer_ of the _/opt/eudat/b2safe-dpm-client/conf/config.ini_. The policies are validated against the schema passed as a command line parameter using the option -sp. The schema is stored in _/opt/eudat/b2safe-dpm-client/conf_.  
The client parse automatically the policies and generate an iRODS rule, which reflects the actions defined in the policies. Therefore, for example, the following policy:  

    <tns:policy xmlns:tns="http://eudat.eu/2013/policy"  
     xmlns:irodsns="http://eudat.eu/2013/iRODS-policy" version="1.0" name="dmp2_replication"   
     uniqueid="75603a52-12fc-453e-8590-24714207b3d7"  
     author="https://unity.eudat-aai.fz-juelich.de:8443/saml-idp/metadata!https://dpm-eudat.norstore.uio.no/eudat/shibboleth-sp!dc78e5ac-42be-4c7b-a931-87f9c7214a72">  
      <tns:dataset xmlns:tns="http://eudat.eu/2013/policy">
        <tns:collection xmlns:tns="http://eudat.eu/2013/policy" id="0">
            <tns:location xmlns:tns="http://eudat.eu/2013/policy" 
                 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="irodsns:coordinates">
                <irodsns:site type="EUDAT">data.repo.cineca.it</irodsns:site>
                <irodsns:path>/CINECA01/home/testfile</irodsns:path>
                <irodsns:resource></irodsns:resource>
            </tns:location>
        </tns:collection>
      </tns:dataset>
      <tns:actions xmlns:tns="http://eudat.eu/2013/policy">
        <tns:action xmlns:tns="http://eudat.eu/2013/policy">
            <tns:type xmlns:tns="http://eudat.eu/2013/policy">replicate</tns:type>
            <tns:trigger xmlns:tns="http://eudat.eu/2013/policy">
                <tns:runonce xmlns:tns="http://eudat.eu/2013/policy"/>
            </tns:trigger>
            <tns:targets xmlns:tns="http://eudat.eu/2013/policy">
                <tns:target xmlns:tns="http://eudat.eu/2013/policy" id="0">
                    <tns:location xmlns:tns="http://eudat.eu/2013/policy" 
                         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="irodsns:coordinates">
                        <irodsns:site type="EUDAT">irods1.rm.ingv.it</irodsns:site>
                        <irodsns:path>/cinecaDMPZone/home/guybrush/datum2.txt</irodsns:path>
                        <irodsns:resource></irodsns:resource>
                    </tns:location>
                </tns:target>
            </tns:targets>
        </tns:action>
      </tns:actions>
    </tns:policy>
