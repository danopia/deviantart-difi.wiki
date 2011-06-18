This object deals with anything Muro-related.

## get_buy_modal
Returns the [[Dialog]] to buy brushsets for you/others.

### Usage
* Used when buying brushsets for others/self.

### Params
* `brushpack`: number (i.e. 2 for dragon pack, 3 for bottlebrush pack)
* `deviantid`: number, Deviant you want to buy brushesets for

### Response
Returns a typical modal dialog, with HTML and CSS.


## get_brushes
Returns a brushset for Muro. Also returns a list of brushsets for sale if you are willing to scrap them from JS.

### Usage
* When loading an inline Muro (possibly full Muro too?)

### Params
* `brushset`: number (i.e. 0 for default)

### Response
Returns the brushset as DWaitCalls in a [[Dialog]]. For example:

    {"html":"",
     "css":"",
     "dwaitcalls":[
       [["jms\/pages\/drawplz\/gBrushList.js",
         "jms\/pages\/drawplz\/brushes\/webink.js",
         "jms\/pages\/drawplz\/brushes\/basic.js",
         . . .
         "jms\/pages\/drawplz\/brushes\/yarn.js"],
       "   window.gBrushList.addBrush(WebinkBrush); . . . brushes:['Splatter','Heat','Concrete','Rough']}    ];\n"]],
     "pageData":[],
     "deps":[
       ["v6core_jc.js","http:\/\/st.deviantart.net\/css\/v6core_jc.js",113139965228,null],
       ["canvas_draw_pre_jc.js","http:\/\/st.deviantart.net\/css\/canvas_draw_pre_jc.js",20758573623,null],
       ["canvas_jc.js","http:\/\/st.deviantart.net\/css\/canvas_jc.js",3900769378,null],
       ["newbean_jc.js","http:\/\/st.deviantart.net\/css\/newbean_jc.js",3012370353,null],
       ["drawplz_brushes_jc.js","http:\/\/st.deviantart.net\/css\/drawplz_brushes_jc.js",61771183451,null]],
     "title":null}


## inline_html
Returns the HTML for an inline Muro instance.

### Usage
* When loading Muro in a comment.

### Params
None.

### Response
Returns a simple [[Dialog]] with only htmlContent (and a long one).


## load_user_settings
Returns the user's muro settings.

### Usage
* When loading Muro.

### Params
None.

### Response
For me it returns:

    {"settings":false}

Might change if I change some settings (TODO)