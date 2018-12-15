## GET requests
GET requests are usually used to gather public or personal information. 
Some actions will require authentication, which usually depend on sending login cookies (e.g. `auth` and `userinfo`) alongside your request.
Userscripts are usually using the Browser's Cookie-Container automatically, website-javascript or executables need to store the cookies when logged in, though, so GET-requests work correctly.

### URL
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
* *json* gives you the response as JSON string
* *xml* gives you a xml-page
* *php* gives you a multi-dimensional PHP array
* *page* gives you a deviantart.com page with an JSON-Object (removed)
* *default* gives you a table (removed)

It is also possible to access DiFi via "http://www.deviantart.com/global/difi.php" with the same results.

## POST
Post-requests require not only the post-transmitting-method and the browser's cookies as identification but are often also checked for their source of call. This means most POST-requests will fail if you don't start them from a deviantart-page.

More about sending Requests is available in [JS Access](../JS_Access).

## DiFi object
The `DiFi` object is responsible to handle DiFi calls in the DeviantArt website, and can be used by either native calls or user-script calls to perform actions on the site.

More information is [here](../DiFi-object).