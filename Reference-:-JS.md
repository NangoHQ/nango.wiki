Pizzly comes with a JavaScript client, both to connect users and to make requests to an API ([using the proxy mode](https://github.com/Bearer/Pizzly/wiki/Reference-:-Proxy)). To learn about how to use both, have a look to our guide on using Pizzly in a Jamstack. 

## Installation

The JavaScript client for Pizzly can be imported directly in your page:

```html
<script src="https://cdn.jsdelivr.net/npm/pizzly-js@latest/dist/index.umd.min.js"></script>
<script>
  // Initialize Pizzly
  const pizzly = new Pizzly()
</script>
```

Or installed with a package system: 

```bash
npm install pizzly-js
```

```javascript
const Pizzly = require('pizzly-js')

// Initialize Pizzly
const pizzly = new Pizzly()
```

## Usage

There are two main use cases for Pizzly's JavaScript client.


### Connecting to an OAuth based API

The `connect` method lets you trigger an OAuth-dance. On success, it returns the OAuth payload (i.e. `access_token`, `refresh_token`, etc.) that you can use to make authenticated requests to the API.

```js
pizzly
  .integration('github')
  .connect() // Connect to GitHub
  .then(({ authId }) => console.log(authId) ) // The authentication was successful
  .catch(error => console.error(error) ) // The authentication failed
```

When a user connects to an API, Pizzly generates an `authId` that acts as a unique identifier of the authentication process. Using this `authId`, you can retrieve at a later time the OAuth payload.

### Calling an API endpoint afterward (proxy mode)

Once a user is connected, you can query the API by providing the `authId`.

```javascript
const response = await pizzly
  .integration('github') // Use the GitHub integration
  .auth(authId) // Provide the authId to use
  .get('/repos') // GET the "/repos" endpoint
```

Here's an example with extra arguments:

```javascript
const response = await pizzly
  .integration('github')
  .auth(authId)
  .post('/', { headers: {}, query: {}, body: "" })
```

Most common HTTP methods are supported out-of-the-box, including `.get()`, `.post()`, `.put()` and `.delete()`.

### Initialize with extra params

You can provide extra params when initializing Pizzly, to define your instance's `host` and/or your `publishableKey`.

```js
const pizzly = new Pizzly({ host: "my-pizzly-instance.example.org", publishableKey: "..." })
```

If you don't provide extra params, the host will be infered from the `window.location` and no `publishableKey` will be used. To learn more about the publishable, look at the guide on [securing your instance](/Bearer/Pizzly/wiki/Secure-your-instance).

### Other usages

To learn more about how to use Pizzly with the JavaScript client, have a look at the [project's README](/Bearer/Pizzly/tree/master/src/clients/javascript). The full reference is also available below.

## Reference

```javascript
/**
 * Pizzly global namespace. Call it to initialize a Pizzly instance.
 *
 * @params publishableKey <string> - Your publishable key to authenticate the request
 * @params options <object>
 *  - protocol <string> - The protocol of your Pizzly's instance (e.g. "https:")
 *  - hostname <string|number> - The hostname of your Pizzly's instance (e.g. "example.org")
 *  - port <string|number> - The port of your Pizzly's instance (e.g. "3000")
 *
 * @returns a new Pizzly instance.
 */

const Pizzly = (publishableKey, options) => {

  /**
   * OAuth authentication handler
   *
   * @params integration <string> - The integration name (e.g. "github")
   * @params options <object>
   * - authId <string> - The authentication ID
   * - setupId <string> - Alias of the configuration ID (for legacy)
   */

  connect: (integration: string[, options]) => {},

  /**
   * Integration's instance
   */

  integration: {

    /**
     * Set the configuration to use
     *
     * @params setupId <string> - The configuration ID
     * @returns a new integration's instance
     */

    setup: (setupId) => {},

    /**
     * Set the authentication to use
     *
     * @params authId <string> - The authentication ID
     * @returns a new integration's instance
     */

    auth: (authId) => {},

    /**
     * Alias to the OAuth authentication handler
     */
    
    connect: () => {},
    
    /**
     * Make a proxy request to the API (requests pass through the /proxy/ endpoint)
     *
     * @params endpoint <string> - The distant API endpoint
     * @params options <object> - The request options:
     * - headers <object> - The headers to send (e.g. { "Content-Type": "application/json" })
     * - query <object> - The query string to use (e.g. { "startAt": "1" } will be transformed into "?startAt=1")
     * - body <object> - The request's body to append (e.g. { "foo": "bar" })
     * @returns an Axios response schema (https://github.com/axios/axios#response-schema)
     */

    get: (endpoint[, options]) => {},
    post: (endpoint[, options]) => {},
    put: (endpoint[, options]) => {},
    delete: (endpoint[, options]) => {},
    head: (endpoint[, options]) => {},
    patch: (endpoint[, options]) => {},
  }
}
```