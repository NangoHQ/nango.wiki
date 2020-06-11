This tutorial is intended for those interested in **consuming OAuth based APIs from an application's frontend** (aka in JavaScript). If you are looking for integrating with an API from a backend (in NodeJS, Python, Ruby, etc.), have a look to the [Getting started](./Getting-Started) instead.

As an example, this tutorial uses the Google Sheets API. But all concepts are applicable to any API using OAuth as an authentication method.



## Objectives

* Connecting yourself to Google Sheets;
* Performing a first request to create a spreadsheet;
* Performing a second request to push data into the spreadsheet.

## Prerequisites

* Having a Google account ([signup here, it's free](accounts.google.com/))
* Some know-how with JavaScript

*Note: to build a production-ready integration with Google Sheets, you should also need to setup your very own Pizzly instance as well as creating a Google Cloud Project with the Google Sheets API enabled on it. But to get started as quickly as possible, we will skip these two requirements for now and use a demo instance of Pizzly that is already setup with the Google Sheets API.*

## Installing Pizzly JS on your application

The JavaScript client for Pizzly can be imported directly in your page:

```html
<script src="https://cdn.jsdelivr.net/npm/pizzly-js@latest/dist/index.umd.min.js"></script>
```

Or install it with a package system:

```bash
npm install pizzly-js
```

## Connecting to the Google Sheets API

The Pizzly JavaScript library provides a `connect` method to trigger an OAuth-dance from the frontend. On success, it returns the OAuth payload (i.e. `access_token`, `refresh_token`, etc.) as well as an `authId` which acts as a reference to the OAuth payload.

Let's try it by connecting yourself to the Google Sheets API. 

1. Open your terminal and create a new directory:

```bash
mkdir pizzly-jamstack
```

2. Create an `index.html` file in this new directory:

```
touch index.html
```

3. Open your code editor and copy/paste the code below into the `index.html` file:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>Pizzly on a JAMstack</title>
    <style>
      #app {
        font-family: Arial, Helvetica, sans-serif;
        max-width: 50rem;
        margin: 2rem auto;
      }
    </style>
  </head>
  <body>
    <div id="app">
      <h2>Connect to Google Sheets</h2>
      <button onclick="connect()">Connect to Google Sheets</button>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/pizzly-js@latest/dist/index.umd.min.js"></script>
    <script>
      // Initializing Pizzly
      const demoKey = "pope8Qy8qfYyppnHRMgLMpQ8MuEUKDGeyhfGCj";
      const demoInstance = "https://pushtogsheet.herokuapp.com";
      const pizzly = new Pizzly(demoKey, demoInstance);

      // Trigger the connection to the Google Sheets API
      function connect() {
        pizzly
          .connect("google-sheets")
          .then(({ authId }) => {
            // The authentication was successful
            console.log(`Connected! The authId is: ${authId}`);
          })
          .catch((error) => {
            // The authentication failed
            console.error(error);
          });
      }
    </script>
  </body>
</html>
```

4. Back to the terminal, use `serve` to create a local server. If you don't have `serve` installed yet, [it's easy to use](https://github.com/vercel/serve). Any other program that serves static files will work otherwise:

```bash
serve
```

5. Now open your browser:

````bash
http://localhost:5000/
````

6. Open your developer's console and click on "Connect to Google Sheets". In a few click, you should have connected yourself!

The snippet above triggers a connection to the Google Sheets API in a few lines of code. On success, it returns an `authId` which is a concept introduced by Pizzly. To keep it short, the `authId` is a unique reference of the OAuth-dance. Behind this reference, Pizzly stores the `access_token` and `refresh_token` required by the Google Sheets API to perform requests to it.

## Creating a spreadsheet

With your `authId` above, we can perform authenticated requests to the Google Sheets API.

1. Open the `index.html` file again and copy/paste the code below:
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>Pizzly on a JAMstack</title>
    <style>
      #app {
        font-family: Arial, Helvetica, sans-serif;
        max-width: 50rem;
        margin: 2rem auto;
      }
    </style>
  </head>
  <body>
    <div id="app">
      <h2>1. Connect to Google Sheets</h2>
      <button onclick="connect()">Connect to Google Sheets</button>
      <h2>2. Create a spreadsheet</h2>
      <button onclick="createSpreadsheet()">Create a spreadsheet</button>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/pizzly-js@latest/dist/index.umd.min.js"></script>
    <script>
      // Initializing Pizzly
      const demoKey = "pope8Qy8qfYyppnHRMgLMpQ8MuEUKDGeyhfGCj";
      const demoInstance = "https://pushtogsheet.herokuapp.com";
      const pizzly = new Pizzly(demoKey, demoInstance);

      let myAuthId;

      // Trigger the connection to the Google Sheets API
      function connect() {
        pizzly
          .connect("google-sheets")
          .then(({ authId }) => {
            // The authentication was successful
            console.log(`Connected! The authId is: ${authId}`);

            // Save the authId for later use
            myAuthId = authId;
          })
          .catch((error) => {
            // The authentication failed
            console.error(error);
          });
      }

      // Create a spreadsheet for the authenticated user
      function createSpreadsheet() {
        if (!myAuthId) {
          console.log("Connect first!");
          return;
        }

        pizzly
          .integration("google-sheets")
          .auth(myAuthId)
          .post("/spreadsheets")
          .then((response) => response.json())
          .then((data) => {
            console.log("Spreadsheet created!", data);
          })
          .catch(console.error);
      }
    </script>
  </body>
</html>
```

2. Using `serve` again, open your browser and click on the "Connect buttonn" first, then the "Create spreadsheet". To see the results, open your developer's console:

```
http://localhost:5000/
```



Compared to the previous snippet, there is a new function called `createSpreadsheet` that performs an authenticated request to the Google Sheets API. Here's how it looks:

```js
function createSpreadsheet() {
  if (!myAuthId) {
    console.log("Please connect first!");
    return;
  }

  pizzly
    .integration("google-sheets")
    .auth(myAuthId)
    .post("/spreadsheets") // POST request to Google Sheets
    .then((response) => response.json()) // Handle response
    .then((data) => {
       console.log("Spreadsheet created!", data);
    })
    .catch(console.error);
}
```

## Pushing data to a spreadsheet

Now that we know how to create a spreadsheet, let's add some data to it. The Google Sheets API provides an handy endpoint for that, called [`append`](https://developers.google.com/sheets/api/reference/rest/v4/spreadsheets.values/append).

1. Open the `index.html` file again and copy/paste the code below:
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>Pizzly on a JAMstack</title>
    <style>
      #app {
        font-family: Arial, Helvetica, sans-serif;
        max-width: 50rem;
        margin: 2rem auto;
      }
    </style>
  </head>
  <body>
    <div id="app">
      <h2>1. Connect to Google Sheets</h2>
      <button onclick="connect()">Connect to Google Sheets</button>
      <h2>2. Create a spreadsheet</h2>
      <button onclick="createSpreadsheet()">Create a spreadsheet</button>
      <h2>3. Push data to this spreadsheet</h2>
      <button onclick="pushToGSheet()">Push data to the spreadsheet</button>
      <a target="_blank" style="display: none;">Open spreadsheet</a>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/pizzly-js@latest/dist/index.umd.min.js"></script>
    <script>
      // Initializing Pizzly
      const demoKey = "pope8Qy8qfYyppnHRMgLMpQ8MuEUKDGeyhfGCj";
      const demoInstance = "https://pushtogsheet.herokuapp.com";
      const pizzly = new Pizzly(demoKey, demoInstance);

      let myAuthId;
      let mySpreadsheetId;

      // Trigger the connection to the Google Sheets API
      function connect() {
        pizzly
          .connect("google-sheets")
          .then(({ authId }) => {
            // The authentication was successful
            console.log(`Connected! The authId is: ${authId}`);

            // Save the authId for later use
            myAuthId = authId;
          })
          .catch((error) => {
            // The authentication failed
            console.error(error);
          });
      }

      // Create a spreadsheet for the authenticated user
      function createSpreadsheet() {
        if (!myAuthId) {
          console.log("Connect first!");
          return;
        }

        console.log("Creating...");

        pizzly
          .integration("google-sheets")
          .auth(myAuthId)
          .post("/spreadsheets")
          .then((response) => response.json())
          .then((data) => {
            console.log("Spreadsheet created!", data);

            // Save the spreadsheetId for later use
            mySpreadsheetId = data.spreadsheetId;
          })
          .catch(console.error);
      }

      // Create a spreadsheet for the authenticated user
      function pushToGSheet() {
        if (!mySpreadsheetId) {
          console.log("Create a spreadsheet first!");
          return;
        }

        const data = [
          ["firstname", "lastname"],
          ["John", "Doe"],
        ];

        console.log("Pushing...");

        pizzly
          .integration("google-sheets")
          .auth(myAuthId)
          .post("/spreadsheets/" + mySpreadsheetId + "/values/A1:append?valueInputOption=RAW", {
            body: JSON.stringify({ values: data }),
          })
          .then((response) => response.json())
          .then((data) => {
            console.log("Data pushed!");

            const link = document.querySelector("a");
            link.href = "https://docs.google.com/spreadsheets/d/" + mySpreadsheetId + "/edit#gid=0";
            link.style.display = "inline";
          })
          .catch(console.error);
      }
    </script>
  </body>
</html>
```

2. Using `serve` again, open your browser and follow the steps 1 to 3. To see the results, open your developer's console:

```
http://localhost:5000/
```

That's it!