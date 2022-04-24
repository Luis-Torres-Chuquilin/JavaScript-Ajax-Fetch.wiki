<!-- @format -->

Welcome to the JavaScript-Ajax-Fetch wiki!

Static pages, in older times, the web was full of static pages, the page only display the content coded into the HTML document, changing information and display requestiong and loading a different HTML document. But new documents take time to load and to render.

What if instead we request content and update the display of the current page? -> This is exactly what AJAX let us do.

A page that use AJAX request data in the background and then integrates it into the document already displayed in the browser window.

Originally, AJAX was an acronym of
Asynchronous
JavasScript
And
XML -> data format

Now ise more commont use [JSON] (JavaScript Object Notation) instead of XML for data exchange.

It use when you are scrolling and the data is displayed as you continue scrolling, the data is requested in chunks and only response to the use when continuing scrolling.

## Synchronous Requiest

A user can experiment a lag between submiting a request for data and reciving the response. For this reason it's important to structure the code to minimize the impact of this potential delay on users.

## Program Flow in Javascript

### Synchornously

Using Synchornously program flow, code is executed in the order it appears in your JavaScript files.

- The browser parse and executes one statement at a time.
- Then Statements are executed in order
- Blocking , meaing that later statement are prevented for executing until earlier exatemenet are finished.
- For instance a value need to be calculater before it can be used
- But if an ealier statement may take a while to execute, and statements that follow don't rely on that earlier statement having finished, then synchronus program flow canbe needlessly slow down our apps. This is often the case with an [Ajax Request]

Executes line 1
Executes line 2
Exceutes line 3
so on so on ...

### Asynchronously or async

- Multiple statement at once
- Statements executed simiultanepoiusly
- Non-blocking

  JavaSCript allow to execute some process in parallel while other process are going on. The set of statment can be moved to a parallel process, and then the flow continues executing in the main program flow

# Build a Request

Moder web servives are based on an Architecture called REST, which use HTTP requests and responses to exchange information.
So we need to write a URL to request the information we want

API often provides access to multiple types of data, you need yo examine the documentation to request the speecific data you want

When an API give different URL paths (knows as endpoints)

# AJAX Request

AJAX request are build in XMLHttpRequest Object [XHR] or XHR object for short

You create a XHR object to open a request to a remote URL using an HTTP method such as get. When XHR object was created XML was the standard format for exchanging data on the web. Also XHR works with any data format including JSON.

XHR methods.

## open method

This open the connection with the endpoint
Use to specift HTTP verb
Use to specify target URL

## send()

The Send methodn send the HTTP request

Once the HTTP request is send the value readyState Property Values indicates the current state of the request using a number from zero to four

## readyStete Property Values

| **Value** | **indicates**               |
| --------- | --------------------------- |
| 0         | request not yet initialized |
| 1         | request set up              |
| 2         | request sent                |
| 3         | request in process          |
| 4         | request complete            |

## readyStateChange Event

readyStechange fires -> it checks if the readySate === 4
yes or not

yes -> call code to work with response
no -> keep waiting

## JavaScript Object Notation (JSON)

It's by far the common data format to exchange date on the modern web.

JSON data is trasmited as a string.
The first thing you need to do is parse it into the data format you need:
1- Array
2- Object

To parse JSON you use the JSON object with is build into JavaScript
[JSON.parse();] takea JSON STRING and renders it as a JavaScript object or array.

```js
JSON.parse();

// array
// object
```

# Fetch - AJAX

AJAX has a situation call "Callback Hell", when you want a series of thiingss to happen in sequence. The callback-based solution for this in JS is generally to create a series of nested functions calls each calling another

The Fetch API does two things:

- It perfoms some of the basic AJAX functions whitout requiring to code them you pass the url to the fetch method anda the opening the connection and sending the request are performed behind the scenes without need for additional statements.

```js
// XHR
const request = new XMLHTttpRequest();
request.open("GET", "http://example.com");
request.send;

// == Feetch

fetch("http://example.com");
```

You can pass the fetch method a optional second argument containing parameters,but by deafault, it assume basic setting, such as get, for the HTTP method. The response is returned in a standardized response object. It means you don't need to parse the data response.

One the request happend and the response objeect generated you can easily specift what happens in the next and in subsequent steps asynchronously using promises.

```js
// XHR
const request = new XMLHTttpRequest();
requesst.onreaadystatechange = responseMethod;
request.open("GET", "http://example.com");
request.send();

// == Feetch

fetch("http://example.com").then(function (response) {
  responseMethod(response);
});
```

You can write more complex codes with fetch and easy to read.

```js
// Feetch

fetch(url)
  .then(function (response) {
    return handleErros(response);
  })
  .then(function (data) {
    return updateUIsucess(data);
  })
  .catch(function (error) {
    return updateUIError(error);
  });
```

```js
// Feetch

fetch(url)
  .then((response) => handleErros(response))
  .then((data) => updateUIsucess(data))
  .catch((error) => updateUIError(error));
```

## Fetch

Each method in a fetch chaing finished with a resolving or rejecting.
Resolving means the process executed sucessfully.
Rejecting means there was an issue and it throws an error.

You might expect that receiving an HTTP response like 404 would result in a fetch request rejecting, instead , however, feth rejects only when something like a networks issue prevents the request from being executed.

However, the response object, reeturned by the fecth method includes a Boolean OK property. That is true only if the HTTP response is in the 200 range. Status Code [200-299]

Otherwise, this property is set to false even thought the fetch itself doesn;t throw an error.
It's commonly pattern when using fetch to check the [OK] value first before attempting to work with the data. This way you can interced any error and handle differently thant you would a successful response.

```js
const handleErrors = function (response) {
  if (!response.ok) {
    throw "error - " + response.status + ": " + response.statusText;
  }
  return response.json();
};
```

## Fetch second Argument

Sometimes APIs require a more finely grained HTTP request than what fits in a URL, by far the most common instance of this, is APIs that require one or more HTTP headers as part of your request.

Fetch supporst a second argument after the URL which is an initialization object containing one or more arguments.

This can include the HTTP method, your credentials,

```js
const headers = {
  headers: { "Content-Type": "application/json", Host: "us-sstreet.api" },
};

fetch(url, headers);
```

## Handle Error from Fetch

This section is comming
