On top of the dashboard, Pizzly comes with a RESTful API, that lets you programmatically work with your integrations, their configurations, and the authentications made. If you are looking for the APIs supported by Pizzly, [have a look to this article](./Supported-APIs).

## Summary

* [Usage](#usage)
* [Authentication](#authentication)
* [Endpoints](#endpoints)
  * [Integrations](#working-with-integrations)
  * [Configurations](#working-with-configurations)
  * [Authentications](#working-with-authentications)

## Usage

The API is REST-inspired, meaning that you query it with HTTP methods where `GET` = retrieve, `PUT` = save, `POST` = update and `DELETE` = delete. The API accepts and returns JSON objects.

The main endpoints are: 

* `/api/:integration` - To retrieve an integration's details (e.g. `/api/github/`) 
* `/api/:integration/configurations` - To retrieve a list of configurations for that integration
* `/api/:integration/configurations/:setupId` - To request a specific configuration
* `/api/:integration/authentications` - To retrieve a list of authentications for that integration
* `/api/:integration/authentications/:authId` - To request a specific authentication

## Authentication

After securing your Pizzly's instance, all requests to the API must be authenticated with a secret key. Here's an example in curl on how to make an authenticated request:

```bash
curl -X GET /api/github/configurations \
 -u "your-secret-key:"
```

In Node.js, the request requires some extra work:
```javascript
const fetch = require('node-fetch')

const url = 'http://locahost:8080/api/'
const secretKey = 'secure-secret-key'
const authentication = 'Basic ' + Buffer.from(secretKey + ':').toString('base64')

fetch(url, { headers: { "Authorization": authentication } })
```

A common use case of the Pizzly API is to save an integration's configuration on-the-fly.

## Endpoints

### Working with integrations

#### Retrieve an integration's details

```bash
curl -X GET /api/github

# Returns:
#
# {
#   "id": "github",
#   "object": "integration",
#   "...": "..."
# }
#
```

### Working with configurations

#### Save a new configuration

```bash
curl -X POST /api/github/configurations \
-H "Content-Type: application/json" \
-d '{"credentials": { "clientId": "...", "clientSecret": "..." }}'

# Returns:
#
# {
#   "message": "Configuration registered",
#   "configuration": {
#       "id": "....",
#       "object": "configuration",
#       "...": "..."
#   }
# }
#
```

#### Retrieve a configuration

```bash
curl -X GET /api/github/configurations/72184458-7751-41fe-8dcc-0251ab2cc578

# Returns:
#
# {
#   "id": "....",
#   "object": "configuration",
#   "credentials": { "clientId": "...", "clientSecret": "..." }
#   "scopes": ["..."]
# }
#
```

#### Update a configuration

```bash
curl -X PUT /api/github/configurations/72184458-7751-41fe-8dcc-0251ab2cc578 \
-H "Content-Type: application/json" \
-d '{"credentials": { "clientId": "new_id", "clientSecret": "..." }}'

# Should return something like:
#
# { "message": "Configuration updated" }
#
```

#### Delete a configuration

```bash
curl -X DELETE /api/github/configurations/72184458-7751-41fe-8dcc-0251ab2cc578 \

# Returns:
#
# { "message": "Configuration removed" }
#
```

### Working with authentications

#### Retrieve an authentication

```bash
curl -X GET /api/github/authentications/

# Returns:
#
# {
#   "id": "....",
#   "object": "authentication",
#   "...": "..."
# }
#
```

#### Delete an authentication

```bash
curl -X DELETE /api/github/authentications/

# Returns:
#
# { "message": "Authentication removed" }
#
```