This class is used when a deviation is being submitted to a group.

More information regarding the mechanism of this class can be obtained by studying the [`submit_to_groups.js`](https://web.archive.org/web/20181219055615/https://s.deviantart.net/css/submit_to_groups.js) file.

## check_permissions
Checks whether or not the user is allowed to submit art to a certain group, by username.

### Usage
* To get a list of group folders that the user is allowed to submit to.

### Params
* `groupname`: string (e.g. "shareart")
* `deviationid`: number (e.g. 209522027)
* `is_gallery`: boolean (e.g. true)

### Response
If the parameters are valid, returns some JSON and HTML describing the possible target collections. Otherwise, returns a `FAIL` if no such group was found.

#### Example
* The following is returned on SUCCESS:

    ```javascript
        "groupname": "shareart",
        "folders": {
            "30785795": "June - Part II",
            "29985910": "May 2011"
        },
        "grouphtml": "<div class=\"selected_group_info\"> . . . <\/div>"
    ```

    `grouphtml` contains the name and description of the group, plus an image tag with the group avatar if you'd like to parse it.

    ```html
    <div class="selected_group_info">
        <table>
            <tr>
                <td width="100" align="right">
                    <img alt="#ShareART" src="https://a.deviantart.net/avatars/s/h/shareart.gif?9">
                </td>
                <td valign="top" style="padding: 8px;"> # 
                    <span class="fakelink">ShareART</span><br>
                    <span class="group_tagline">Share the moment</span>
                </td>
            </tr>
        </table>
    </div>
    ```

    _–– OR ––_

* The following is returned on FAIL:

    ```javascript
    "groupname": "shareart",
    "errormessage": "Can't locate the group's gallery module"
    ```
