## get_galleries_initial
Returns an array of galleries that belong to a user. Assumed to work for any user, but only tested on the current user. Also tells you what you can do to each gallery and a list of a few deviations in the gallery, for the purpose of showing the gallery to the user.

### Usage
  * "Collect" menu
  * Drag-n-drop to add to Favorites

### Params
  * `userid`: string
  * `gallerytype`: number (21 for Favorites)
  * `???`: number (1)

### Response
Returns an array of galleries. Example gallery structure:

    {"galleryid":42231485,
     "type":21,
     "position":0,
     "parentid":null,
     "title":"Featured",
     "approx_total":42,
     "pageid":null,
     "attributes":0,
     "behavior":{
       "create_folder":true,
       "delete_folder":true,
       "edit_folder":true,
       "view_folder":true,
       "contribute_deviations":true,
       "recommend_deviations":true,
       "delete":true,
       "view":true,
       "log":true,
       "options_button":true,
       "arrange_folders":true,
       "edit_button":true,
       "blue_buttons":true,
       "drop_resources":true,
       "arrange_resources":true,
       "rename":true,
       "contribute":true,
       "recommend":true},
     "ids":[
       [1,196390464,0], [1,196469601,0], [1,102922651,0]],
     "top_resources":[
       [1,196390464,"<div class=\"tt-aa\"  collect_rid=\"1:196390464\" usericon=http:\/\/a.deviantart.net\/avatars\/c\/
        i\/cinderrainfall.jpg?9>\n            <span class=\"tt-ww\"><span class=\"mild shadow\" ><a class=\"thumb\" href=
        \"http:\/\/CinderRainfall.deviantart.com\/art\/sparkly-cat-196390464\" title=\"sparkly cat by ~CinderRainfall, 
        Feb 6, 2011 in Photography > Animals, Plants & Nature > Domesticated Animals\" super_img=\"http:\/\/fc07
        .deviantart.net\/fs71\/i\/2011\/037\/b\/f\/sparkly_cat_by_cinderrainfall-d38xbuo.jpg\" super_w=\"900\" 
        super_h=\"675\"><i><\/i><img width=\"75\" height=\"57\" src=\"http:\/\/th04.deviantart.net\/fs71\/150\/i\/
        2011\/037\/b\/f\/sparkly_cat_by_cinderrainfall-d38xbuo.jpg\"><\/a><\/span><\/span><\/div>"],
       [1,196469601, ... ],
       [1,102922651, ... ]]}
