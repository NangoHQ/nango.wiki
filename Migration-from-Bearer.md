## Migration guide

For the developers previously using `@bearer/js`, find below a comparison with Pizzly:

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