## GET requests
Sending GET-requests using userscripts is pretty easy and in multiple ways possible.

### GM_xmlhttpRequest
This built-in feature of userscript should be the matter of choice if you need cross-site-requests. This means you want to access pages with a different domain. As this is a security-issue, allowing websites to contact each other when you open them, its usually forbidden. 

GM_xmlhttpRequest however, is able to do cross-site-requests. On the downside, not all script-handler are supporting it fully. Currently, Greasemonkey, Tampermonkey and Violentmonkey are supporting this feature.

You need the **@grant GM_xmlhttpRequest** tag in your userscript to use this feature.

This is also an asynchronous call as you can see that we give it a callback function for onload. This means the script won't wait for the call to finish but will do it in background. Things you want to do afterwards should be called in the callback. Please don't use `while(true){if(finished)break;}` to wait as it will freeze the browser.

Example:

    GM_xmlhttpRequest({
    	method: 'GET',
    	url: "http://www.deviantart.com/global/difi/?c[]=\"MessageCenter\",\"get_views\",[\""+userid+"\",\"oq:devwatch:"+offset+":48:f:tg=deviations\"]&t=json",
    	onload: function(xhr) {
    		var data = JSON.parse("(" + xhr.responseText + ")");
    		console.log(data);
    		console.log(data.DiFi.response.calls[0].response.content[0].result.hits);
    	},
    	onerror: function(data){
    		console.log(data);
    	}
    });

### jQuery
Jquery requires an additional library which can be loaded using @request or using @grant unsafeWindow, which allows accessing a site's own global variables. 

This is also an asynchronous call but without cross-site-access. But you can use it within a website if you load the library.

Example:

    var $=unsafeWindow.jQuery;
    var url="http://www.deviantart.com/global/difi/?c[]=\"MessageCenter\",\"get_views\",[\""+userid+"\",\"oq:devwatch:"+offset+":48:f:tg=deviations\"]&t=json";
    $.get(url,function(xhr) {
    	var data = JSON.parse("(" + xhr.responseText + ")");
    	console.log(data);
    	console.log(data.DiFi.response.calls[0].response.content[0].result.hits);
    });

### xmlHTTP
The native Javascript-call would be using xmlHTTP. It doesn't require an external library and it a synchronous call, so your script will wait until it's finished. You can avoid this by calling it using `setTimeout(request,0);`. It also doesn't support cross-site-requests.

Example:
   
    var url="http://www.deviantart.com/global/difi/?c[]=\"MessageCenter\",\"get_views\",[\""+userid+"\",\"oq:devwatch:"+offset+":48:f:tg=deviations\"]&t=json";
    xmlHttp = new XMLHttpRequest();
    xmlHttp.open( "GET", theUrl, false );
    xmlHttp.send( null );
    var data = JSON.parse("(" + xmlHttp.responseText + ")");
    console.log(data.DiFi.response.calls[0].response.content[0].result.hits);

## POST
In principle all those calls above also can do POST-requests. However, as stated in [[Protocol]] deviantart makes sure post-requests, which usually are doing things like watching, favouring, giving Llamas or deleting an account, are done only using their page.
This problem can be circumvented using Userscripts to inject auto-executing code.

### Injecting
For example the following function takes another function, injects it, calls it afterwards and removed it from the page again (taken from the AMALL userscript):

    var contentEval = function(source) {
        if ('function' == typeof source) {
        source = '(' + source + ')();'
        }
        var script = document.createElement('script');
        script.setAttribute("type", "application/javascript");
        script.textContent = source;
        document.body.appendChild(script);
        document.body.removeChild(script);
    }

A different option is again to use @grant unsafeWindow to get access to the built-in deviantart-functions.

Whatever we do, at the end, we need to access to the `DiFi` object

### `DiFi` object
We can do a lot of useful stuff using the `DiFi` object.  You'll mostly only need two methods: `pushPost` and `Send`.

With `pushPost` you can send one post-url into a buffer. This works multiple times and it will be worked on in the order you pushed it in. To start processing your requests, you need the `Send` method.

More information is available on the [[DiFi object]] article.

Example (from dAHub Contest Widget)

    var DiFi = unsafeWindow.DiFi;
    DiFi.pushPost("Comments","preview_v2",["zwiicon","1","1","426223868"],function(success, data){
        var imgrex=/<a (?:[^>]*?)><img (?:[^>]*?)><\/a>/gi;
        var iconlist=data.response.content.match(imgrex);
        $("<div id='dahub_icon_temp'>").attr("data",JSON.stringify(iconlist)).appendTo($("body"));
        $("#dAhub_CM_Tab.selected").click();
    });
    DiFi.send();

Many more examples can be found [here](https://web.archive.org/web/20181215222806/https://s.deviantart.net/css/deviant3.js) by studying the **`deviant3.js`** file.