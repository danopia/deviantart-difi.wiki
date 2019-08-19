Grusers refer to "Group _or_ Users" account activities. This class is mainly used to interact with group pages.

## fetchGroupListForLub
Returns possible group folders that you can drop a deviation into.

### Usage
* Seen called along with [[Aggregations]].`get_galleries_initial` and [[Gallections]].`create_featured` when initiating a Drag-and-Drop action.

### Params
None

### Response
Returns a list of all Favourites folders of all administered Groups.


## findSubmittableFolders
Returns a list of the folders on some profile that you can submit deviations to.

### Usage
* Called when submitting artwork to a group
* Called when suggesting favourites to a group

### Params
* `userid`: number, id of the page you are trying to submit to
* `collection`: string (e.g. "gallery", "favourite")

### Response
Returns an array of folders, e.g.:

    ["28527375","February Submissions 2011"]
    ["399764680","Featured"]


## setGroupAttribute
**TODO**

### Params
* `groupid` (?): number (e.g. 15753461)
* `???`: number (e.g. 1, 2)
* `???`: number (e.g. 1)

### Response
Returns null on success.

## getUserCompactHeader
Returns the sidebar Header of the group's icon for your message center.

### Usage
* When navigation the Message Center for different groups

### Params
* `groupname`: string

### Response
Returns a [[Dialog]] object with some html.

```html
<a target="_self" href="https://www.deviantart.com/giveallamagetallama" ><img class="avatar group float-left" width="100" height="50" src="https://a.deviantart.net/avatars/g/i/giveallamagetallama.gif?13" alt=":icongiveallamagetallama:" title="GiveALlamaGetALlama" /></a>
<span style="position:relative;left:4px;top:13px">
    <span class="username-with-symbol u"><a class="u super group username" href="https://www.deviantart.com/giveallamagetallama">GiveALlamaGetALlama</a><span class="user-symbol super group" data-quicktip-text="Super Group" data-show-tooltip="1" data-gruser-type="super group" data-clickthrough="http://groups.deviantart.com"></span></span><br/><!--span style="font:9pt Verdana, sans-serif">Give a llama, get one back</span-->
</span>
```

### XML Response Example
    <html>&lt;a target=&quot;_self&quot; href=&quot;http://final-fantasy--4ever.deviantart.com/&quot; >&lt;img class=&quot;avatar group float-left&quot; width=&quot;100&quot; height=&quot;50&quot; height=&quot;50&quot; src=&quot;http://a.deviantart.net/avatars/f/i/final-fantasy--4ever.png?11&quot; alt=&quot;:iconfinal-fantasy--4ever:&quot; title=&quot;Final-Fantasy--4Ever&quot; />&lt;/a>&lt;span style=&quot;position:relative;left:4px;top:13px&quot;>&lt;span class=&quot;username-with-symbol u&quot;>&lt;a class=&quot;u group username&quot; href=&quot;http://final-fantasy--4ever.deviantart.com/&quot;>Final-Fantasy--4Ever&lt;/a>&lt;span class=&quot;user-symbol group&quot; data-quicktip-text=&quot;Group&quot; data-show-tooltip=&quot;1&quot; data-gruser-type=&quot;group&quot; data-clickthrough=&quot;http://groups.deviantart.com&quot;>&lt;/span>&lt;/span>&lt;br/>&lt;!--span style=&quot;font:9pt Verdana, sans-serif&quot;>Final Fantasy History!&lt;/span-->&lt;/span></html><side_html />
                    <css />
                    <dwaitcalls />
                    <pageData>
                        <deviant>
                            <loggedIn>1</loggedIn>
                            <browseShadows>1</browseShadows>
                            <username>Dediggefedde</username>
                            <symbol>=</symbol>
                            <usericon>35</usericon>
                            <id>3396247</id>
                            <gender>m</gender>
                            <age>25</age>
                            <subbed>1</subbed>
                            <verified>1</verified>
                            <ads />
                            <browseadult>1</browseadult>
                            <features>400k_releases</features>
                        </deviant>
                    </pageData>
                    <deps />
                    <title />
                    <downloads />
                    <rollups />

## fetchGroupListForSubmitTheSecond
Returns a list of groups that the user can submit deviations to?

### Usage
* Called when loading the inline editor

### Params
* `deviationid`: id
* `maybeblog`: boolean (i.e. can_be_blog)
* `blogonly`: boolean (i.e. blog_groups_only)

### Response
* `groups`: key-associative array, containing objects
    - `userid`: number, the group id
    - `username`: string, the group's username
    - `submission_folders`: object, containing possible submit folders
        - ` { [folderid] : "[foldername]" }`
    - `deviationexists`: boolean (e.g. false)
    - `saved_destination`: boolean (e.g. false)
* `warnings`: array (e.g. `[]`)

## fetchMembersPaged
### Params
* `id` : numbers
* `id` : numbers
* `id` : numbers
* `id` : numbers
* `id` : numbers

## leaveGroup
Called when the user is leaving a group membership.

### Params
* `group_id`: number, the group's userid

## submitFaveFromLub
_undocumented_

### Params
* `group_id`: number
* `aggregation_id`: number
* `rid[0]`: number (e.g. **1** for `RESOURCE_DEVIATION`)
* `rid[1]`: number (e.g. Deviation ID)

Refer to [[Gallections]] for more Resource Types.

## setPrimaryGroup

### Usage
* Setting a Group as the Main Group.

### Params
* id

## checkExistingGroupKill
_undocumented_

## requestGroupKill
_undocumented_

## removeMembers
_undocumented_

### Params
* `gruserid`
* `userid`