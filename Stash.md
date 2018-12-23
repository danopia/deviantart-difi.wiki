More information about this class can be obtained by studying the [`stash.js`](https://web.archive.org/web/20181222071054/https://s.deviantart.net/css/stash.js) and [`stash.page.js`](https://web.archive.org/web/20181222071735/https://s.deviantart.net/css/stash.page.js) file.

## lookup_email

### Params
* `username`: string

## create_journal
undocumented

### Params
Example: `["15722926","Devious Journal Draft","","-1",{"skinid":"12655479","skin_authorid":"15722926","fullview":false,"song":"","book":"","movie":"","game":"","food":"","drink":"","flip":true}]`

## update_journal
undocumented

### Params
Example: `["642421342","0","Devious Journal Draft","",{"skinid":"12655479","skin_authorid":"15722926","fullview":false,"song":"","book":"","movie":"","game":"","food":"","drink":"","flip":true}]`

## get_groups_having_skins
undocumented

### Params
none

## get_skins
undocumented

### Usage
* Called when accessing skins. Returns list of installed Skins for a any user.

### Params
* `username`: string (e.g. "hq")

### Response
An array containing arrays.

## get_pager_html
undocumented

### Params
* `current_folderid`: string (e.g. "4299857874503359")
* `view`: string (e.g. "root")
* `offset`: string (e.g. "0")
* `limit`: string (e.g. "360")

## save_defaults

### Params
* `deviationid`
* `defaults`

Example: `["629604259",{"groups":{},"generate_track_id":true,"generate_track_type":"ga_submit_new","notify_devwatch":true,"authoronly":false,"image_size":"0","more_options":true,"more_pubmods":true,"remember_settings":false,"agreements":{"accept-submission-policy":true,"accept-tos":true},"gallery":{"27202808":false},"print":false,"auto_print":true,"application":false}]`

## fetch_thumb_preview_for_deviationids

### Params
* object

## get_delta
undocumented

### Params
* `cursor`

## get_cursor
undocumented

### Params
None

## publishto
undocumented

### Params
* `deviationid`
* `options`

## update_schedule
undocumented

## check_schedule
undocumented

## check_deviation_for_submission
undocumented

### Params
* `deviationid`
* `options`

## get_skins_picker
undocumented

### Params
* `???` : object

## space
undocumented

## getHeaderHTML
Returns the Stash webpage header in HTML format. Pretty much just contains the menubar.

### Params
None
