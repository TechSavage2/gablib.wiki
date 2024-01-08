All examples requiring authentications assumes you are already logged in and have already imported
the necessary imports for that, and obtained the `LoginObject`
via `login()`. The examples will only show new imports needed for the example.

See [authenticating](./Authenticating) for details.

Posting a Status To Your Own Home Timeline
------------------------------------------

Obtain the `LoginObject` using one of the methods listed
in [Authenticating](https://github.com/TechSavage2/gablib/wiki/Authenticating), then:

```JavaScript
import { postStatus } from './api.auth.statuses.js';

const result = await postStatus(loginObject, 'Hello, world!');
// result.ok = true. result.content JSON of the posted Status
```

Posting a Status To a Group
---------------------------

To instead post a status to a group that you are member of:

```JavaScript
import { postStatus } from './api.auth.statuses.js';

const result = await postStatus(loginObject, 'Hello, world!', {
  groupId: '12345'  // a valid groupId 
});
```

You can obtain a list of groups you are member of using the
[getMyGroups()](https://github.com/TechSavage2/gablib/wiki/Groups#obtain-a-list-of-your-membership-groups)
method.

Adding a Poll To a Status
-------------------------

Add a poll using either the `Poll` object, or manually defining one using JSON.

```JavaScript
import { postStatus } from './api.auth.statuses.js';
import { Poll } from './src/obj/Poll.js';

const result = await postStatus(loginObject, 'What\'s the best option?', {
  poll: new Poll([ 'Option 1', 'Option 2', 'Options 3' ])
});
```

Posting a Private Status To Home Timeline
-----------------------------------------

Set the `visibility` option. You can import `enumVisibility` from `src/enums.js`
if you're unsure of the various options:

```JavaScript
import { postStatus } from './api.auth.statuses.js';

const result = await postStatus(loginObject, 'This is a private post.', {
  visibility: 'private'
});
```

Posting a Comment To a Status
-----------------------------

The process is the same as above, just add a `replyId` property set with a parent status or comment
ID.

```JavaScript
import { postStatus } from './api.auth.statuses.js';

const result = await postStatus(loginObject, 'This is a comment.', {
  replyId: '123456789'  // a valid Status or Comment parent ID
});
```

Adding Attachments To a Status
------------------------------

Uploading attachments is done before posting a Status. The argument can be a preloaded Buffer
object, or a string holding a path to a file.

_Note: A Mastodon site can limit what kind of file you can upload, so check with them first._

The attachments are given as an array to the `attachments` property in the options object.

When you provide attachments a text body is not required as it otherwise is.

You can use the following to upload one or several attachments.

A single attachment:

```JavaScript
import { postStatus, uploadMedia } from './src/api.auth.statuses.js';

const attachment = await uploadMedia(loginObject, pathOrBuffer);
// Post Status with attachments

const result = await postStatus(loginObject, 'Look at this image!', {
  attachmentsIds: [ attachment.content.id ]
});
```

For multiple attachments it's recommended to upload them asynchronous/in parallel. You can use
the `Promise.all()` method to handle this:

```JavaScript
const attachments = await Promise.all([
  uploadMedia(loginObject, '/path/to/file1.jpg'),
  uploadMedia(loginObject, '/path/to/file2.png'),
  uploadMedia(loginObject, '/path/to/file3.mp4')
]);

// extract media Ids (removing failed ones), todo: handle errors
const attachmentIds = attachments
  .filter(e => e.ok)
  .map(e => e.content.id);

// post message with attachment ids as an array
const result = await postStatus(loginObject, 'Take a look at these files:', {
  attachmentsIds: attachmentIds
});
```

Getting a Single Status
-----------------------

To get a single Status simply obtain the ID of the Status:

```JavaScript
import { getStatus } from './api.auth.statuses.js';

const result = await getStatus(loginObject, '1234567890');
// result.content, if result.ok = true
```

Editing a Post
--------------

Editing a post is just like posting a message, but with the `editId` property set at the options
object.

```JavaScript
import { postStatus } from './api.auth.statuses.js';

const result = await postStatus(loginObject, 'This post has been edited.', {
  editId: '1234567890'  // ID of the post you own that you want to edit
});
```

If you want to use the original content you would first obtain that post using
[`getStatus()`](#getting-a-single-status).

_Note: You need to either own or have admin rights to edit a Status._

Editing a Post With Attachments
-------------------------------

This is the same as [editing a post](./Statuses#editing-a-post). The edit will override any
attachments, so it's important to first obtain the original attachment Ids for the post and supply
them back when posting. You can do this using [`getStatus()`](#getting-a-single-status).

Likewise, you can add and remove attachments simply by editing the attachment Ids Array. Then post
as [usual](#adding-attachments-to-a-status) but with the `editId`
set in the option object.

_Note that there is no delete method for attachments themselves. They become orphaned files on the
server and will have to be cleaned up by the maintainers of that server._

Deleting a Status
-----------------

Obtain the Status ID from the post you want to delete, then call:

```JavaScript
import { deleteStatus } from './api.auth.statuses.js';

const result = await deleteStatus(loginObject, '1234567890');
// result.ok, but result.content will be null
```

_Note: You need to either own or have admin rights to delete a Status._
