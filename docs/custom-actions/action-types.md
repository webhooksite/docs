## Text

### Extract JSON

This action automatically converts all JSON properties/fields to Variables.

<figure markdown="span">
  ![Extract JSON in action](/images/custom-actions.png){ width="300" }
  <figcaption>Auto JSON in action</figcaption>
</figure>

Per default, the action works on the JSON found in the `$request.content$` variable, e.g. the request body data. 

If the JSONPath parameter is specified, this can be used to limit the variable creation to only the subset of data specified by the JSONPath query.

##### Extract JSON Example

If the following data is specified in the Source parameter:

```json
{
  "Actors": [
    {
      "name": "Tom Cruise",
      "age": 56,
      "Born At": "Syracuse, NY",
      "Birthdate": "July 3, 1962",
      "photo": "https://jsonformatter.org/img/tom-cruise.jpg"
    },
    {
      "name": "Robert Downey Jr.",
      "age": 53,
      "Born At": "New York City, NY",
      "Birthdate": "April 4, 1965",
      "photo": "https://jsonformatter.org/img/Robert-Downey-Jr.jpg"
    }
  ]
}
```

If the JSONPath parameter is empty, the following 10 variables will be created:

| Variable Name               | Value                                              |
|-----------------------------|----------------------------------------------------|
| `$json.Actors.0.name$ `     | Tom Cruise                                         |
| `$json.Actors.0.age$ `      | 56                                                 |
| `$json.Actors.0.Born At$ `  | Syracuse, NY                                       |
| `$json.Actors.0.Birthdate$` | July 3, 1962                                       |
| `$json.Actors.0.photo$ `    | https://example.com/tom-cruise.jpg                 |
| `$json.Actors.1.name$ `     | Robert Downey Jr.                                  |
| `$json.Actors.1.age$ `      | 53                                                 |
| `$json.Actors.1.Born At$ `  | New York City, NY                                  |
| `$json.Actors.1.Birthdate$` | April 4, 1965                                      |
| `$json.Actors.1.photo$ `    | https://example.com/Robert-Downey-Jr.jpg           |

If the JSONPath parameter is set to `.Actors.0`, only the following 5 variables are created:

| Variable Name               | Value                                              |
|-----------------------------|----------------------------------------------------|
| `$json.0.name$ `            | Tom Cruise                                         |
| `$json.0.age$ `             | 56                                                 |
| `$json.0.Born At$ `         | Syracuse, NY                                       |
| `$json.0.Birthdate$`        | July 3, 1962                                       |
| `$json.0.photo$ `           | https://example.com/tom-cruise.jpg                 |

### Extract JSONPath


!!! warning
    This action has been deprecated and can no longer be chosen. We recommend using the *Extract JSON* action as it supports creating multiple variables in one go, saving you from creating duplicate actions.

This action runs a JSONPath query on the contents of a request. With it, you can extract any data from a JSON document and store it in a variable, which can then be used in a downstream action.

JSONPath is very similar to the `jq` commandline utility.

##### JSONPath Examples

Example data:

```json
{
  "store": {
    "name": "Cool Books Ltd",
    "books": [
      {
        "title": "12 Rules for Life",
        "author": "Jordan B. Peterson",
        "author.age": 60,
        "price": 10,
        "isbn": "13123123123"
      },
      {
        "title": "How to Win Friends and Influence People",
        "author": "Dale Carnegie",
        "price": 9,
        "isbn": "23482394"
      }
    ]
  }
}
```

JSONPath                   | Result
---------------------------|-------------------------------------
`.store.name`              | `name` property of `store` object
`.store.books[0]["author.age"]` | author age of first book (bracket syntax can be useful for e.g. keys containing periods)
`$.store.books[*].author`  | the authors of all books in the store
`$..author`                | all authors
`$.store..price`           | the price of everything in the store.
`$..books[2]`              | the third book
`$..books[(@.length-1)]`   | the last book in order.
`$..books[-1:]`            | the last book in order.
`$..books[0,1]`            | the first two books
`$..books[:2]`             | the first two books
`$..books[::2]`            | every second book starting from first one
`$..books[1:6:3]`          | every third book starting from 1 till 6
`$..books[?(@.isbn)]`      | filter all books with isbn number property
`$..books[?(@.isbn != '')]` | filter all books with isbn that isn't null or `""` (empty string.) (Bracket syntax can also be used here, e.g. `.values[?(@['my value'] != '')]`)
`$..books[?(@.price<10)]`  | filter all books cheaper than 10
`$..*`                     | all elements in the data (recursively extracted)


##### JSONPath Syntax

Symbol                | Description
----------------------|-------------------------
`$`                   | The root object/element (not strictly necessary)
`@`                   | The current object/element
`.` or `[]`           | Child operator
`..`                  | Recursive descent
`*`                   | Wildcard. All child elements regardless their index.
`[,]`                 | Array indices as a set
`[start:end:step]`    | Array slice operator borrowed from ES4/Python.
`?()`                 | Filters a result set by a script expression
`()`                  | Uses the result of a "script" expression as the index


For more details on what's possible with JSONPath, [take a look at the docs](https://github.com/FlowCommunications/JSONPath#jsonpath-examples).

As you start entering a JSONPath, the results are validated and shown next to the input field.

### Validate JSON

