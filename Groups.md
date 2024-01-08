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

Create a New Group
------------------

You can create a new group by calling `createGroup()` with a `LoginObject` and a JSON configuration.

The `coverImage` property can be either a string with a path to an image file, or a `Buffer`
or `TypedArray` or a view preloaded with the image data. In the latter case you need to also provide
a `filename` property (wo/ path).

Tip: To get a list of valid group categories you can use the
`getGroupCategories()` call.

The properties are optional except from `title` and `groupCategoryId`. If not provided they will use
default values.

Note that default for `isPrivate` is `true`.

```JavaScript
import { createGroup } from './src/api.auth.groups.js';

const result = await createGroup(loginObject, {
  title           : 'My Group',
  description     : 'My group is the best.',
  isPrivate       : true,
  isVisible       : false,
  isAdminsVisible : false,
  isMembersVisible: false,
  isMediaVisible  : true,
  isLinksVisible  : true,
  isModerated     : true,
  password        : 'secret',
  allowQuotes     : false,
  groupCategoryId : 2, // Sports in this example
  coverImage      : '/path/to/cover.jpg',
  filename        : 'cover.jpg' // only needed for when coverImage is a Buffer
})
```

Edit an Existing Group
----------------------

Editing a group you own is similar to creating one, with one key differences:

You need to provide an object for the group you want to edit. You can obtain it by
calling `getGroup()` with the group ID.

Then provide the properties you want to change.

```JavaScript
import { getGroup, editGroup } from './src/api.auth.groups.js';

// get a group object for my group
const group = await getGroup(loginObject, '123');

const result = await editGroup(loginObject, group.content, {
  description: 'My group is **absolutely** the best.',
  isPrivate  : false,
  isVisible  : true,
  coverImage : '/path/to/new-cover.jpg'
})
```
