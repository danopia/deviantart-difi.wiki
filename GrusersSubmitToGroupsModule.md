## check_permissions
Checks whether or not the user to submit to a certain group, by username.

### Params
* `groupname`: string
* `deviationid`: number (i.e. 209522027)
* `is_gallery`: boolean (true)

### Response
If the parameters are valid, returns some JSON and HTML describing the possible target collections. Otherwise, returns a `FAIL` if no such group was found.

### Example

     "status": "SUCCESS",
     "content": {
          "groupname": "shareart",
          "folders": {
               "30785795": "June - Part II",
               "29985910": "May 2011"
          },
          "grouphtml": "<div class=\"selected_group_info\"> . . . <\/div>"
     }

`grouphtml` contains an image tag with the group avatar if you'd like to parse it.

_–– OR ––_

      "status": "FAIL",
      "content": {
            "groupname": "shareart",
            "errormessage": "Can't locate the group's gallery module"
      }
