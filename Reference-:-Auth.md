Pizzly helps developers handle OAuth-dances with ease. If you are not sure what an OAuth-dance is or if you're curious about how Pizzly make it easy, read on.

## What is OAuth?

The concept of OAuth take us back to 2007. The idea was to propose a more secure way of letting a third-party application having access to users data. Let's take Google for example, which has billions of users, and is wondering how to grant third-party applications a secure way to access its users' data.

Before OAuth, the most common way was to share user's password with the third-party application! This was extremely unsecure and let applications having full access on the account. 

OAuth changed that by introducing an authorization layer to both secure the access without sharing any password and gives granularity to what the application has access to. No need to share password anymore. Now a user grant access with a few clicks.

![Google's Authorization URL](https://developers.google.com/identity/protocols/oauth2/images/examples/scope-authorization.png)


But the OAuth authentication method is not just one core concept, it consists of a variety of frameworks, including:

* [the legacy OAuth 1.0 and 1.a frameworks](https://oauth.net/1/)
* [the industry-standard OAuth 2.0 framework](https://oauth.net/2/),

and multiple "grant types" that works for different use cases:

* [Authorization Code](https://oauth.net/2/grant-types/authorization-code/)
* [Client Credentials](https://oauth.net/2/grant-types/client-credentials/)
* [Device Code](https://oauth.net/2/grant-types/device-code/)
* [Refresh Token](https://oauth.net/2/grant-types/refresh-token/)

On top of that, the implementation may vary from one API to the other. 

By introducing a new and secure authentication method, that provides an excellent user exprience (UX), we didn't really think about the developer experience (DX).

## What makes Pizzly easier? 

Pizzly acts as an OAuth manager that focus on the developer in three ways:

1. First, [it provides dozens of API configurations](.//Supported-APIs), so a developer can setup a new integration in a few minutes.
2. Second, it already works with OAuth 1.0, 1.a, OAuth 2.0 and most common grant types.
3. Third, it's completely transparent for the end-user and adds no change to the UX. 

To take an example, one of the most common OAuth flow (i.e. the authorization code grant type) works - in a simplified way - as follow:

* the developer starts the OAuth-dance;
* the user grants access;
* the service (e.g. Google, Facebook, etc.) provides unique credentials;
* the developer saves the OAuth payload, especially the `access_token` and `refresh_token`;
* when needed, the developer needs to refresh the `access_token`.


With the [Pizzly JS library](/Bearer/Pizzly/tree/master/src/clients/javascript), handling an OAuth dance from A to Z takes a few lines of code:

```js
const pizzly = new Pizzly() // Initialize Pizzly
const github = pizzly.integration('github') // Target the GitHub Integration

github
  .connect() // Trigger an OAuth-dance with GitHub.
  .then({ payload } => { console.log(payload) }) // Output the OAuth payload
  .catch(console.error) // Handle erro
```

From a developer's perspective, Pizzly eases the flow by:

* handling on its own the OAuth-dance from A to Z (as well as the refreshness);
* providing to the developer the payload as well as an `authId`.


## The `authId` concept

It's important to understand the `authId` concept that Pizzly introduces. When performing an OAuth-dance with Pizzly, the JS library returns both the payload and an `authId`:

``` js
// Trigger an OAuth-dance with GitHub.
github
  .connect()
  .then({ payload, authId } => { console.log(payload, authId) })	
```

The `authId` acts an identifier masking the OAuth payload. It's a reference to both the `access_token` and the `refresh_token`. In fact, Pizzly provides an endpoint to receive the OAuth payload of an `authId`. But where the `authId` is really powerful is when using Pizzly's proxy mode. 

## `authId` + proxy mode

The concept of `authId` is extremely useful when using Pizzly in its proxy mode. To perfom authenticated requests to an API, without Pizzly, you would need to handle the OAuth-flow, determine the `baseURL` and the endpoint to use and pass parameters alongside an `access_token`. Pizzly ease that process with a few lines of code:

```js
// Perform an authenticated GET request to GitHub
const response = await pizzly
  .integration('github')
  .auth('replace-with-a-valid-auth-id')
  .get('/user')
```

What's even better here, is that by using the `authId` Pizzly will handle the token refreshness. While most OAuth tokens need to be refreshed, and therefore will change, the `authId` is stable and unique. To say it differently, an `authId` represents an identity that will have many tokens overtime.