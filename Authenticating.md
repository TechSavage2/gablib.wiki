Authenticating
==============

Using The Default Environment Based Method
------------------------------------------

When you call `login()` with no argument `login()` will look for the following environment exports
on your local system.

**Linux**

You can place these exports in for example your `~/.profile` file.

```bash
export MASTODON_USEREMAIL='your@mastodon.email'
export MASTODON_PASSWORD='yourSecretPassword'
export MASTODON_BASEURL='https://somemastodon.site'
```

To update the terminal with the exports, run:

```bash
$ . ~/.profile
```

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

You can pass your credentials directly to the `login()` function as an object. Just note that this
is not recommended for hard coding them. Please only this method if you load your credentials from a
database or a credential store.

```JavaScript
import { login } from './src/login.js';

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