Allows validating that a given input is valid, parsable JSON – optionally also against a [JSON Schema](https://json-schema.org/learn/miscellaneous-examples).

When the JSON Schema is a URL, the schema is downloaded from the server.

The action generates 2 variables: 

* `$validator.count$` - the count of errors
* `$validator.errors$` – the errors in JSON format

If the JSON is invalid or does not conform to the schema, an Action error is generated.

<figure markdown="span">
  ![Validate JSON exmaple](/images/validate-json.png){ width="400" }
  <figcaption>Validate JSON configuration example</figcaption>
</figure>

#### Example JSON Schema

```json
{
  "$id": "https://example.com/person.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Person",
  "type": "object",
  "properties": {
    "firstName": {
      "type": "string",
      "description": "The person's first name."
    },
    "lastName": {
      "type": "string",
      "description": "The person's last name."
    },
    "age": {
      "description": "Age in years which must be equal to or greater than zero.",
      "type": "integer",
      "minimum": 0
    }
  }
}
```

The following JSON will match and cause `$validator.count$` to be `0`:

```json
{
  "firstName": "John",
  "lastName": "Doe",
  "age": 21
}
```

However, if the following JSON is specified:

```json
{
  "firstName": [
    345345345345,
    1232
  ],
  "lastName": "Doe",
  "age": "21"
}
```

Then `$validator.count$` would be set to `2`, and `$validator.errors$` would contain:

```json
[
  {
    "property": "firstName",
    "pointer": "/firstName",
    "message": "Array value found, but a string is required",
    "constraint": "type",
    "context": 1
  },
  {
    "property": "age",
    "pointer": "/age",
    "message": "String value found, but an integer is required",
    "constraint": "type",
    "context": 1
  }
]
```

### Extract Regex

This action runs a Regex (regular expression) query on the contents of a request. With it, you can extract any data from a text document and store it in a variable, which can then be used in a downstream action.

As you start entering a Regex, the results are validated and shown next to the input field.

### Extract XPath

Similar to the Extract JSONPath Custom Action, Extract XPath lets you extract values from an XML or HTML document and save the result as a variable.

##### XPath Examples

The following examples are based on this XML document:

```xml
<?xml version="1.0"?>
<organization name="ExampleCo">
  <employees>
    <employee id="1">Jack</employee>
    <employee id="2">Ann</employee>
  </employees>
</organization>
```

Example XPath                                     | Notes                                                       | Result
--------------------------------------------------|-------------------------------------------------------------|----------------
`/organization`                                   | Finds all content within the organization element           | Jack<br>Ann
`//employee[@id != 1]`                            | `//` traverses all `<employee>` elements in document, the @id query selects all except those with `id`=1 | Jack
`/organization/@name`                             | `@name` to get the "name" property of the element           | ExampleCo
`/organization/employees/employee[2]`             | `[2]` specifies 2nd element                                 | Ann
`/organization/employees/employee[2]/@id`         | Get the "id" property of second employee element            | 2
`/organization/employees/employee[@id=1]`         | Employee element with id property equal to "1"              | Jack
`/organization/employees/employee[last()]`        | Last employee element                                       | Ann
`//employee[contains(@id, "2")]`                  | Employee within any parent element where id contains "2"    | Ann

For more examples, see [W3CSchools](https://www.w3schools.com/xml/xml_xpath.asp) or [XPath Cheatsheet](https://devhints.io/xpath)

### Replace Text

An action that allows replacing multiple inputs to a string with specified replacements. Additionally, Webhook.site will replace all variables in the source text as well as the text being replaced, and the replacement.

### Split Text

Split text into multiple variables. Using `hello,world` as Source, and `,` as Delimiter, 2 variables will be created: `$variable.1$` is "hello" and `$variable.2$` is "world".

Entering `\n` as Delimiter will split text by each line.

The maximum amount of variables created is 1024.

### Map Text

Sets a variable depending on what maps to the source value and operator.

If we set Source to `John`, Operator to `ends with`, Variable Name to `$user_id$`, Default to `unknown`, and add a mapping of From: `John` -> To: `123`, then the variable name `$user_id$` would be set to `123`. 

If the Source had been `Jack`, `$user_id$` would have been set to `unknown.`

### Encrypt Text

Encrypts text with a specified password and outputs the encrypted string as a variable.

Uses military-grade, industry standard encryption with the XSalsa20 stream cipher and Poly1305 MAC for authentication.

### Decrypt Text

Reverses encryption by *Encrypt Text* action.

## Network

### HTTP Request

This will send a HTTP/HTTPS request from the Webhook.site cloud. 

The HTTP Request action has several modes:

* **Text**: In the default text mode, this allows sending plain-text content, but also data like JSON and XML.
* **JSON**: Similar to the Text mode, but also sets the Content-Type header to application/json and allows JSON formatting.
* **Multipart**: With Multipart selected, it is possble to build a form/multipart request and send form data and files. Note that the Filename and Content-Type fields are not required.
* **URL Encoded**: In URL Encoded mode, the keys and values are sent using URL Encoding.
* **Forward**: In forward mode, all data sent to the Webhook.site URL is forwarded here, including the HTTP method, query strings, headers and body data. It is possible to overwrite the method and append headers. To forward the HTTP method, set the Method dropdown to the blank option.

The response of the request is stored in a series of variable names prefixed with a value of your choosing. The following variables are set after the request has been fired:

* `$your_prefix.content$` - response body content
* `$your_prefix.status$` - response status code
* `$your_prefix.headers$` - response headers
* `$your_prefix.url$` - the URL the request was sent to
* `$your_prefix.error$` - if the request resulted in an error, it's stored in this variable.

The maximum timeout for a HTTP request is 15 seconds when the action is run during the request. When the action is in Queue mode, the maximum timeout is raised to 60 seconds.

#### Retry

When checked, this option will cause the HTTP to be retried in case of a network error, timeout, or related issue.

<figure markdown="span">
  ![Retry configuration screenshot](/images/http-retry.png){ width="300" }
  <figcaption>Retry configuration screenshot</figcaption>
</figure>

Per default, there are 3 retries (4 requests total) with 1 second delay between each retry.

!!! note
    As Webhook.site URLs have a maximum of 30 seconds to respond, it's best to use a low delay and retry number that stays under 30 seconds total. Otherwise there's a risk the actions won't complete. Alternatively, you can mark the HTTP Request action as [Queued](/custom-actions.html#queued-actions), which has a total maximum runtime of 120 seconds.

If a status code is specified, the request will also be retried when the response status doesn't match the specified status code. The character `*` can be used as wildcard, e.g. `20*` will match any status code in the range 200-209.

Each retry attempt will add an extra line of output.

### Send Email

This will send a email with variable contents from the Webhook.site cloud. Variables extracted previously can be used.

### Send Email (SMTP)

This will send a email with variable contents from your own email provider. Variables extracted previously can be used.

#### Gmail

For Gmail, the following specific setup is required:

* Hostname: `smtp.gmail.com`
* Port:`587`
* Username: youraccount@gmail.com or youraccount@example.com (replace with your Gmail address)
* Password: You must [create a Mail App Password](https://myaccount.google.com/u/1/apppasswords)
* Encryption: `TLS`

As of 1 May 2025, this method is no longer available to Google Workspace customers. We recommend using the Webhook.site Custom Domain to send emails from your own domain.

### SSH

We recommend authenticating using a pre-generated keypair, which can be created under *[Control Panel &rarr; Providers](https://webhook.site/providers)*.

All SSH-based actions have a max timeout of 30 seconds.

#### Run SSH Command

Allows you to run one or more SSH command on a server. Webhook.site captures the output (stdout), stderr and the command exit code as Variables that can be used in downstream actions:

* `$ssh.stdout$`
* `$ssh.stderr$`
* `$ssh.exit$`

#### SFTP Upload

Allows uploading a file to a SFTP (SSH) server, specifying a hostname, port, username, password, relative path to the file. The file content can be specified, in which Variables are replaced.

#### SFTP Download

Allows downloading a file to a SFTP (SSH) server, specifying a hostname, port, username, password and the path to the file. The file content is downloaded to a Variable.


### FTP(S) Upload

Allows uploading a file to a FTP or FTPS (FTP with TLS/SSL) server, specifying a hostname, port, username, password, relative path to the file, whether to use SSL and whether to use passive mode. Finally, the file content can be specified, in which Variables are replaced.

We recommend storing the password as a Global Variable.

### FTP(S) Download

Allows downloading a file to a FTP or FTPS (FTP with TLS/SSL) server, specifying a hostname, port, username, password, path, whether to use SSL and whether to use passive mode. The file content is downloaded to a Variable.

We recommend storing the password as a Global Variable.

### Database Query

Allows running a database query, with support for fetching out data in a series of variables. We recommend storing the password as a Global Variable. The query timeout is 10 seconds.

#### Supported Database Servers

Currently supported are:

* PostgreSQL
* MySQL/MariaDB
* Microsoft SQL Server

If your database server is not on the list, please [contact support](https://webhook.baseticket.help).

#### Using Parameters

When using e.g. INSERT or UPDATE statements, you should use *parameters* for each column value. Doing this, you avoid SQL injection attacks and other issues when using user-submitted data (e.g. via Variables), or even just data containing special characters like quotes, that could otherwise break a query.

Each parameter name should start with a colon (:) and be a single word. You can then reference these parameters inside the query, like in the following example:

![](/images/database.png)

You can auto-create the parameters from the statement by clicking the *Fill in Parameters from Statement* button. This works with both positional `(?, ?)` and named `(:id, :value)` parameters. You cannot mix named and positional parameters.

<center>
  ![](/images/database-fill-params.gif)
</center>

#### Fetching data

When fetching data using e.g. SELECT statements, Webhook.site automatically inserts data in a series of Custom Action Variables, which are then available to downstream actions.

For example, when fetching rows from the following table:

![](/images/database-example-table.png)

Using the following statement:

```SQL
select * from employees
```

If the variable name prefix would be set to `output`, the following variables would be created containing specific values:

| Variable Name       | Value                          |
|---------------------|--------------------------------|
| $output.0.id$       | 1                              |
| $output.0.fname$    | Simon                          |
| $output.0.lname$    | Fredsted                       |
| $output.0.title$    | Founder                        |
| $output.1.id$       | 2                              |
| $output.1.fname$    | Jack                           |
| $output.1.lname$    | Daniels                        |
| $output.1.title$    | Assistant                      |

A variable would be created with the name `$output.json$` containing the data in JSON format:

```json
[                              
  {
    "id": 1,
    "fname": "Simon",
    "lname": "Fredsted",
    "title": "Founder"
  },
  {
    "id": 2,
    "fname": "Jack",
    "lname": "Daniels",
    "title": "Assistant"
  }
]
```

A variable named `$output.rows$` - containing the number of affected rows - would be set to `2`.

If the action encounters an error, the `$output.error$` variable is set to the error message. You can use this to check that the action was successful in conjunction with the Conditions action, specifically the *variable exists* operator.

#### Postgres Endpoint ID

If your database host requires an endpoint ID to be specified, you can do so via the Password field, for example: `endpoint=my_endpoint;password`. Replace `my_endpoint` with the endpoint ID, and `password` with the actual password.

## Behavior

### Don't Save

Marks the request so it is not saved in Webhook.site, which is useful (especially in combination with Conditions) when receiving a large amount of requests.

### Log

Adds a custom log entry to the Request's action output.

If you select *Markdown* as the Display Mode, the log message will render any markdown when viewing the requests action output.

### Modify Response

This action can be used to modify the response of the Webhook.site URL based on the input.

To make a redirect, leave the Response Body field blank, in the Response Headers field enter `Location: https://example.com` and set Status Code to `302`.

### Rate Limit

This action can be used to allow a specific amount of requests in a specific amount of time per a given IP.

If the IP is rate limited, the URL will respond with a `HTTP 429`, action execution is stopped, and the request is not saved in Webhook.site.

### Stop

Immediately stops Custom Action execution and returns the default response.

### Sleep

Sleeps or pauses action execution for the specified amount of seconds. Decimals allowed. Maximum 30 seconds.

!!! warning
    Like the Timeout option for Tokens, this action has a dynamic rate limit of `100 ÷ delay` requests per minute, e.g. a delay of 30 allows for 3 requests per minute, and 1 second allows for 100 requests per minute. If the rate limit is met, Sleep has no effect. This is to prevent abuse. If you can, we recommend using the [Queue option](/custom-actions.html#queued-actions). 

### Basic Auth

With this action, the URL is protected with Basic Authentication. If the username and password combination is wrong, the request is automatically marked as *Don't Save*, action execution is stopped, and the response status is HTTP 401. The action has no effect for emails or DNSHooks.

Basic Auth works with the Authorization HTTP header, where the username and password is encoded in base64, separated by a colon (`:`). For example, a successfull request when the username is `user` and password is `pass123` would have the following header:

```
Authorization: Basic dXNlcjpwYXNzMTIz
```

<figure markdown="span">
  ![Basic Auth in browsers](/images/basic-auth.png){ width="300" }
  <figcaption>Basic Auth in browsers</figcaption>
</figure>

When the URL is visited with a Web browser, a username and password form will be shown.

## Mock

### OpenAPI/Swagger

By utilizing the Mock action, you have the ability to upload an OpenAPI or Swagger specification in YAML or JSON, enabling your Webhook.site URL to automatically function as a mock server. This is achieved by dynamically generating responses that align with the paths, endpoints, and data schemas outlined within the uploaded specification, allowing for seamless testing and simulation of API behavior.

If the spec is a URL, Webhook.site will try to download the specification and parse it from JSON or YAML. 

An example spec that can be used can be found [here](https://gist.github.com/fredsted/dbcae9438d2328e41cd393ebb5cd3883).

If your spec defines a *server*, it's recommended that it's added via the Path field, e.g. `https://example.com$request.path$`

**Video demo**

<center><iframe width="100%" height="315" src="https://www.youtube.com/embed/QIEzn4i_P-M" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></center>

## Logic

### Conditions

!["Condition" Custom Action screenshot](/images/zIDnZ3bUfAk1WylYiEJy2VPZ.png)

Useful for validating if variables conform to a set of certain criteria, this action will either create a condition that can be used in downstream actions, or simply stop or continue the action flow entirely.

<figure markdown="span">
  ![Basic Auth in browsers](/images/EQeP6s783LK1y5hnj6u7ObvO.png){ width="300" }
  <figcaption>Using a defined condition in downstream actions</figcaption>
</figure>

In both the *input* and the *value* fields, variables can be used (including Global Variables from the Control Panel), so you can compare e.g. JSONPath or Regex values - or even values from a previous HTTP request that was sent. 

Currently, three *actions* are provided: use result, stop and continue. *Use Result* allows using the Condition result in downstream actions. *Stop* will stop further action execution of the condition is a match. *Continue* will *only* continue further execution if the condition is a match, and otherwise stop.

#### Operators with value argument

* is equal to
* is not equal to
* starts with
* ends with
* contains
* does not contain
* is greater than
* is greater than or equal to
* is less than
* is less than or equal to
* matches regex – example regex: `/^[a-zA-Z0-9-_]{3,32}$/`

#### Operators without value argument

* variable exists - whether a Webhook.site variable is defined
* is true
* is false
* is numeric - whether input is numeric; examples include `42`, `123.45`, `0x539`, `02471`,
    `0b10100111001`
* is integer - whether input is an integer; `42` is; `123.45` is not. 
* is float - whether input is a valid float/double (e.g. both `42` and `123.45` are valid)
* is json - whether input is valid JSON
* is email
* is domain - e.g. `webhook.site`
* is URL - e.g. `https://webhook.site?value=xxx`

The "result" of the condition will be logged to the action output, so you can see what happened.

### Set Variable

Defines (or overwrites) a variable that's available to downstream actions. The variable is not saved permanently.

There are several modes:

* **Text**: Using the default "Text" mode, the variable is simply set to what's entered in the Text field.
* **Random String**, **Random Number**: When using the "Random" mode, you can generate a random string for e.g. one-time identifiers and passwords.
* **Date**: Generate date strings specifying a custom input date and an output format - defaults to ISO-8601 format.
* **Math**: Easily execute powerful math expressions like `$myvar$ + 1` (increment a Variable) or `round($myvar$, 2)` (round to 2 decimals), see below for more

<figure markdown="span">
  ![Set Variable Date Mode example](/images/set-variable-date.png){ width="400" }
  <figcaption>Using the Set Variable action in the Date mode to create a date string 30 days in the past</figcaption>
</figure>

#### Math Mode

Operators supported: `+ - * / % ^` as well as parentheses `()` and arrays `[1, 2, 3]`

Supported functions: `abs`, `acos (arccos)`, `acosh`, `arccos`, `arccosec`, `arccot`, `arccotan`, `arccsc (arccosec)`, `arcctg (arccot`, `arccotan)`, `arcsec`, `arcsin`, `arctan`, `arctg`, `array`, `asin (arcsin)`, `atan (atn`, `arctan`, `arctg)`, `atan2`, `atanh`, `atn`, `avg`, `bindec`, `ceil`, `cos`, `cosec`, `cosec (csc)`, `cosh`, `cot`, `cotan`, `cotg`, `csc`, `ctg (cot`, `cotan`, `cotg`, `ctn)`, `ctn`, `decbin`, `dechex`, `decoct`, `deg2rad`, `exp`, `expm1`, `floor`, `fmod`, `hexdec`, `hypot`, `if`, `intdiv`, `lg`, `ln`, `log (ln)`, `log10 (lg)`, `log1p`, `max`, `median`, `min`, `octdec`, `pi`, `pow`, `rad2deg`, `round`, `sec`, `sin`, `sinh`, `sqrt`, `tan (tn`, `tg)`, `tanh`, `tg`, `tn`

Functions can accept variable arguments: `avg(1, 2, 3)` or arrays: `avg([1, 2, 3])`

Logical operators (`==`, `!=`, `<`, `<`, `>=`, `<=`, `&&`, `||`, `!`) are supported, but logically they can only return true (`1`) or false (`0`). In order to leverage them, use the built in if function: `if($a > $b, $a - $b, $b - $a)`

Default variables:

* `$pi` = 3.14159265359
* `$e`  = 2.71828182846

### Store Global Variable

Saves (or overwrites) a Global Variable that's saved permanently and available to all URLs in your account. If you don't need to save the variable permanently, you should use the *Set Runtime Variable* instead.

## Scripting

### JavaScript

With the JavaScript action, you can execute JavaScript code using a Node.js sandbox that runs on the Webhook.site cloud.

![](/images/javascript.png)

#### General Functions

<code>console.log(*line*)</code> / <code>echo(*line*)</code> - log a string to Action output

<code>stop()</code> - stops action execution and return response

<code>dont_save()</code> - marks current requests as [*Don't Save*](#dont-save), so it won't be stored or shown in the Webhook.site requests list

<code>respond(*content*, *status*, *headers*)</code> - stops action execution and return response

``` javascript
respond('OK', 200, ['Content-Type: text/plain'])
```

<code>set_response(*content*, *status*, *headers*)</code> - sets response, but doesn't stop action execution

#### Webhook.site Variables Functions

<code>set(*variable_name*, *value*)</code> - sets a Webhook.site variable for use in downstream actions

The following code would set the variable $myvar$ to `value`:

``` javascript
set('myvar', 'value')
```

<code>get(*variable_name*)</code> - gets a Webhook.site variable (except Global Variables; use the `global()` function for that)

<code>variables</code> - global array variable containing Webhook.site variables

<code>global(*variable_name*)</code> - retrieves the value of a Webhook.site Global Variable. Must be used async. Returns `null` if variable doesn't exist.

```javascript
echo(await global('my-variable'))
```

<code>store(*variable_name*, *value*)</code> - stores the value of a Webhook.site Global Variable. Must be used async.

#### Webhook.site Database Functions

<code>db(*database_id*)</code> - interact with a [Webhook.site Database](/databases.html) instance. Returns a database connection in the form of a function that takes `query` and `params` arguments.

```javascript
mydb = await db('example_db')

users = await mydb('select * from users');
console.log(users)
// {
//   "result": [
//     {
//       "id": 1,
//       "name": "Jack Daniels"
//     },
//     {
//       "id": 2,
//       "name": "Elijah Craig"
//     }
//   ],
//   "error": null,
//   "rows": 2,
//   "time": 0
// }


for (user of users['result']) {
    console.log(user['name'])
}
// Jack Daniels
// Elijah Craig

resp = await mydb(
  'insert into users (name) values (:name)', 
  {
    "name": "Jim Beam"
  }
)
console.log(resp)
// {"result":[[]],"error":null,"rows":1,"time":0}
```

#### Utility Modules

Code executed with the Webhook.site JavaScript action runs in a sandbox where the following utility libraries are available by using the `require()` function:

* [`axios`](https://www.npmjs.com/package/axios) - HTTP Client
   ``` javascript
   axios = require('axios')
   await axios.get('https://webhook.site')
      .then(response => {
        console.log(response.status)
      });
   // 200
   ```
* [`lodash`](https://www.npmjs.com/package/lodash) - General utility library
  ``` javascript
  _ = require('lodash')
  console.log(_.last([1, 2, 3]))
  // 3
  ```
* [`dayjs`](https://www.npmjs.com/package/dayjs) - Date and time manipulation
   ``` javascript
   dayjs = require('dayjs')
   console.log(dayjs(1318781876406))
   // "2011-10-16T16:17:56.406Z"
   ```
* [`cheerio`](https://www.npmjs.com/package/cheerio) - JQuery-like HTML selector library
   ``` javascript
   cheerio = require('cheerio')
   const $ = cheerio.load('<ul id="fruits">banana</ul>');
   console.log($('#fruits').text());
   // banana
   ```
* [`jsonpath`](https://www.npmjs.com/package/jsonpath) - JSONPath query library
   ``` javascript
   jsonpath = require('jsonpath')
   var cities = [
     { name: "London", "population": 8615246 },
     { name: "Berlin", "population": 3517424 },
   ];

   var names = jsonpath.query(cities, '$..name');

   console.log(names)
   // ["London","Berlin"]
   ```
* `crypto` – Node.js built-in crypto library
   ```javascript
   crypto = require('crypto');

   const secret = 'abcdefg';
   const hash = crypto.createHmac('sha256', secret)
                  .update('I love Webhook.site')
                  .digest('hex');
               
   console.log(hash);
   // 1745c764246c2782ebf97e25b89547a92571f19d41846b42880d3815480f098e
   ```
* [`faker`](https://www.npmjs.com/package/@faker-js/faker) - Seed data generator
   ```javascript
   faker = require('faker')

   console.log(faker.internet.email())
   // Ila_Gutkowski9@yahoo.com
   ```
* [`nats`](https://www.npmjs.com/package/nats) - NATS Client
   ```javascript
   const nats = require('nats')
   const nc =  nats.connect({ servers: ["demo.nats.io:4442", "demo.nats.io:4222"] });
   ```
* [`supabase`](https://www.npmjs.com/package/@supabase/supabase-js) - Supabase Client
   ```javascript
   const createClient = require('supabase')
   const supabase = createClient('https://xyzcompany.supabase.co', 'public-anon-key')
   ```
* [`moment`](https://momentjs.com/docs) - Date and Time library
   ```javascript
   const moment = require('moment')
   const startOfLastWeek = moment().subtract(1, 'weeks').startOf('isoWeek').startOf('day').format();
   console.log(startOfLastWeek)
   // 2024-09-16T00:00:00+02:00
   ```
* [`form-data`]() - Form library
  ```javascript
  var FormData = require('form-data');

  var form = new FormData();
  form.append('my_field', 'my value');
  form.append('my_buffer', new Buffer(10));
  ```
* [`fetch`]() - HTTP Client
  ```javascript
  var fetch = require('fetch')
  const response = await fetch('https://webhook.site');
  console.log(await response.text())
  ```
   
Do you need a library that isn't listed here? Please <a href="https://webhook.baseticket.help">contact support</a>!

### WebhookScript

!["WebhookScript" Custom Action screenshot](/images/webhookscript-in-action.png)

Executes custom scripts using a scripting language that's very similar to JavaScript and PHP.

For more information about WebhookScript, see the [dedicated page](/webhookscript/index.html).

## Webhook.site

Interact with resources from your Webhook.site account with the following actions.

### Get Requests

With the Get Requests action, it is possible to either retrieve or loop over requests sent to a Webhook.site URL, so you can use a URL as e.g. a data store, queue or lookup table.

Furthermore, you can query the requests to be returned using the Webhook.site [Requests API Query Language](https://docs.webhook.site/api/requests.html#search-query-examples), to filter for requests in a detailed manner.

For example, if Repeat mode is on and the Variable Name Prefix is set to $req$, variables like $req.uuid$, $req.method$, $req.content$, $req.created_at$, etc. are created for each Repeat cycle. 

Otherwise, when Repeat is off, variables are created for each request that is returned, e.g. $req.0.uuid$, $req.1.uuid$, etc.

A maximum of 1000 Requests can be processed per action. Only Webhook.site URLs in the same or no group can be used. 

## Multimedia

### Generate PDF

Takes either HTML or markdown input and generates a variable (`$pdf$`) containing the PDF file contents. You can enter this variable in e.g. an Send Email attachment content field, or with the *Modify Response* action (remember adding a `Content-Type: application/pdf` header!)

If you have issues with special characters/scripts rendering as question marks (`?`), make sure you're using a font that supports those characters as the default fonts may not support it. You can import your own fonts using CSS, for example, inserting this HTML snippet in the `<head>` section will import the `Roboto` font from Google Fonts and use it as the default font:

```html
<link href="https://fonts.googleapis.com/css2?family=Roboto" rel="stylesheet">
<style>* { font-family: Roboto }</style>
```

### Resize Image

Takes an image from either a URL or raw image data from e.g. a file upload, email attachment, request response or another action such as Dropbox.

You can enter both width and height to contrain the image in both dimensions, or enter a single dimension.

Check "Keep Aspect Ratio" so that the image keeps the aspect ratio, but doesn't exceed the height and width constraints.

## Google Sheets

!!! note
    Google Sheets should not be used as a database, and have low usage limits. Google Sheets does not provide a way to query data efficiently. Additionally, if you need to import on the order of thousands of rows or make thousands of calls a day, Google Sheets cannot be used due to rate limits and race conditions. We recommend using a database in conjunction with the *Database Query* action.

Google Sheets Custom Actions lets you manipulate and retrieve values from a Google Sheet.

The following Google Sheets Custom Actions are available:

* [Add Row](#add-row) - appends one or more new rows to a table in a spreadsheet
* [Update Row](#update-row) - overwrites one or more cells or rows
* [Get Values](#get-values) - retrieves cell values into variables
* [Find Row](#find-row) - finds the first row where a column has a certain value
* [Upsert Row](#upsert-row) - updates the row where a column has a certain value, or adds it if there is none
* [Delete Rows](#delete-rows) - deletes one or more rows
* [Clear Range](#clear-range) - clears the values of a range of cells
* [Create Spreadsheet](#create-spreadsheet) - creates a new spreadsheet
* [Add Worksheet](#add-worksheet) - adds a worksheet (tab), optionally as a copy of another worksheet
* [Find & Replace](#find-replace) - replaces text in one or all worksheets
* [Get Spreadsheet Info](#get-spreadsheet-info) - retrieves the spreadsheet title and its worksheets

To start, you need to make sure that you have connected a Google account in the Control Panel, [available here](https://webhook.site/providers).

After that, you can select the account in the dropdown when creating the Custom Action.

### Usage Limits

It is important to note that Google will block Write requests (i.e. adding or updating rows) at **60 requests per minute**. After that, the action will temporarily fail with the following error message:

```
Quota exceeded for quota metric 'Write requests' and limit 'Write requests per minute per user' of service 'sheets.googleapis.com' for consumer
```

Therefore, for importing mass amounts of data in a short timespan, Google Sheets is not recommended. Instead, we recommend using the Database Query action.

Additionally, Webhook.site will automatically disable the Add Row, Update Row and Get Values actions if they fail in a way that won't fix itself (e.g. the spreadsheet was not found) or due to quota errors.

### Specifying the spreadsheet

When specifying the spreadsheet, you can either just copy/paste the spreadsheet URL or enter the spreadsheet ID. Variables can be used to specify the spreadsheet.

Click **Load** next to the spreadsheet to load its worksheets and column headers. The worksheets are then shown below the range and worksheet fields, and clicking one fills it in. The column headers (from the first row of the worksheet in the range) are used to label the cells in the value editor, and to pick a column in the *Find Row* and *Upsert Row* actions. Spreadsheets specified using variables can't be loaded in the editor.

### Ranges

Most actions specify a range. A range is the same query as in Google Sheets, e.g. to select A1-C3 in Worksheet "Example", enter `'Example'!A1:C3`. Without a worksheet name, the first worksheet is used.

Ranges can contain variables, e.g. `A$found.row$` to point at the row found with the [Find Row](#find-row) action.

### Values

The Add Row, Update Row and Upsert Row actions take the values to insert. These can be entered in two ways, which you can switch between using the **Visual** and **JSON** buttons:

* **Visual**: Add rows and cells one at a time. Each cell is a text field, and is labeled with its column and header (after clicking **Load**).
* **JSON**: Enter a single value to set one cell, a JSON array to set multiple cells in a row, e.g. `["cell 1", "cell 2"]`, or an array of arrays to set multiple rows, e.g. `[["row 1 cell 1", "row 1 cell 2"], ["row 2 cell 1"]]`.

When switching from JSON to Visual, the value is converted: a single value becomes one cell, and numbers become text.

Variables can be used in the values. When **Formula Mode** is checked, values are parsed like typing them into Google Sheets, so e.g. `=SUM(A1:A3)` becomes a formula and `1,234` a number. If not checked, values are inserted as-is.

### Add Row

Google Sheets automatically finds the "table" (e.g. a homogenous mass of data) at around the range, and adds the values at the bottom. Using *When Adding*, choose whether to insert new rows after the table (moving anything below the table down), or write into the empty rows after it.

If a *Variable Name Prefix* is set, where the rows were added is saved to these variables:

* `variable_name.range` - e.g. `Sheet1!A42:D43`
* `variable_name.sheet` - the worksheet name
* `variable_name.row` - the first row number, e.g. `42`
* `variable_name.last_row` - the last row number, e.g. `43`

### Update Row

Overwrites the cells starting at the range with the values. Multiple rows can be updated at once.

### Get Values

The Get Values Action defines variables based on the values in the range. Since this action can return multiple pieces of data, multiple variables are created, named `variable_name.[row].[column]`, counted from 0.

For example, if you select two columns and two rows, e.g. `A1:B2`, four variables would be defined:

1. `variable_name.0.0` = value of A1
1. `variable_name.0.1` = value of B1
1. `variable_name.1.0` = value of A2
1. `variable_name.1.1` = value of B2

Additionally, the data is available in JSON, with the `variable_name.json` variable being defined, and continuing with the example above, would contain the following JSON:

```json
[
  ["A1","B1"],
  ["A2","B2"]
]
```

The following options are available:

* **Values**: Get values as shown in the sheet (default), unformatted (e.g. `1234.5` instead of `$1,234.50`), or the formulas.
* **Read By**: Read row by row (default), or column by column, which makes the variables `variable_name.[column].[row]`.
* **First row is headers**: The first row of the range is used as headers. Data rows are counted from 0 below the headers, and each cell is also available by its header, e.g. `variable_name.0.Email`. The `variable_name.json` variable becomes a list of objects, e.g. `[{"Name": "Alice", "Email": "alice@example.com"}]`. Characters other than letters, numbers, `_`, `-` and spaces are replaced with `_` in header names.

### Find Row

Finds the first row in a table where a column equals a value, ignoring case and surrounding spaces.

* **Table Range**: The table to search, e.g. `'Customers'!A:E`. The first row can be headers.
* **Column**: The header name of the column to search, e.g. `Email`, or its column letter, e.g. `C`.
* **Value**: The value to look for, e.g. `$request.query.email$`.

The following variables are set:

* `variable_name.found` - `true` if a row was found, otherwise `false`. Use it in a Conditions action with the *is true* or *is false* operator.
* `variable_name.row` - the row number, e.g. `7`
* `variable_name.range` - the range of the row, e.g. `'Customers'!A7:E7`
* `variable_name.sheet` - the worksheet name
* `variable_name.values.[column]` - each cell in the row, counted from 0
* `variable_name.[header]` - each cell by its header, e.g. `variable_name.Email`
* `variable_name.json` - the row as JSON, as an object if the table has headers

The row number can then be used in other actions, e.g. in the range of Update Row (`A$found.row$`) or in Delete Rows.

### Upsert Row

Finds a row like [Find Row](#find-row), and overwrites it with the values, starting at the first column of the table. If no row is found, the values are added as a new row at the bottom of the table instead. This is useful for keeping one row per e.g. customer or order up to date.

Upsert Row takes a single row of values. If a *Variable Name Prefix* is set, `variable_name.action` is set to `updated` or `added`, and the same variables as [Add Row](#add-row) describe where the row was written.

### Delete Rows

Deletes one or more rows, starting at a row number (1 is the first row). Rows below are moved up. If no worksheet is specified, the first worksheet is used. To delete a row found with Find Row, use `$found.row$` as the row number.

### Clear Range

Clears the values of the cells in the range, e.g. `'Sheet1'!A2:E100`. Formatting is kept.

### Create Spreadsheet

Creates a new spreadsheet in the Google account's Google Drive, with an optional comma-separated list of worksheet names. The spreadsheet ID and URL are saved to `variable_name.id` and `variable_name.url`, which can be used as the spreadsheet in other Google Sheets actions.

### Add Worksheet

Adds a worksheet (tab) to the spreadsheet. If *Copy From Worksheet* is set, that worksheet is duplicated instead, which is useful for e.g. a template worksheet with headers and formatting. Both names can contain variables, e.g. to create a worksheet per month.

If *Do nothing if the worksheet already exists* is checked, the action succeeds without doing anything when a worksheet with the name exists; otherwise it's an error. If a *Variable Name Prefix* is set, `variable_name.sheet_id`, `variable_name.title` and `variable_name.created` (`false` if the worksheet already existed) are set.

### Find & Replace

Replaces text in one worksheet, or all worksheets if none is specified. The options are the same as in Google Sheets: *Match case*, *Match entire cell*, *Regular expression* (the replacement can use groups like `$1`) and *Search in formulas*. If a *Variable Name Prefix* is set, the number of cells and rows changed are saved to `variable_name.occurrences` and `variable_name.rows`.

### Get Spreadsheet Info

Retrieves information about the spreadsheet into these variables:

* `variable_name.title`, `variable_name.url` and `variable_name.id`
* `variable_name.sheet_count` - the number of worksheets
* `variable_name.sheets.[index].title`, `.id`, `.rows` and `.columns` for each worksheet, counted from 0. The rows and columns are the size of the worksheet grid, including empty cells.
* `variable_name.json` - all of the above as JSON

## Microsoft

### OneDrive

With Webhook.site, you can now use your Microsoft account to upload and download files in your OneDrive account using the Upload and Download Custom Actions.

### Excel

Using the Excel actions, Webhook.site allows using your Microsoft account to add, update, find and retrieve data in Excel workbooks. The following actions are available:

* Add Rows - adds rows to a table
* Get Values - retrieves cell values into variables
* Update Range - overwrites cells, starting at a cell
* Find Row - finds the first table row where a column has a certain value
* Upsert Row - updates the table row where a column has a certain value, or adds it if there is none

#### Specifying the workbook

The workbook can be specified in two ways:

* A path in your OneDrive, e.g. `/Documents/Orders.xlsx`
* A sharing link, to use a workbook in any OneDrive or SharePoint you can access, e.g. a workbook in Microsoft Teams or shared with you. In Excel, click *Share* &rarr; *Copy link*, and paste the link.

Both can contain variables.

#### Add Rows

To use the Add Rows function, the Microsoft API requires that data is inserted into a Table. Therefore, before starting, make sure you have a Table in your workbook, and enter the correct Table name.

The rows can be entered one cell at a time using the **Visual** editor, or as JSON using the **JSON** editor: an array of rows, each an array of cells, e.g. `[["row 1 cell 1", "row 1 cell 2"], ["row 2 cell 1"]]`. When switching to Visual, the JSON is converted: a single array becomes one row, other values become a single cell, and numbers become text.

<figure markdown="span">
  ![Finding Table name in Excel](/images/excel-table.png){ width="300" }
  <figcaption>Finding Table name in Excel</figcaption>
</figure>

To create a table, select a range and click Insert -> Table.

<figure markdown="span">
  ![Creating a Table in Excel](/images/excel-create-table.png){ width="300" }
  <figcaption>Creating a Table in Excel</figcaption>
</figure>

#### Get Values

Retrieves the values of a range (e.g. `A1:B5`) in a worksheet into variables named `variable_name.[row].[column]`, counted from 0, and `variable_name.json` with all values as JSON.

#### Update Range

Overwrites cells in a worksheet with one or more rows of values, starting at the *Start Cell*, e.g. `A2`. Values starting with `=` are formulas. Rows of different lengths are written one by one, so cells after a shorter row aren't changed.

To update a row found with Find Row, use e.g. `A$found.row$` as the start cell.

#### Find Row

Finds the first row in a table where a column equals a value, ignoring case and surrounding spaces. The column is a column name of the table, e.g. `Email`, or a column letter, e.g. `C`.

The following variables are set:

* `variable_name.found` - `true` if a row was found, otherwise `false`. Use it in a Conditions action with the *is true* or *is false* operator.
* `variable_name.row` - the worksheet row number, e.g. `7`
* `variable_name.index` - the row in the table, counted from 0
* `variable_name.range` - the range of the row, e.g. `Sheet1!A7:E7`
* `variable_name.sheet` - the worksheet name
* `variable_name.values.[column]` - each cell in the row, counted from 0
* `variable_name.[column name]` - each cell by its column name, e.g. `variable_name.Email`
* `variable_name.json` - the row as a JSON object

#### Upsert Row

Finds a table row like Find Row, and overwrites its first cells with the values. If no row is found, the values are added as a new row at the end of the table instead, with empty cells for any remaining columns. Upsert Row takes a single row of values.

If a *Variable Name Prefix* is set, `variable_name.action` is set to `updated` or `added`, along with `variable_name.row`, `variable_name.index` and `variable_name.sheet`.

#### Error: You do not have permissions to open this file in the browser

This error seems to have started happening around Feburary 2024 for some users. All 3rd parties - including Webhook.site - that connect to Microsoft's API are affected. There is no known solution at the moment. We encourage users experiencing this to contact Microsoft Support.

## Amazon Web Services (AWS)

### S3

The following actions are available for AWS S3:

* Create Bucket
* Create Object
* Delete Object
* Get Object (retrieves object contents to a Variable)

In addition to the "official" Amazon endpoints, Webhook.site also supports S3-compatible storages like Google Cloud Storage, DigitalOcean, MinIO, Wasabi and more. The endpoint can be specified when setting up the account in Control Panel.

#### Using with Google Cloud Storage

To use the S3 action with a Google Cloud Storage bucket, do the following:

1. Go to Google Cloud Console &rarr; Cloud Storage &rarr; Settings &rarr; [Interoperability](https://console.cloud.google.com/storage/settings;tab=interoperability)
3. Create keys for either an existing or a new Google Service Account
4. Copy *Access key* in *AWS IAM Key*
5. Copy *Secret* in *AWS IAM Secret*
6. Enter `https://storage.googleapis.com` in *Custom Endpoint*

<figure markdown="span">
  ![Using S3 with Google Cloud Storage credentials](/images/google-cloud-storage-setup.png){ width="300" }
  <figcaption>Using S3 with Google Cloud Storage credentials</figcaption>
</figure>

When creating the S3 action, you can leave the *Region* field blank.

### CloudFront

The "Create Invalidation" action allows you to dynamically create a CloudFront cache invalidation as a Custom Action. Both the Distribution ID and the paths to be invalidated are replaced with Webhook.site Variables.

## Discord

With the Discord Custom Action, you can send messages to a specified channel (Each bot account uses a specific channel, so you can connect more accounts to send to different channels or servers.) In addition, you can choose a custom username and avatar image for the bot user.

!["Discord" Custom Action screenshot](/images/discord.png)


## Slack

With the Slack Custom Action, you can easily use Slack's Webhook URLs to send messages to a channel.

## Dropbox

The Dropbox integration has access to the entire contents of your dropbox, and currently the following actions are available:

* Create Folder
* Download File
* Upload File
* Delete File
* Delete Folder
* Get Link - creates a temporary download link for any file in your Dropbox, and saves it in a variable.

## HubSpot

With the HubSpot application, you can create Contacts in our HubSpot CRM system. (This action is new, and we're still exploring possibilities - if you want more capabilities for the HubSpot action, please [let us know](https://webhook.baseticket.help)!)

!["HubSpot" Custom Action screenshot](/images/hubspot_action.png)


## X (formerly known as Twitter)

The X Integration supports the following actions using X's API:

* Post Tweet

## RabbitMQ

The RabbitMQ Integration allows you to publish and consume messages from a RabbitMQ queue by specifying the server connection details.

## Pushed

With the Send Push Notification action, you can easily send push notifications to your mobile devices using your Pushed.co account.

!["Pushed" Custom Action screenshot](/images/pushed.png)

With a [free Pushed.co account](https://pushed.co/pricing), you can send up to 1000 push notifications a month.

## ntfy.sh

Allows you to easily send push notifications to your browser, phone, watch, etc. Simply download the ntfy.sh app, subscribe to your topic name and send a message to the topic name via this Custom Action. No account required.

App download links: 

* <a href="https://apps.apple.com/us/app/ntfy/id1625396347" target="_blank">App Store</a> 
* <a href="https://play.google.com/store/apps/details?id=io.heckel.ntfy" target="_blank">Google Play</a>
* [Browser](https://ntfy.sh/app)
