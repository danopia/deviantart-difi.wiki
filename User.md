## getGiveMenu
Loads the dynamic Give menu on Deviant's pages.

### Usage
* When loading the Give menu.

### Params
* `deviant`: string, names the target page (i.e. "BrenTayB")

### Response
Returns a [[Dialog]] object, which resembles:

    {"css":"",
     "dwaitcalls":[],
     "pageData":[],
     "deps":[
       ["v6extra.css","http:\/\/st.deviantart.net\/css\/v6extra.css",32862160907,{"media":"Screen,Projection,TV"}],
       ["v6core.css","http:\/\/st.deviantart.net\/css\/v6core.css",89880295906,{"media":"Screen,Projection,TV"}],
       . . .
       ["drawplz_brushes_jc.js","http:\/\/st.deviantart.net\/css\/drawplz_brushes_jc.js",61771183451,null]],
     "title":null,
     "html":"    <div class=\"pager2\" style=\"display:none\"> . . . <\/div>\n    "}

## setStatus
Sets your user status.

### Usage
* Called when you change your status in the UI, i.e. to online or offline.

### Params
* `status`: string/number (i.e. `"0"` or `"1"` or `2`) (TODO: which is what?)

### Response
Returns `null` on success.