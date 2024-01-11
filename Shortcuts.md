Shortcuts is a simple bookmarking feature (not to be confused with
the [actual bookmarks](./Bookmarks) feature.)

It will normally show up on the left-hand side of your desktop screen, or as an icon in top on
mobile devices.

It has a very simple API and makes it easy to add, remove, reorder and get some basic status for
unread counts.

Getting a List of Your Shortcuts
--------------------------------

```JavaScript
import { getShortcuts } from 'gablib/gablib.js';

const result = await getShortcuts(loginObject);
```

The resulting object on `content:` will look something like this:

```json
[
  {
    "id": 123,
    "created_at": "2024-01-01T11:11:00.000Z",
    "shortcut_id": 56,
    "shortcut_type": "group",
    "unread_count": 2,
    "shortcut": {
      /* the object based on type, for example a group object */
    }
  },
  ...
]
```

Clearing Unread Count
---------------------

Notice the `unread_count` property. You can clear it using:

```JavaScript
import { clearShortcutCount } from 'gablib/gablib.js';

const result = await clearShortcutCount(loginObject, '56');
```

Adding a Shortcut
-----------------

To add a bookmark all you need to do is to provide it the type, either group or account, and the id
for that group or account:

```JavaScript
import { addShortcut } from 'gablib/gablib.js';

const result = await addShortcut(loginObject, '1234', 'group');
```

Deleting a Shortcut
-------------------

To delete a bookmark all you need to do is to provide it the shortcut id:

```JavaScript
import { deleteShortcut } from 'gablib/gablib.js';

const result = await addShortcut(loginObject, '56');
```

Reordering The Shortcut List
----------------------------

To change the order in which shortcuts appear you would first obtain the list of shortcuts, then
rearrange the order. Finally, provide a list of only the IDs for the shortcuts in an Array and call:

```JavaScript
import { reorderShortcuts } from 'gablib/gablib.js';

const result = await reorderShortcuts(loginObject, arrayWithShortcutIds);
```

The list will appear in the same order as in the array.
