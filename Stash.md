## lookup_email
### Params
* `username`: string

## create_journal
### Params
undocumented, but there are some
Example: `["15722926","Devious Journal Draft","","-1",{"skinid":"12655479","skin_authorid":"15722926","fullview":false,"song":"","book":"","movie":"","game":"","food":"","drink":"","flip":true}]`

## update_journal
### Params
undocumented, but there are some
Example: `["642421342","0","Devious Journal Draft","",{"skinid":"12655479","skin_authorid":"15722926","fullview":false,"song":"","book":"","movie":"","game":"","food":"","drink":"","flip":true}]`

## get_groups_having_skins
### Params
none

## get_skins
### Usage
Called when accessing skins. Returns list of installed Skins for a user. Any user.
### Params
* `username` : string

## get_pager_html
### Params
Undocumented, but there are some

Example: `["4299857874503359","root","0","360"]`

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