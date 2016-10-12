The current version has the following limitations:
- in the web interface, in the "Actions" step of the "Create Policy" tab, only the "replicate" action, among all the listed actions, is currently enforced by the client.
- In the web interface, in the "When" -> "Period" field of the "Create Policy" tab, the "date" option is not  supported by the client.  
- The web interface does not currently have executable actions for the policies (ie you cannot remove or modify the policy once created).
- If the session of the DPM Web interface expires, you are not logged out, so you can keep navigating through the web interface, but it will not respond as expected.  
- the client support for the pid, as defined in the field "type" of the sections "Sources" and "Target" of the "Create Policy" tab, is limited to the section "Source".
- The web interface currently lists all policies regardless of the community you belong to, unless one instance of the web interface is set up for each community (see [XML DB configuration][1])
- The web interface currently does not prevent nonsense datestamps from being entered.

[1]: https://github.com/EUDAT-B2SAFE/B2SAFE-DPM/wiki/XML-DB-configuration "XML DB configuration"