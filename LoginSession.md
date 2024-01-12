You can have the server session and auth data automatically serialized and
deserialized between execution so that you don't have to perform a full `login()`
every time you run your application.

**Note: (de)serialization is currently considered experimental.**

Example usage:

```JavaScript
// First manually instantiate a LoginObject
let lo = new LoginObject();

// Next, set the path to where to store the session data
lo.serializePath = '/home/linux/.config/gablibser';

// Pass the LoginObject to the login() function
lo = await login(lo);
```

You can now use the `LoginObject` as usual. Every time you do a request to the
server gablib will save a new serialized state on a successful response.

If an auth error happens it will automatically try to first refresh the session.
If that fail it will attempt to do a full login again (_note: this last paragraph
is currently not implemented._)

Manual (De)Serializing
----------------------

You can also serialize and deserialize sessions manually by calling:

```JavaScript
loginObject.serialize(filepath);
const loginObject = loginObject.deserialize(filepath); // null if failed
```
