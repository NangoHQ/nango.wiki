For the developers previously using [Bearer.sh](https://www.bearer.sh)'s legacy client, this guide explains how to migrate to Pizzly as smoothly as possible.

## New callback URL

Bearer proposed a unique callback URL to handle OAuth dance for you:

```
https://int.bearer.sh/v2/auth/callback
```

With Pizzly, as it's a self-hosted solution, the callback URL will change based on where the Pizzly instance is running. 

For development purpose, the new callback URL is now:
```
http://localhost:8080/auth/callback
```
On production, the callback URL is automatically determined based on the request's hostname. To confirm you are using the right callback URL, try to connect to an API from the dashboard. You can also force the callback URL to use by editing the `.envrc` file and setting the environment variable `export AUTH_CALLBACK_URL="..."`

## New JS library
If you were using `@bearer/js`, find below a comparison with Pizzly:

| Topic                       | @bearer/js                                                      | Pizzly                                                                   |
| --------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Installation                | `npm install @bearer/js`                                        | `npm install pizzly-js`                                          |
| Initialization              | `const bearerClient = bearer('BEARER_PUBLISHABLE_KEY')`         | `const pizzly = new Pizzly('PUBLISHABLE_KEY', 'https://pizzly.example.org')` |
| `.connect()`                | `bearerClient.connect('github')`                                | `pizzly.connect('github')`                                               |
| `.connect()` with an authId | `bearerClient.connect('github', { authId })`                    | `pizzly.connect('github', { authId })`                                   |
| `.connect()` with a setupId | `bearerClient.connect('github', { setupId })`                   | `pizzly.connect('github', { setupId })`                                  |
| `.connect()` with both      | `bearerClient.connect('github', { setupId, authId })`           | `pizzly.connect('github', { setupId, authId })`                          |
| Integration's instance      | `const github = bearerClient.integration('github')`             | `const github = pizzly.integration('github')`                            |
| Proxy (GET)                 | `github.get('/')`                                               | `github.get('/')`                                                        |
| Proxy (POST)                | `github.post('/', { body: {} })`                                | `github.post('/', { body: {} })`                                         |
| Proxy with a setupId        | `github.setup(setupId).get('/')`                                | `github.setup(setupId).get('/')`                                         |
| Proxy with an authId        | `github.auth(authId).get('/')`                                  | `github.auth(authId).get('/')`                                           |
| Proxy with both             | `github.setup('').auth('').get('/')`                            | `github.setup(setupId).auth(authId).get('/')`                            |
| Configurations              | `bearerClient.invoke('github', 'bearer-setup-save', { setup })` | Not supported, use the API instead                                          |