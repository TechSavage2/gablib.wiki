All examples requiring authentications assumes you are already logged in and have already imported
the necessary imports for that, and obtained the `LoginObject`
via `login()`. The examples will only show new imports needed for the example.

See [authenticating](./Authenticating) for details.

Obtain a List of Your Membership Groups
---------------------------------------

```JavaScript
import { getMyGroups } from '../src/api.auth.groups.js';

const result = await getMyGroups(loginObject);
console.log(result);
```

You can also set 'minimal' list to true for only id and group title:

```JavaScript
const result = await getMyGroups(loginObject, true);
```
