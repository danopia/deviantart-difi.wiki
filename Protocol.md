# Request
DiFi calls are sent to `/global/difi/`. HTTP request verbs are either `GET` or `POST`, based on the type of action requested (auth-dependent actions always use POST).  A list of DiFi call requests are sent in the `c[]` param; more than one call may be performed per HTTP request. Each call names an object to perform the call on, a method to call on the object, and a list of params.

## GET requests
GET requests are usually used to gather public or personal information. 
Some actions will require authentication, which usually depend on sending login cookies (e.g. `auth` and `userinfo`) alongside your request.
Userscripts are usually using the Browser's Cookie-Container automatically, website-javascript or executables need to store the cookies when logged in, though, so GET-requests work correctly.

Rule of thumb is, if you can access the call _without being logged-in_ you probably will not need authorization cookies.

## POST requests
POST requests are used to either perform actions or acquire private information.
These requests require not only the `POST` transmitting method and the browser's cookies as identification but are often also checked for their source of call (e.g. the "Referer" header).  This means that most POST requests will fail if you don't start them from a deviantart page.

POST requests are often the DiFi object's method of choice to either receive or transmit data, even when a GET request could be used instead. This may be due to the length limitations of GET requests.

## URL
The url consists of the request-parameters and a transmission-parameter.

**Example:**

    "http://www.deviantart.com/global/difi/?c[]="MessageCenter","get_views", ["123123","oq:devwatch:0:48:f:tg=deviations"]&t=json"

The `c[]` parameter contains the request parameters and can be given either delimited with `,` like this or using the old way like this:

    "http://www.deviantart.com/global/difi/?c[]="MessageCenter";"get_views";"123123","oq:devwatch:0:48:f:tg=deviations"&t=json

you can put multiple similar (same class and method) requests into one url using the first notation and repeating the `[]` part:

    "http://www.deviantart.com/global/difi/?c[]="MessageCenter","get_views",["123123","oq:devwatch:0:48:f:tg=deviations"],["123123","oq:devwatch:48:48:f:tg=deviations"]&t=json"

Or by adding a second `c[]` parameter using any class/method/notation you like:

    "http://www.deviantart.com/global/difi/?c[]="MessageCenter","get_views",["123123","oq:devwatch:0:48:f:tg=deviations"]&c[]="MessageCenter","get_views",["123123","oq:devwatch:48:48:f:tg=deviations"]&t=json"

The second Parameter t is the transmission-parameter. 
* *json* – gives you the response as JSON string
* *xml* – gives you a xml-page
* *php* – gives you a multi-dimensional PHP array
* *page* – gives you a deviantart.com page with an JSON-Object `REMOVED`
* *default* – gives you a table `REMOVED`

It is also possible to access DiFi via "http://www.deviantart.com/global/difi.php" with the same results.

# Response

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