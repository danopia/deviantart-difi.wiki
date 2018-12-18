## General Information:
* Most calls inside the GrusersModules require Post Messages
* the userid can be fetched by dA's html code 
    * using code-injection: `var id=deviantART.deviant.id`
    * using userscript's unsafeWindow: `var id=unsafeWindow.deviantART.deviant.id`
    * parsing dA's html code matching: `if (!window.deviantART) deviantART = {};deviantART.deviant ={"loggedIn":true,"browseShadows":true,"username":"Dediggefedde","symbol":"=","usericon":35,"id":3396247,"`
* the pageid has to be fetched on the page that is targeted (in this case mostly profile pages). This works similar like the userid, however as it is a key, not a value, the first two ways need to look more like 
    var pageid=0;
    for(pageid in deviantART.pageData.user_page_permissions) break;
* a lot of those functions were fetched from the gist paste at https://gist.github.com/ConnorA/1033594 and are undocumented and untested
* Further information can be acquired by studying the [`v6gruser.js`](https://web.archive.org/web/20181205134108/https://st.deviantart.net/css/v6gruser.js) file.

## addModuleCommit
Commits the modules, saving the changes for future visitors.

### Usage
* Called when closing the modules modal dialog.

### Params
* `userid`: string (i.e. "160230")
* `pageid` (?): string (i.e. "324391")
* `moduleid` (?): string (i.e. "344422741")

### Response
Returns `null` on success.

## displayModule
Fetches the HTML to display a module.

### Usage
* Used when a module is loaded after the page, i.e. when a module is only shown when expanded from a menubar item.
* Used to generate an HTML preview in some cases (e.g. Cakes Badge page, Group Admin Staff page, Forum page, etc)

### Params
* `pageid`: string (i.e. "16020530")
* `moduleid`: string (i.e. "324398324")
* `module` (?): string (i.e. "index", "stats_pageviews", "config_bar", "config" or "generic")
* `arguments`: array (i.e. `{offset: "10"}`, `{"badgeid":"4588722"}`, `{"action":"preview","topic_text":"rere"}` or `[]`)

### Response
Returns a classic [[Dialog]], with the additional fields "frame_behavior" and "has_errors". Basic framework:

    {"html":" . . . ",
     "frame_behavior":
      {"log":true,
       "delete":true,
       "edit":true,
       "edit_view":"config"},
     "has_errors":false,
     "css":"",
     "dwaitcalls":[],
     "pageData":[],
     "deps":[],
     "title":null}

**Note**: `"delete":true` is only present if it is true.

##fetchModuleList 
###Usage
When editing a user's profile page

### Params
* `owner_id`: integer
* `module_id`: integer


## findAndDisplayModule

### Params
* `pageid` or `userid`: number (i.e. 16020530, 27200967)
* `???`: string (i.e. "hidden", "frontroom", "backroom")
* `module`: string (i.e. "submit_to_groups", "joinrequest", "recruitment")
* `view`: string ("generic")
* `options`: hash (`{"deviationid":209522027}`) or empty array

### Response
Returns a [[Dialog]] with a *LOT* of HTML.


## positionModule
Saves a module config.

### Usage
* Called when exiting a module's settings screen.

### Params
* `ownerid` (?): string (i.e. "160205")
* `pageid`: string (i.e. "16020530")
* `moduleid` (?): string (i.e. "344422741")
* `name`: string (i.e. "top_left", list in Response section)
* `position`: number, post-move
* `version` (?): number, pre-move

### Response
Returns an object describing the complete page layout, in order to refresh the UI. Example:

    {"layout":
      {"top_bar":  [{"moduleid":324398324,"position":1,"version":1}],
       "top_left": [{"moduleid":324398325,"position":2,"version":2},
                    {"moduleid":324398326,"position":3,"version":2}],
       "top_right":[{"moduleid":324398327,"position":1,"version":1},
                    {"moduleid":324398329,"position":2,"version":1},
                    {"moduleid":324398328,"position":3,"version":1}],
       "mid_left": [{"moduleid":324398330,"position":1,"version":1}],
       "ad_zone":  [{"moduleid":324398331,"position":1,"version":1}],
       "bottom_right":
                   [{"moduleid":324398332,"position":1,"version":1}]}}


## save
Saves a module config.

### Usage
* Called when exiting a module's settings screen.

### Params
* `userid`: string (i.e. "160530")
* `gallery_id`: string (i.e. "322741")
* `module` (?): string (i.e. "config_bar", "bpp_config", "note_preview", "submit", "config" or "generic")
* `config`: object 
    **e.g.:**
    - `{"version":"0","featured_id":"190632014","display_mode":"0","customtext":""}`
    - `{"tab":"why_bar","version":"49","validate_token":"2cd9f44a12c40413589c","validate_key":"1477554338","tagline":"super interesting tagline","really_realname":"this is my real name","gender":"m","gender_display":"1","dob_public_display":"1","countryid":"81"}`
    - `{"version":"6","returnview":"index","topicid":"0","subject":"This is the text in title!","topic_text":"rere","icon":"0","header":"","css":"","footer":""}`
    - `{"badgeid":"13043542","note_title":"This is a title","note_body":"This is a body"}`
    - `{"roleid":"2351847","message_text":""}`

### Returns
Returns a [[Dialog]] like `displayModule`, except with `"view":"generic"` instead of `"has_errors":false`.

## addAndCommitModule

### Usage
* not yet documented

### Params
* `module_id`:string,
* `page_id`:string,
* `module_name`:string,
* `unknown`:string, e.g. 'mid-left'
* `position`:integer, = 1
* `viewname`:string,  = 'generic'
* `boolean`:bool = true


## addPreviewModule

### Usage
* used to display the little left bar in your message center with your groups icons.

### Params
* `module_id`:string,
* `page_id`:string, 
* `module_name`:string

### Response
* responds contains the HTML code that is display for the groups in your message Center.

### Example
    //var DiFi=unsafeWindow.DiFi; // needed for userscripts
    DiFi.pushPost("GrusersModules","addPreviewModule",["3396247","6010785","group_list"],function(success, data){
        console.log(data.response.content.html); //conteins the response HTML
    });
    DiFi.send();

## removeModule

### Params
* `id`
* `id`
* `id`

## fetchPageList

### Usage
* not yet documented

### Params
* `userid`:string

## fetchLayoutList

### Usage
* not yet documented

### Params
* `group_id`:string,
* `layout_type`:string e.g. 'group.' + the page_name 


## setPageLayout

### Usage
* not yet documented

###Params
* `group_id`:string,
* `page_name`:string,
* `layout_to_changes_value `:string


## renamePage

### Usage
* not yet documented

### Params
* `group_id`:string,
* `page_id`:string


## addPage

### Usage
* not yet documented

### Params
* `group_id`:string,
* `page_name`:string
* `position `:string

## destroyModule

### Usage
When clicking on "Cancel" when previewing a module on "Edit Page".

## addModule
undocumented

## moduleCallback
undocumented

## preview
undocumented