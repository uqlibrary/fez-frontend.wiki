1. Didn't connect VPN
The staging server can only be seen on VPN.

2. Changing hardcoded user cause e2e test fail. 

e.g. change uqresearch to uqstaff in src/mock/index.js

fixRecord cypress test fail. 

3. Personal branch works without specially disabling CORS for Firefox/Chrome/Safari. 
But it might not work on Edge and need to reset the browser to make it work. 

To be continued. 