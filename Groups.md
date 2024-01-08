Obtain a List of Your Membership Groups
---------------------------------------

```JavaScript
import { login } from '../src/login.js';
import { getMyGroups } from '../src/api.auth.groups.js';

const loginObject = await login();

const result = await getMyGroups(loginObject);
console.log(result);
```

You can also set 'minimal' list to true for only id and group title:

```JavaScript
const result = await getMyGroups(loginObject, true);
```
