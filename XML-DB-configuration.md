## DB structure
|             | Policies per community         | Status per community  |
| ----------- | ------------------------------ | --------------------- |
| Permissions |                                |                       |
| Tables      |                                |                       |
|             |                                |                       |
|             |                                |                       |
|             |                                |                       |

This structure allows to implement a workflow where each community can view and edit just its own policies and check their status without the possibility to alter it. At the opposite a B2SAFE system administrator can update the status of a policy, but can not alter the policy definition itself.

This approach is suitable to support the following flow:
<img src="https://raw.githubusercontent.com/wiki/EUDAT-B2SAFE/B2SAFE-DPM/images/DPM-workflow0.png" width="800">