## DB structure
|                 | Policies per community             | Status per community                                 |
| -----------     | ------------------------------     | ---------------------                                |
| **Permissions** | B2SAFE administrator: READ         | B2SAFE administrator: WRITE                          |
|                 | Community manager: WRITE           | Community manager: WRITE                             |
|                 |                                    |                                                      |  
| **Tables**      | community alfa: policy A, policy B | community alfa: policy A's status, policy B's status |
|                 | community beta: policy M, policy N | community beta: policy M's status, policy N's status |
|                 | ...                                |                                                      |

This structure allows to implement a workflow where each community can view and edit just its own policies and their status. At the opposite a B2SAFE system administrator can update the status of a policy, but can not alter the policy definition itself. In [BaseX][1] terminology a database is a set of XML documents. Therefore to reflect the aforementioned structure, it is sufficient to create, in the same BaseX instance, a database for each community assigning writing permissions to the respective community managers.  
However each instance of the web UI and of the client can cope with just a single pair of "databases" (one for policies, one for their status). Hence in front of a single instance of the DB, multiple instances of the web UI and of the client could be required, one for each community. This limit will be removed in the future.

This approach is suitable to support the following flow:
<img src="https://raw.githubusercontent.com/wiki/EUDAT-B2SAFE/B2SAFE-DPM/images/DPM-workflow0.png" width="600">

[1]: http://basex.org "BaseX"