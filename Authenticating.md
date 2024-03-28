Using The Default Environment Based Method
------------------------------------------

When you call `login()` with no arguments `login()` will look for the following environment exports
on your local system.

**For Linux and macOS, you can use:**

```bash
export MASTODON_USEREMAIL='your@mastodon.email'
export MASTODON_PASSWORD='yourSecretPassword'
export MASTODON_BASEURL='https://somemastodon.site'
```

Add this in, for example, your `~/.profile` file on Linux (or `~/.bashrc` if you're using Wayland,)
and to the `~/.bash_profile` on macOS.

To update the terminal with the exports, run:

```bash
$ . ~/.profile
```

**Windows (cmd)**

```cmd
setx MASTODON_USEREMAIL "your@mastodon.email"
setx MASTODON_PASSWORD "yourSecretPassword"
setx MASTODON_BASEURL "https://somemastodon.site"
```

Remember to restart the shell for the changes to take effect.


Using Custom Environment Exports
--------------------------------

You can define your custom or additional environment exports using any name for them:

```bash
export ALTEMAIL="myother@email.com"
export ALTPASSWORD="altsecret"
export ALTBASEURL="https://altmastodon.com"
```

You can now pass the names to `login()` like so:

```javascript
const loginObject = await login('ALTEMAIL', 'ALTPASSWORD', 'ALTBASEURL');
```

Using In-Code Credentials
-------------------------

You can pass your credentials directly to the `login()` function as a JSON object. Just note that
this is not recommended for hard coding them. Please only this method if you load your credentials
from a database or a credential store.

```JavaScript
import { login } from 'gablib';

const loginObject = await login({
  userEmail: 'your@mastodon.email',
  password : 'yourSecretPassword',
  baseUrl  : 'https://somemastodon.site'
});
```

Instead, do something like this:

```JavaScript
const credentials = getCredentialsFromSomeDatabase();

const loginObject = await login({
  userEmail: credentials.email,
  password : decrypt(credentials.password),
  baseUrl  : credentials.baseUrl
});
```

Tip
===

You don't have to login each time you want to use the API with authentication.

You can save the `accessToken` from the LoginObject or even serialize the object using
the `lo.serialize()` and `lo.deserialize()`.

You can also manually set the accessToken:

```JavaScript
const lo = new LoginObject();
lo.accessToken = 'current-and-valid-access-token';
```

This should work with most API calls requiring a bearer token. Simply refresh the token using
regular `login()` if the token has expired.
