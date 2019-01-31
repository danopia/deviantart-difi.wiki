This class appears to return resources which are used in deviantART.

## htmlFromQuery
`REMOVED` Generates HTML to represent something (a deviation?) based on a query given in the parameters.

### Usage
* Was seen along with [`Aggregations::add_resource`](Aggregations#add_resource) and [`Gallections::remove_resource`](Gallections#remove_resource), so it looks like it is used when moving deviations between folders.
* When listing deviations in a group in a Modal.
* Fetching Search Results

### Params
* `query`: string
  * "favby:danopia/42231485"
  * "favby:danopia/42231485 sort:time"
  * "favby:danopia sort:time"
  * "gallery:danopia sort:time"
  * "by:cutesweet83"
  * "by:PhotographyWorld boost:popular"
  * "by:Rusted-Dreams max_age:8h"
  * "by:Rusted-Dreams max_age:8h boost:popular"
  * "by:Rusted-Dreams max_age:8h boost:popular search terms"
  * "boost:popular max_age:24h meta:all"
  * "boost:popular boobs"
* `offset`: number (starts at 0)
* `perPage`: number (24, 8 in modals, 16)
* `imagesize`: string ("thumb150")
* `flags`: string ("artist:1,title:1", "")

For example, the following returns information for `(username)`'s gallery as noted in `(gallery_id_number)`. The method will return up to `(max_thumbs_to_return)` thumbs if it can. It is currently not known what the other parameters do in this query.

    gallery:(username)/(gallery_id_number),0,(max_thumbs_to_return),thumb150,artist:0


### Response
Returns some HTML and misc. info:

    {"resources":[],
     "keeper":"<keeper for=\"Smoothie.thumbs\"><\/keeper><smoothie q=\"favby:danopia\/42231485\" label=\"Browsing\"
               offset=\"57\" count_per_page=\"24\" moreleft=\"1\"><\/smoothie>",
     "more":false,
     "total":44,
     "histograms":[],
     "suggestions":"",
     "message":"<br><p>There are no deviations in this category.<\/p>",
     "rssQuery":"favby:danopia\/42231485",
     "title":"Browsing",
     "description":"",
     "sitback":"",
     "related":"",
     "order":null,
     "pimpingBanner":"",
     "displayStream":null}

## htmlFromRID
Generates HTML from resource ID?

This method was called by `Lub.requestArt`, which is in turn called by one of Lubble's methods, which passes `this.collection.rids` (`this` being the Lubble instance) as arguments.  However, the instance of Lubble is unknown. If it was accessible, `[rheLubbleInstanceIs].collection.rids` could be iterated through with a for loop to figure out how `RID`s are structured.

### Usage
* Apparently used to retrieve a thumbnail of a Deviation.
* The purpose (and required values) of the rid[#]s are unknown.

### Params
* `resourcetype`: number (i.e. rid[0], "1" for deviations)
* `resourceid`: number (i.e. rid[1], deviationid?)
* `imagesize`: string ("thumb150")
* `flags`: string ("artist:1,title:1", "")

### Response
Unknown, most likely html

## categories_from_query
Returns possible categories based on a query?

### Usage
* When submitting a deviation with the inline editor

### Params
* `queries`: string (e.g. the Deviation title)

### Response
* On success, returns an array containing objects
    - `catid`: number, e.g. `1868`
    - `cattitles`: array containing strings, e.g. `["Digital Art", "Mixed Media", "Other"]`

## get_thumb
### Params
* `resourcetype`: number (e.g. "1" for deviations)
* `resourceid`: number (deviationid?)
* id : number (e.g. "0")
* string
* [int] : integer array

## writerSidebarHTMLFromResourceRoot_v2
### Params
* id
* id
* id

## get_print_thumbs
### Params
* `object`
Example: `{"offset":"0","view_mode":"small_thumb","mature_filter":false,"enable_small_thumb_view":true,"userid":"15722221","length":"8"}`