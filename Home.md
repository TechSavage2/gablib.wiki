Getting Started With gablib
---------------------------

Make sure you have a registered and active account with the Mastodon site you want to log on to.

Make sure to initialize environmental variables on your
system ([see how-to here](./Authenticating#using-the-default-environment-based-method)).

After npm installing it to your project, test if your env credentials are correct and login is working. You can run the following to test:

```bash
$ node node_modules/gablib/test-login.js
```

If everything went fine you will see "**SUCCESS**" printed to console together with some account
information for your account.

To call API functions then is simply a matter of logging in and use the resulting
`LoginObject` as argument for API calls that require authentication:

Examples
--------

Here you will find useful tips and examples, as well as documentation.

All examples requiring authentications assumes you are already logged in and have already imported
the necessary imports for that, and obtained the `LoginObject`
via `login()`. The examples will only show new imports needed for the example. See Authenticating
below for details.

- [Authenticating](./Authenticating)
- [Statuses](./Statuses)
- [Groups](./Groups)
- [Shortcuts](./Shortcuts)

Misc

- [(De)serializing sessions](./LoginSession)
- [Paginate](./Paginate)

How to add a custom plugin to handle markdown stripping:

- [Plugins](./Plugins)

**Please note** that this package is specifically written to mitigate limitations and changes on
some Mastodon instances (such as Gab), which have non-standard APIs, removed OAuth for custom client
apps, and so forth.

This means this package may not work well with "standard" Mastodon instances, but in those cases you
will probably want to use OAuth/custom apps instead.
