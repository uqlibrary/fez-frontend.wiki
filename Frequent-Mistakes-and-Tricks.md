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

In .eslintrc, comment related rule out. 

Changing .eslintrc requires to restart "npm run start:mock" etc.

```
//    "no-unused-vars": [2, {          // http://eslint.org/docs/rules/no-unused-vars
//      "vars": "local",
//      "args": "after-used"
//    }],

```

6. When running front-end against staging backend, to make chrome login works, besides login to https://www.library.uq.edu.au/, also need to 
Untick Secure column for both UQLID and UQLID_USER_GROUP


7. When connecting VPN, http://dev-espace.library.uq.edu.au:3000/ stop working

Use below to verify what's listened:
```lsof -nP -i :3000```

Restart the local server to resolve it, e.g. 

```npm run start:url```

8. Debug mockApi
```
        mockApi.onAny().reply(config => {
            console.log(
                `Request made with method: ${config.method}, url: ${config.url}, params: ${JSON.stringify(
                    config.params,
                )}`,
            );
            return [200, {}];
        });
```

To be continued. 