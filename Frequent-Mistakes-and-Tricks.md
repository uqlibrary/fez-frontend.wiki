1. Didn't connect VPN
The staging server can only be seen on VPN.

2. Changing hardcoded user cause e2e test fail. 

e.g. change uqresearch to uqstaff in src/mock/index.js

fixRecord cypress test fail. 

3. Personal branch works without specially disabling CORS for Firefox/Chrome/Safari. 
But it might not work on Edge and need to reset the browser to make it work. 

4. Preview the jest test page:

import { preview } from 'test-utils';

after setup, put below, 
preview.debug();

running from the command line 
npm run jest-preview

then run the test contains preview.debug(), it'll show preview at that point. 

5. To ignore the strict rules to test code easily

In .eslintrc, comment related rule out

```
//    "no-unused-vars": [2, {          // http://eslint.org/docs/rules/no-unused-vars
//      "vars": "local",
//      "args": "after-used"
//    }],

//change error to off to disable prettier errors
"prettier/prettier": "off",

```



To be continued. 