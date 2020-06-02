By default, your Pizzly's instance does not require an authentication method to access its data. It's great for local development but absolutely not recommended if you plan to use it with production data.

In this guide, you will learn how to secure your Pizzly instance.

## Access your configuration file

1. In the root directory of your Pizzly project, open the `.envrc` file. If you don't have one, you can copy the `.envrc.example` file with this command: `cp .envrc.example .envrc`

2. In that file, heads to the "Secure" section. It should look something similar to this:

```bash
#
# Secure your instance
#
# 1. Secure access to the dashboard
#
export DASHBOARD_USER=""
export DASHBOARD_PASSWORD=""
#
# 2. Secure requests to the API
#
export SECRET_KEY=""
export PUBLISHABLE_KEY=""
#
# 3. Allow or disable requests to the proxy service using a publishable key.
#    FALSE by default to allow request with a publishable key or a secret key.
#    Set to TRUE to only allow access having a valid secret key.
#
export PROXY_USES_SECRET_KEY_ONLY=false
```

## First step, securing access to the dashboard

Your Pizzly dashboard can be protected behind a user & password, using the Basic access authentication method. Here's how to do it:

1. Change the following lines:
```bash
export DASHBOARD_USER="REPLACE-WITH-A-USERNAME"
export DASHBOARD_PASSWORD="REPLACE-WITH-A-SECURE-PASSWORD"
```
_Note: we recommend generating the password with a password manager here._

2. Accept the changes with: 
```bash
direnv allow
```

3. Restart your server for the changes to take effect. Locally, you will have to enter:
```bash
yarn build && yarn start
```

4. Now open the dashboard, you should see something similar to:

<div align="center">

<img src="https://user-images.githubusercontent.com/3255133/81276046-c977a180-9052-11ea-846b-d7190381c803.png" alt="Authentication prompt to access the dashboard" width="500"/>

Enter your user & password to be granted access to the dashboard.

</div>

## Secure requests to the API

Pizzly uses both a `secretKey` and a `publishableKey` to authenticate requests made to the instance. 

* The `secretKey` is used for server-to-server requests (i.e. backend-only)
* The `publishableKey` is used for client-to-server requests (i.e. frontend-only)

To secure all requests, follow these steps:

1. Open the `.envrc` file again
2. Change the following lines:

```bash
export SECRET_KEY="REPLACE-WITH-AN-UNGUESSABLE-KEY"
export PUBLISHABLE_KEY="REPLACE-WITH-ANOTHER-UNGUESSABLE-KEY"
```

3. Accept the changes with: 
```bash
direnv allow
```

4. Restart your server for the changes to take effect. Again, locally, you can enter:
```bash
yarn build && yarn start
```

If you are not sure what to use here, [this Stackoverflow post](https://stackoverflow.com/questions/14412132/best-approach-for-generating-api-key) might be of great help.

## Allow or disallow frontend requests to the proxy service

By default, Pizzly's proxy accepts requests having a valid `secretKey` or `publishableKey`. This means that someone that knows your `publishableKey` can query an API using your Pizzly's instance.

This might feel unsecure, but that key is used only to authenticate the request with Pizzly. The third-party API requires an extra-layer of security with the `access_token` granted during the OAuth-dance.

Still, if you aren't feeling safe to accept frontend requests, you can easily refuse them.

1. Reopen the same `.envrc` config file
2. Set the following option to TRUE:

```bash
export PROXY_USES_SECRET_KEY_ONLY=TRUE
```

3. Accept the changes with: 
```bash
direnv allow
```

4. Restart your server for the changes to take effect. Locally, you can enter:
```bash
yarn build && yarn start
```

## Enable Bearer

Bearer.sh provides an agent that can monitor and shield your Pizzly instance from API failures. For example, the agent will automatically retry a request that fails due to a network issue. You can create your own rules and be alerted when something goes wrong in your Slack, by email and more.

To enable Bearer, follow these steps:

1. [Create an account on Bearer.sh](https://www.bearer.sh/), it's free.
2. Retrieve your secret key [here](https://app.bearer.sh/settings/key).
3. Update the following environment variable:

```bash
export BEARER_SECRET_KEY="..."
```

4. Accept the changes with: 
```bash
direnv allow
```

5. Restart your server for the changes to take effect. Locally, you can enter:
```bash
yarn build && yarn start
```

Each API request will be logged in your Bearer's dashboard, with monitoring, graphs and more. Please note that some features require a paid account.

## What's next?

Now that your Pizzly instance is secured, here are a few guides that might be helpful:

* [Use Pizzly on a JAM stack](https://github.com/Bearer/Pizzly/wiki/TODO)
* [API Authentication schema](https://github.com/Bearer/Pizzly/wiki/Reference-:-API#authentication)