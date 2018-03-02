# Definition of a specific data policy  
Creating a policy is done via a web interface. The policies are stored as XML files in an XML database. The steps below describe how to create a policy.

1. Navigate to the [DPM server](https://dpm-eudat.norstore.uio.no/dpm-test5). The site is shibboleth-protected and you will be redirected to the AAI site if you have not already authenticated. You should click 'Authenticate' and confirm the remote service access. You will then be redirected back to the DPM site.
2. If this is your first time accessing the DPM you will be presented with a registration page shown below.
![Registration Page](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/blob/develop/web/images/registration.png)
3. Fill in your details. You will see that your username is currently set to a long string returned from the AAI service that identifies you. Choose the community you wish to register to and select the role you wish to register as (choose “community manager”). The “community admin” role will allow you to approve or reject other community managers that belong to your community. Note: choosing “community admin” for this demo will cause your request to be rejected.
4. Once you have submit your registration request the DPM administrator will evaluate your request and approve or decline it which will result in an email being sent to you.
5. If your request has been approved you should be able to access the Data Policy Manager pages and navigating to the https://dpm-eudat.norstore.uio.no/dpm-test will present you with a page listing your existing policies as
shown below. If you are a new user this list will be empty. Notice that highlighting a policy will result in the actual policy being displayed in the text box below the list.
![List of Policies](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/blob/develop/web/images/listpolicies.png)
6. Click on the “Create Policy” tab at the top of the page. You will be presented with a form for creating your policy. Give your policy a name and choose the correct community (if you belong to more than one community). Click “next” to go the next page. You will be presented with a page for defining the type of management policy want to create as shown below.
![Creating a Policy](https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/blob/develop/web/images/policydefinition.png)
From the “Step” field choose the “replicate” option. Choose a date when wish the policy to be executed from the “When” field. Choosing “immediately” will result in a directive appearing in the policy that it be executed as soon as it's been downloaded. Choosing the “date/time” will result in another field appearing that allows you to choose a cron-like format or an explicit date.
The policy will act on a “source” and produce a “target”. For the source you can choose either a “persistent identifier” (pid), “collection” (as shown) or a "policy". The pid will need to be typed into the text box. The "collection" type is currently configured to be an iRODS collection which is defined by a “hostname” and a “collection path”. Choosing one of the hosts in the hostname will automatically cause the collection path to be filled in. The information on the iRODS systems is obtained from the GOCDB (this will be replaced by the DPMT). The "policy" type enables chaining policies (such as replicate A->B and then B->C), it requires a valid policy unique id to be supplied. Replication policies of the type: A -> B and A -> B + C and A + B -> C are supported.
7. Once you have filled in all the fields clicking “submit” will cause the policy (after confirmation) to be stored in the database. You should now see your policy in the “Manage policy” tab.
8. To access your policies from the command line you will need to contact the DPM administrator for the account. Then you can issue the command to list the policies:
  ```
  $ curl -u <username>:<password> "https://dpm-eudat.norstore.uio.no/BaseX867/rest/policy_community_<community>"
  ```
9. You can access your policy from the command line in the following manner:
  ```
   $ curl -u <username>:<password> "https://dpm-eudat.norstore.uio.no/BaseX867/rest/policy_community_<community>/policy-<identifier>.xml"
  ```
10. Using the XML schema contained in the B2SAFE-DPM git package you can now transform your XML policy into an executable iRODS rule or shell script. If you have iRODS installed you can use the example client command contained in the B2SAFE-DPM/client which downloads the XML policy, transforms it into an iRODS rule, executes the rule and uploads log information to the DPM service. 