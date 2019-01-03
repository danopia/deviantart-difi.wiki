## DiFi object
The `DiFi` object is a globally defined javascript end-point that is responsible to handle the DiFi calls in the DeviantArt website.  The object is defined in the [`deviantart-network.js`](https://web.archive.org/web/20181215223503/https://s.deviantart.net/css/deviantart-network.js) file and communicated with the DiFi backend which is written in PHP.

More examples is available in the [[JS Access]] page.

**More information about the DiFi object can be acquired by studying the [`/jms/lib/difi.js`](https://web.archive.org/web/20190103141327/https://s.deviantart.net/styles/jms/lib/difi.js) file.**

## Methods
* **push** (_`type`_, _`api`_, _`method`_, _`args`_, _`callback`_, _`callback_obj`_)
* **pushPost** is an alias of **`push`**`('post', ...)`
* **send**

### Additional methods
* **pushPrivateGet** is an alias of **`push`**`('private', ...)`
* **pushPublicGet** is an alias of **`push`**`('public', ...)`

## Examples

```javascript
// Set an example object to hold our data
var options = { "friendid": "37591934" }

// This is the example callback
var cb = function(success, data) {
	if (!success) {
		// . . . handle errors
		alert("The DiFi call that we made was not successful.");
		return DiFi.stdErr('', data.response.content);
	}
	else {
		// Get the call contents
		var content = data.response.content;  // console.log(content);

		// Get the `realname` content as an example:
		var real_name = content.realname;
		alert( `The userid ${options.friendid}'s realname is: ` + real_name );
	}
}

// Create a new DiFi call and push it to the queue
DiFi.pushPost("Friends", "getFriendAttributesAndGroup", [ options.friendid ], cb );

// Now send our request
DiFi.send();
```
