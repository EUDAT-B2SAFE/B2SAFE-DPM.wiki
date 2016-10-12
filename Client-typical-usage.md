A typical usage of the DPM CLI is described below.  
* The B2SAFE system administrator (SA) lists all the available policies:  
```
$ cmd/PolicyManager.py -c conf/config.ini  list

https://dpm-eudat.norstore.uio.no:/BaseX844/rest/policy/policy_36f02158-dd93-4300-b732-f4b12d971373.xml
https://dpm-eudat.norstore.uio.no:/BaseX844/rest/policy/policy_fc0448a6-a255-48b9-b4d0-d99cbf6a1ea3.xml
https://dpm-eudat.norstore.uio.no:/BaseX844/rest/policy/policy_8c772173-33b3-440b-a5aa-4a8ad3ca5fa7.xml
...
```
* Then SA filters the list according to a specific community and checks the details of each policy:
```
$ cmd/PolicyManager.py -c conf/config.ini list -f community:epos -e

https://dpm-eudat.norstore.uio.no:/BaseX844/rest/policy/policy_fc0448a6-a255-48b9-b4d0-d99cbf6a1ea3.xml
name = Trial1
created = 1474367224
author = https://unity.eudat-aai.fz-juelich.de:8443/saml-idp/metadata!https://dpm-eudat.norstore.uio.no/eudat/shibboleth-sp!dc78e5ac-42be-4c7b-a931-87f9c7214a72
community = epos
version = 1.0
uniqueid = fc0448a6-a255-48b9-b4d0-d99cbf6a1ea3
status = WAITING
checksum = 00bebde3a54791a542ef7a2a05e3300f
                                        
https://dpm-eudat.norstore.uio.no:/BaseX844/rest/policy/policy_8c772173-33b3-440b-a5aa-4a8ad3ca5fa7.xml
name = Second chance
created = 1475158773
author = https://unity.eudat-aai.fz-juelich.de:8443/saml-idp/metadata!https://dpm-eudat.norstore.uio.no/eudat/shibboleth-sp!dc78e5ac-42be-4c7b-a931-87f9c7214a72
community = epos
version = 1.0
uniqueid = 8c772173-33b3-440b-a5aa-4a8ad3ca5fa7
status = WAITING
checksum = 08d020577d1fe8d66955ae5d6e2216ce
```
* Then SA could decide to test the first policy:
```
$ cmd/PolicyManager.py -t -c conf/config.ini http -f uniqueid:fc0448a6-a255-48b9-b4d0-d99cbf6a1ea3
```
The option "-t" will produce a file in the folder "rules", which represents a translation of the policy to iRODS rules, but it is not really enforced. The SA can execute it manually to test it.
* If the SA does not approve the policy, it can let the Community Manager (CM) know, setting its status to "REJECTED":
```
$ cmd/PolicyManager.py -c conf/config.ini update -i fc0448a6-a255-48b9-b4d0-d99cbf6a1ea3 -rej
```
* On the contrary, if the SA approves the policy, it can schedule its enforcement:
```
$ cmd/PolicyManager.py -c conf/config.ini http -f uniqueid:fc0448a6-a255-48b9-b4d0-d99cbf6a1ea3
```
* And then periodically update the status of all the downloaded policies with the following command:
```
cmd/PolicyManager.py -c conf/config.ini update
```