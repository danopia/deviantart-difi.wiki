## dbcategories
Lists the deviation categories in one large, text-formatted list.

### Usage
* Loaded when loading the "Submit Deviation" page.

### Params
None.

### Response
A large string of labels and IDs, formatted into an ASCII tree. Here's the first few lines of the printed string:

    Anime & Manga
    .Digital Media
    ..3D:1624
    ..Drawings:852
    ..Manga (comics)
    ...Pages & Panels:1619
    ...Strips:1618
    ..Oekaki:778
    ..Paintings:1137
    ..Vector:1623
    .Traditional Media
    ..Drawings:761
    ..Manga (comics)
    ...Pages & Panels:1628
    ...Strips:1627
    ..Mixed Media:1632
    ..Paintings:1141
    Anthro
    .Digital Media


## format_description
Renders a preview of a deviation's description.

### Usage
* Used to show description previews in the Submit Deviation page.

### Params
* `description`: string

### Response
HTML string, for example:

    "Hey! <a href=\"http:\/\/rickrollplz.deviantart.com\/\"><img class=\"avatar\"
     src=\"http:\/\/a.deviantart.net\/avatars\/r\/i\/rickrollplz.gif?4\" alt=\":iconrickrollplz:\"
     title=\"rickrollplz\"\/><\/a>"