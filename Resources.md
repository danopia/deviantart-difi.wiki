## htmlFromQuery
Generates HTML to represent something (a deviation?)

### Usage
* Was called along with [[Aggregations]].`add_resource` and [[Gallections]].`remove_resource`, so it looks like it is used when moving deviations between folders.

### Params
* `query`: string (i.e. "favby:danopia/42231485")
* `offset`: number (i.e. 57)
* `perPage`: number (24)
* `???`: string ("thumb150")
* `???`: string ("artist:1,title:1")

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