# General

## Usage
The DiFi is an extensive RPC/AJAX centric service that enables pages to communicate with the DeviantArt servers. 

This includes:
- Getting data (such as Deviation and User information)
- Performing actions (such as adding a Deviation to Favourites)
- Populating the pages (such as the Deviation page on browsing different pages)

This API was introduced in deviantART v5 and is used up until DeviantArt v9.

# Requests
* The url consists of the request parameters and a transmission parameter. The transmission parameter (**`t`**) controls the format of response.
* Each call (**`c[]`**) names a class object to perform the call on, a method to call on the object, and a list of params.
* HTTP request verbs are either **`GET`** or **`POST`**, based on the type of action requested.
* A single DiFi request can carry _multiple_ method calls, denoted as `calls` in both requests and responses.

## Authentication
DiFi calls can either **require authentication** or **don't**, based on the action that is being performed.

Rule of thumb is, if you can access the call _without being logged-in_ you probably will not need authorization cookies.

Most `GET` requests that _only retrieve data_ and don't perform any actions will generally not require authentication.
On the other hand, any type of requests that require authorization (e.g. `POST` requests) will require authentication.

Auth-dependent actions use the **userinfo** (**`ui`**) parameter.

## Format
Each request is broken down into the following sections:

- **Base URL** – The base URL that the API accepts requests on
- **Parameters** – the HTTP parameters that are passed to the API
    * `c[]` – an array containing the request calls
    * `t` – the response format
    * `ui` – the `userinfo` cookie token (optional)

#### Example
    http://www.deviantart.com/global/difi/?c[]="Class","method",["arg1","arg2","etc"]&t=json

### Base URL
DiFi calls are sent to either: `/global/difi/` or `/global/difi.php`

It is also possible to access DiFi via http://www.deviantart.com/global/difi.php with the same results.

### Method Calls
A list of DiFi call requests are sent in the `c[]` parameter, thus more than one call may be performed per HTTP request.

The `c[]` parameter contains the request parameters and is delimited with `,` like this:

    ?c[]="Class","method",["argument1","argument2","argument3","etc"]

To make a call with *more than one set of arguments* to the same class and method, you can append the arguments array like this:

    ?c[]="Class","method",["argument1","argument2"],["argument3","argument4"]

This means that you can put multiple calls that share the same class and method into a single url request, using the first notation and repeating the `[]` part per needed.

You can also put several calls that **don't share** the same class or method in a single request, by adding a second `c[]` parameter using any class/method/notation you like:

    ?c[]="Class","method",["argument1","argument2"]
    &c[]="AnotherClass","other_method",["argument1","argument2"]
    &c[]=...

DiFi also supports an _older_ format, that has a more simple format, but doesn't work with multiple calls.

    ?c[]=Class;method;argument1,argument2,argument3,etc

**Example:**

    http://www.deviantart.com/global/difi.php?c[]=Class;method;argument1,argument2,argument3,etc

