# Enforcement of a data policy

Then it is possible to download all the policies from the DPM Policy DB, which match the filters set in _/opt/eudat/b2safe-dpm-client/conf/config.ini_ n the section _PolicyFilters_:  

    $ cmd/PolicyManager.py -v -c conf/config.ini http  

The client downloads the policies from the host defined in the section _DpmServer_ of the _/opt/eudat/b2safe-dpm-client/conf/config.ini_. The policies are validated against the schema set in the section _Schemas_. The schema is stored in _/opt/eudat/b2safe-dpm-client/conf_.  
The client parses automatically the policies and generates a set of iRODS rules, which reflect the actions defined in the policies. Therefore, for example, given the following policy:  
```
<?xml version="1.0" encoding="UTF-8"?>
<tns:policy xmlns:tns="http://eudat.eu/2013/policy" xmlns:irodsns="http://eudat.eu/2013/iRODS-policy" version="1.0" name="Cineca_first" uniqueid="5439064f-0d3e-4971-8cfe-5bde89d10f8b" author="claudio" community="EPOS" created="1010">
    <tns:dataset xmlns:tns="http://eudat.eu/2013/policy">
        <tns:collection xmlns:tns="http://eudat.eu/2013/policy" id="0">
             <irodsns:site type="EUDAT">CINECA</irodsns:site>
             <irodsns:path>/cinecaDMPZone/home/claudio/datum.txt</irodsns:path>
             <irodsns:resource>cinecaRes1</irodsns:resource>
        </tns:collection>
    </tns:dataset>
    <tns:actions xmlns:tns="http://eudat.eu/2013/policy">
        <tns:action xmlns:tns="http://eudat.eu/2013/policy" name="replication">
            <tns:type xmlns:tns="http://eudat.eu/2013/policy">replicate</tns:type>
            <tns:trigger xmlns:tns="http://eudat.eu/2013/policy">
                <tns:time>08 * * * * 2015</tns:time>
            </tns:trigger>
            <tns:targets xmlns:tns="http://eudat.eu/2013/policy">
                <tns:target xmlns:tns="http://eudat.eu/2013/policy">
                    <tns:location xmlns:tns="http://eudat.eu/2013/policy" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="irodsns:coordinates">
                        <irodsns:site type="EUDAT">CINECA</irodsns:site>
                        <irodsns:path>/cinecaDMPZone/home/claudio/test_dir/datum2.txt</irodsns:path>
                        <irodsns:resource>cinecaRes1</irodsns:resource>
                    </tns:location>
                </tns:target>
                <tns:target xmlns:tns="http://eudat.eu/2013/policy">
                    <tns:location xmlns:tns="http://eudat.eu/2013/policy" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="irodsns:coordinates">
                        <irodsns:site type="EUDAT">RZG</irodsns:site>
                        <irodsns:path>/devRZG/home/claudio#cinecaDMPZone/datum2.txt</irodsns:path>
                        <irodsns:resource>demoResc</irodsns:resource>
                    </tns:location>
                </tns:target>
            </tns:targets>
        </tns:action>
    </tns:actions>
</tns:policy> 
```
The client will create two rules. One is the following iRODS rule:  

    replicate {
        logInfo("DPM Client call to replicate.r");
        logInfo(Source: *sourceNode);
        logInfo(Destination: *destRootCollection);
        logInfo(Destination resource: *destResource);
        logInfo(Policy id: *policyId);
        logInfo("Source path: *sourcePath");
        *recursive = bool("true");
        *registered = bool("true");
        *result = EUDATReplication(*sourceNode, *destRootCollection,*registered, *recursive, *response);
        writeLine("serverLog","Generated replication for policy [*policyId]");
        writeLine("stdout", "{'policyId':'*policyId', 'result':'*result', 'response':'*response'}");
    }
    INPUT *sourceNode="/cinecaDMPZone/home/claudio/datum.txt",*destRootCollection="/cinecaDMPZone/home/claudio/test_dir/datum2.txt",*destResource="",*policyId="5439064f-0d3e-4971-8cfe-5bde89d10f8b"  

And it will execute it via icommand "irule -F", impersonating the author of the policy, who is mapped to a local B2SAFE user thanks to the map file _/opt/eudat/b2safe-dpm-client/conf/usermap.json_:

    {
     "https://unity.eudat-aai.fz-juelich.de:8443/saml-idp/metadata!https://dpm-eudat.norstore.uio.no/eudat/shibboleth-sp!dc78e5ac-42be-4c7b-a931-87f9c7214a72" : "testuser"  
    }  

Once executed, the status (success or failure) of the execution is stored in a file like this:

    $ cat output/response.5439064f-0d3e-4971-8cfe-5bde89d10f8b_1_1_1.json
    {"response": "/CINECA01/home/testfile::/DMPZone/home/guybrush/datum.txt::registered=true::recursive=true", "policyId": "5439064f-0d3e-4971-8cfe-5bde89d10f8b", "result": "true"}

Where result "true" means success.  
At this point it is possible to update the status of the policy execution to the DPM Web DB via the REST interface:

    $ cmd/PolicyManager.py -v -c conf/config.ini update -i 5439064f-0d3e-4971-8cfe-5bde89d10f8b

