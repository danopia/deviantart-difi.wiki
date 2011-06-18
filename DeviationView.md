## getExtrasHTML
Used to load a deviation's page, including comments and descriptions. Probably also includes the deviation itself for literature (TODO).

### Usage
* When loading a deviation with a hashtag on the URL.
* Clicking a deviation on a browse page.

### Params
* `deviationid`: number
* `???`: string (""), doesn't appear to do anything
* `???`: object ({})
* `extras`: object (below entries are OPTIONAL, but this hash needs to exist)
  * `is_referred`: boolean (i.e. 0)
  * `origin`: string (i.e. "dynamic_first_click")
  * `is_new_tab`: boolean (i.e. 1)

### Response
Returns a heck of a lot of HTML in the [[Dialog]] style, except instead of `html` there's `html_col1` and `html_col2`. Also includes a pageData object with some useful data.

    {"html_col1":"<div id=\"artist-comments\" class=\"\"> . . .    <\/div>\n    ",
     "html_col2":"        <div class=\"iconset-art icons vicons devlinkzone\"> . . .<\/iframe>\n        <\/div>",
     "css":"",
     "downloads":{ . . . },
     "dwaitcalls":[],
     "pageData":{
       "deviationid":196717409,
       "catpath":"photography\/nature\/sky",
       "pimp_deviation_artist":"nicicolourful",
       "deviation_width":"900",
       "deviation_height":"675",
       "addtofavs_abtest":"below",
       "pimp_me":"danopia"},
     "deps":[
       ["v6core.css","http:\/\/st.deviantart.net\/css\/v6core.css",89880295906,{"media":"Screen,Projection,TV"}],
       ["v6core_jc.js","http:\/\/st.deviantart.net\/css\/v6core_jc.js",113139965228,null],
       ["v6loggedin_jc.js","http:\/\/st.deviantart.net\/css\/v6loggedin_jc.js",37535503162,null]],
     "title":"Sunrise by ~nicicolourful"}

## getMainHTML
Seen in the wild when a full packet capture wasn't running. Was called along with getExtrasHTML.

### Usage
* Not sure (TODO)

### Params
* `deviationid`: number

### Response
Returns a [[Dialog]] and some deviation info. An image URL can be scraped from the HTML if you want it.

    {"html":" . . . ",
     "downloads":[],
     "title":"A Cabin on the Lake by ~Coz-man on deviantART",
     "css":"",
     "deps":[],
     "dwaitcalls":[],
     "pageData":
      {"deviation_height":"683",
       "catpath":"photography/nature/landscapes",
       "deviation_width":"1024",
       "pimp_deviation_artist":"Coz-man",
       "deviationid":190209552}}