### Transmission Parameter
The second parameter in the url, `t`, is responsible for the response encoding.
* **json** — gives you the data output in the standard [JSON-formatted](https://www.json.org/) string
* **xml** — gives you a XML document that can be parsed by XML readers
* **php** — gives you a multi-dimensional PHP array that can be deserialized in PHP scripts
* **page** — gives you an HTML page with an JSON object encoded in it `REMOVED`
* **default** — gives you a human-readable table which is only suitable for testing `REMOVED`

### Userinfo Parameter
The third parameter, dubbed **`ui`**, is often required for `POST` calls.

Sometimes, in a call this argument should be set in order for your call to work correctly. This is probably used to help prevent XSRF (Cross Site Request Forgery) as this has been a problem on deviantART in the past.

The value of the `ui` parameter equals the value of `userinfo` cookie.

## HTTP Methods
DiFi requests can be made with either `GET` or `POST` verbs.

### GET requests
`GET` requests are usually used to gather public or personal information. 
Some actions will require authentication, which usually depend on sending login cookies (e.g. `auth` and `userinfo`) alongside your request.
Userscripts are usually using the Browser's cookie container automatically, while website javascript or executables need to store the cookies when logged in, so GET-requests work correctly.

## POST requests
`POST` requests are used to either perform actions or acquire private information.
These requests require not only the `POST` http method and the browser's cookies as identification, but are often also checked for their source of call (i.e. the "Referer" header).  This means that most POST requests will fail if you don't start them from a deviantart page.

POST requests are often the DiFi object's method of choice to either receive or transmit data, even when a GET request could be used instead. This may be due to the length limitations of GET requests.

# Response
The DiFi response can be encoded in a variety of formats, such as **json**, **xml** and **php**.

DeviantArt by default uses the JSON format in the [[DiFi object]], and many userscripts also follow the same principle.

Unless you need **XML** format in your project, or are more comfortable dealing with XML, it's probably a better idea to use **JSON** in your projects as well.

## JSON
A barebone DiFi response of type `json` will look like this:

### SUCCESS example
```json
{
    "DiFi": {
        "status": "SUCCESS",
        "response": {
            "calls": [ ..., ..., ..., ... ]
        }
    }
}
```

### FAIL example
```json
{
    "DiFi": {
        "status": "FAIL",
        "response": {
            "error": "DiFi Request Failed",
            "details": "c[] argument not specified"
        }
    }
}
```

The response in encapsulated in the `DiFi` property, which is of type `object`.  This can be used to parse the response via custom DiFi handlers, and/or identify if your DiFi call was recognised and executed by DeviantArt servers.

The `DiFi` object will contain exactly **two** properties, a `status` and a `response` property.
* The `status` property will be either `SUCCESS` or `FAIL`.
* The `response` property will contain a list of each call.

| Name     | Value     | Explanation                                             |
| -------- | --------- | ------------------------------------------------------- |
| `status` | `SUCCESS` | The `c[]` calls were correctly identified and executed. |
| `status` | `FAIL`    | The request was failed due to reason specified in the `error` and `details` properties. |

Most calls to DiFi should have a `status` value of `SUCCESS`, even if _any_ of the subsequent calls themselves are failed.
Therefore, if you get a `status` value of `FAIL`, something is wrong.

### Format of the `calls`

If everything went successful, you will have a `calls` property which will be an `array` containing an `object` for each of your calls.

Here's an example of `calls` property:

```json
[
    {
        "request": {
            "class": "MyClass",
            "method": "placebo_call",
            "args": [ ..., ..., ... ]
        },
        "response": {
            "status": "...",
            "content": ...
        }
    }
]
```

As you see, _each call_ will contain exactly **two** properties:
* `request` – which will contain your _request_ details that you have sent.  (This could be handy for debugging purposes.)
* `response` – which will contain _the result of_ DeviantArt servers processing your call.  This property will contain:
     - `status` – the status of executing your call
     - `content` – the _return content_ of your processed call.  Could be either null, or an object.


| Name     | Value         | Explanation                                             |
| -------- | ------------- | ------------------------------------------------------- |
| `status` | `SUCCESS`     | The operation was executed successfully.                |
| `status` | `NOEXEC_HALT` | Something prevented the operation from being executed.  |
| `status` | `FAIL`        | The request was execute but it was failed.              |

#### Notes
* The `SUCCESS` and `FAIL` denote that the call was _executed_, irregardless of being successful or not.  However, `NOEXEC_HALT` denotes that the call was not even attempted to be executed at all.
* Any error reasons will be specified in the `error` and `details` properties of the `content` property.
* The `status` for each call _differs_ from the root `status` property, and it denotes whether the execution of this particular call was successful.  (`DiFi_result.response.calls[0].response.status`)
* On some calls, the content response will always return NULL.  Check for the `status` field to see if the operation was successful.

#### `NOEXEC_HALT` Example
```json
    "status": "NOEXEC_HALT",
    "content": {
        "error": "DiFi method is non-const in const execution state",
        "details": "User::usernameAvailable"
    }
```

#### Possible `NOEXEC_HALT` error messages
- **DiFi method is non-const in const execution state**
    - When using incorrect HTTP verb for request
- **DiFi method not registered**
    - When calling non-existent methods (e.g. removed calls)
- **DiFi argument count mismatch**
    - When calling a method with less or more arguments than needed
- **DiFi argument validation error**
    - When the passed arguments to a method are not in a valid form
- **DiFi Security Access Error** (`ERR_DIFI_ACCESS_DENIED`)
    - When making a request without being logged-in
    - When making a request that you don't have the privilege to do so
    - **Details:** `access was not granted by any rule`.

# Scripting

## DiFi object
The `DiFi` object is responsible to handle DiFi calls in the DeviantArt website, and can be used by either native calls or user-script calls to perform actions on the site.

More information is [here](../DiFi-object).

## Userscripts
More about sending Requests is available in [[JS Access]].