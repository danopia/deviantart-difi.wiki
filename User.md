## getGiveMenu
Loads the dynamic **Give Menu** on a user's page.

### Usage
* When loading the Give menu on any page.
* To see whether a user can be given certain badges (e.g. Llamas, Cakes, etc).

### Params
* `username`: string, the target profile (e.g. "BrenTayB")

### Response
Returns a [[Dialog]] object, which resembles:

    {"css":"",
     "downloads":[],
     "dwaitcalls":[],
     "pageData":[],
     "deps":[
       ["v6extra.css","http:\/\/st.deviantart.net\/css\/v6extra.css",32862160907,{"media":"Screen,Projection,TV"}],
       ["v6core.css","http:\/\/st.deviantart.net\/css\/v6core.css",89880295906,{"media":"Screen,Projection,TV"}],
       . . .
       ["drawplz_brushes_jc.js","http:\/\/st.deviantart.net\/css\/drawplz_brushes_jc.js",61771183451,null]],
     "title":null,
     "html":"    <div class=\"pager2\" style=\"display:none\"> . . . <\/div>\n    "}


### Userscripts
This API can be used to determine whether if a target user is eligible to receive a llama badge from the current logged-in user, since llama badges can be given to a target user _only once_. You can replicate this behaviour with a POST request in userscripts.

For example, the [One-click Llama Button](https://github.com/KishanBagaria/OCLB/blob/master/OCLB.user.js) script uses its own mechanism to check if the user has been already given a llama.

Another script called [Amall](https://github.com/NuckChorris/AMALL/blob/master/Amall.user.js) uses the native [DiFi object] calls to achieve the same results.

#### Example

```javascript
    DiFi.pushPost("User","getGiveMenu",[u],function (success, data) {
        if (success&&data.response.content.html.indexOf("Give a <span>Llama Badge")===-1)
            $(".amall-give[pruf="+u+"]").addClass('amall-already').removeClass('amall-working');
    });
    DiFi.send();
```

## usernameAvailable
Checks if a certain username does not already exist on the site.

### Usage
* At the new account registration page.

### Params
* `username`: string, the target username (e.g.. "spyed")

### Response
Returns `content` with a boolean value: `true` if the username does not exist, `false` if the username is already taken.

## grantNoAdsOffer
Removes ads from the site for 24 hours. Limited-time thing, was discovered on June 18th, 2011 and probably won't work anymore within a few days.

No params; returns null.

## setStatus
Sets your user status.

### Usage
* Called when you change your status in the UI, i.e. to online or offline.

### Params
* `status`: number.
  * 0: online
  * 1: invisible
  * 2: invisible, "even in private messages"

### Response
Returns `null` on success, object with user-friendly 'error' key on error

## setPublicBirthdayOptions
Set option to show birthday publicly

### Params
* `user_id`: number
* `dob_public`: number (0 = don't show, 1 = month and day, 2 = show full age/birthday)
* `dob`: date of birth in year-month-day format

## getStatus
Get your current status

### Params
None

## setDetails
Sets details on welcome page

### Params
* `user_id`: number
* `type_id`: number (related to things like "Software Developer")
* `country_id`: number (country id on welcome page)

## signupGuideDone
When signup guide is done

### Params
* `done`: number (1)

## resetAvatar
Resets avatar?

### Params
* `user_id`: number

## setAvatar
Sets avatar?

### Params
* `user_id`: number
* `deck_id`: number (unknown)
* `position_x`: number
* `position_y`: number
* `position_dx`: number

## avatarChangeStatus
Unknown 

### Params
* `unknown`:
* `unknown`:

## block
Adds the username to the blocked users list.

### Params
* `username`: The selected username to be blocked.

## unblock
Removes the username from the blocked users list?

### Params
* `username`: The selected username to be blocked.

## unblockDeviation
undocumented

### Params
* `deviationid`

## pauseDownloadAd
undocumented

## getDetailsByUsername

### Usage
Returns formatted user name and a link to the avatar.

### Params
* string/array

## getSymbolsModal

### Usage
Returns HTML with a list and explanation of all membership levels, with your own membership level at the end

### Params
None

## setBrowseSidebarState

### Usage
Hides/shows left sidebar on http://www.deviantart.com/browse/all/

### Params
* boolean

## verifyMe

### Usage
Returned 1 on success. Login check, maybe?

### Params
None

## getVerifyModal
undocumented

### Params
None

## openAgeGate
Age validation when viewing a mature Deviation as an unregistered user.

### Params
* year?
* month?
* day?

## closeAgeGate
undocumented

### Params
None

## getAgeGateModal
undocumented

### Params
None

## getMentorSuggestion
undocumented

### Params
* `newbie_username`

## recordMentoringAction
undocumented

### Params
* `newbie_username`

## whoami

### Usage
For the commission widget? Returns very basic user information (username, symbol, usericon, usericonurl, is_test_group)

### Params
None

## price
For the commission widget?

### Params
* float
* boolean
* boolean
* [string]

## setDefaultUnits
undocumented

### Params
* `unitid`

## setDefaultCurrency
undocumented

### Params
* `currency`

## email_is_current
undocumented

### Params
None

## adCatch
Doesn't seem to work any more.

### Params
* `type`
* `content`
* `desc`
* `window.location.href`

## damntoken
undocumented

## getAvatarByUsername
Returns address to the user icon.

### Usage
Encountered when trying to find a Deviant for the "Give one, get one" action in the Notifications.

### Params
* `username`:string 

## joinModalCanceled
undocumented

### Params
None

## openAgeGate2
undocumented

### Params
* `year value`
* `month value`
* `day value`
* unknown