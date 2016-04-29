The current version has the following limitations:
- in the DPM Web interface, in the "Actions" step of the "Create Policy" tab, only the "replicate" action, among all the listed actions, is currently enforced by the client.
- in the DPM Web interface, in the "When" -> "Period" field of the "Create Policy" tab, the "date" option is not supported by the client.  
- in the DPM Web interface, in the "Manage Policies" tab, if you select a policy as "Deactivate" and you click on the "Show Active" button, the policy will keep be listed. And the client will keep downloading it as if it were active.  
- if the session of the DPM Web interface expires, you are not logged out, so you can keep navigating through the web interface, but it will not respond as expected.  
- the client support for the pid, as defined in the field "type" of the sections "Sources" and "Target" of the "Create Policy" tab, is limited to the section "Source".