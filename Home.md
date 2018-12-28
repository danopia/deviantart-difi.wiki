# DiFi Documentation Home
The goal with this wiki is to document DeviantART's DiFi protocol as much as we can.  DiFi stands for _deviantART interactive fragmented interface_, meaning that it is the API that deviantART pages use to load parts of the site into a browser window. Using the DiFi API calls you can do quite a bit of manipulation with DeviantART with minimal HTML scraping.

## Reverse-engineering
Virtually all of the classes and included calls were discovered by the following combination of methods:
* looking through the javascript files on deviantART, either using grep to find DiFi calls or by looking by hand.
* entering the following filters into Wireshark and surfing dA:
    - `http.request.uri contains "/difi/"`
    - `data-text-lines contains "DiFi" and data-text-lines contains "status"`
* using the Chrome Developer Menu (<kbd>F12</kbd> → _Network_ tab), and either entering `difi/` or filtering **XHR** requests

#### Reading the unmodified javascript source code
Certain methods described here can be reverse-engineered by the analyzing the source-code presented in various javascript files found throughout the DeviantArt website.

There are **two** versions of each javascript file:

1) `filename`**`_jc`**`.js` – are served by default, are minified versions of javascript files that lack comments and proper variable names
2) `filename.js` – are the _un-touched_, _un-modified_ javascript files that contain comments and proper variable names

DeviantArt by default servers the _minified_ version to its users, with comments removed and variable names missing from the javascript files before sending each to the browser.  While this practice increases performance for the final users, it decreases code readability at the same time, which makes reverse-engineering the code and DiFi calls much harder. 

DeviantArt also keeps an _untouched_ version of the same file, which contains proper variable names and comments. The second version is thus **more suitable** for reverse-engineering.

The javascript files that contain the `_jc` at the end of their names are the _minified_ versions, and the files that do not contain this suffix are the original files.

Both versions of javascript files can be accessed via the following URLs:
* `https://s.deviantart.net/css/<filename>.js`
* `https://st.deviantart.net/css/<filename>.js`

At the time of writing this document, the untouched files remain accessible to the public, but DeviantArt may remove the files or cut-off the access in the future.  Therefore it is encouraged to archive the original `.js` files as much as possible, using the (`web.archive.org`)[https://web.archive.org/] service.

## Protocol Basics
DiFi calls are sent to `/global/difi/`. HTTP request verbs are either `GET` or `POST`, based on the type of action requested (auth-dependent actions always use POST).  A list of DiFi call requests are sent in the `c[]` param; more than one call may be performed per HTTP request. Each call names an object to perform the call on, a method to call on the object, and a list of params.

For more info on the basic protocol, see [[Protocol]].

## Userscript Requests
The easiest third-party opportunity is to use userscripts which are basically javascript-injections e.g. using 

* Firefox' [Greasemonkey](https://addons.mozilla.org/de/firefox/addon/greasemonkey/), 
* Opera's [Violentmonkey](https://addons.opera.com/de/extensions/details/violent-monkey/?display=en), 
* Chrome's [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) or 
* Safari's [Ninjakit](https://web.archive.org/web/20160408234254if_/http://ss-o.net/safari/extension/NinjaKit.safariextz).

[[JS Access]] shows you how to use DiFi-requests in GET and POST using javascript, especially within userscripts.

## Browsing the Docs
The easiest way to divide the docs up is by objects:

* [[ActivityFeed]]: Watch Feed and Statuses.
* [[AdminToolbar]]: The Admin only DiFi calls. They have a toolbar for controlling DA.
* <strike>[[Aggregations]]: Managing folders.</strike>
* [[Apps]]: Browse the channels at the bottom of certain pages.
* [[Badges]]: Sending badges to others.
* [[BPPMsgModules]]: Voting on group stuff?
* [[Cart]]: Shopping cart.
* [[CategoriesContests]]: Access information for the contest categories.
* [[CommentAttributes]]: Managing comments.
* [[Comments]]: Previewing and posting comments.
* [[Critique]]: Critique box.
* [[CSS]]: Managing skins.
* [[DAChat]]: Provides chat information.
* [[DailyDeviation]]: Calling (and administrating?) Daily Deviations.
* [[DASubmitDeviation]]: Categorize and submit deviations.
* [[DAWebpageHeader]]: Fetching the main menu bar HTML. (Removed?)
* [[Deck]]: So far, just views category info.
* [[DeveloperConsole]]: Managing some of the functions of the console on the developers page.
* [[Deviation]]: Managing and favoriting deviations.
  * [[DeviationView]]: Navigating deviations.
  * [[DeviationWidget]]: dA announcement options?
* [[DiscoveryTags]]: Interactive #tags.
* <strike>[[DomainMap]]: ???</strike>
* [[DrawPlz]]: Muro-related methods
  * [[DrawPlzDrafts]]: recording/autosaving Muro
  * [[DrawPlzModals]]: Muro-related modals
* <strike>[[DREAlerts]]: DRE alerting of objects</strike>
* [[Emoticons]]: dA Emoticons. =)
* [[Explore]]: Undocumented.
* [[Film]]: Get film metadata. Undocumented.
* [[Forum]]: Manage forums.
* [[Friends]]: Manage friends.
* [[Gallections]]: Manage collections, folders, galleries.
* [[GeoLog]]: deviantArt World map.
* [[Grusers]]: Manage users.
  * [[GrusersAffiliationIncomingModule]]: Affiliate with other Groups.
  * [[GrusersModules]]: Manage modules on your profile page.
  * [[GrusersPages]]: Edit the profile?
  * [[GrusersPrivs]]: Group admin functions?
  * [[GrusersShoutboxModule]]: Shoutbox Widget.
  * [[GrusersSubmitToGroupsModule]]: Submit art to groups.
  * [[GrusersUserpageinfoModule]]: Manage certain modules. Undocumented.
* [[Journal]]: Unknown use
* [[Logr]]: Unknown use
* [[Logs]]: Unknown use
* [[Menu]]: Load a hierarchy menu for certain page.
* [[MessageCenter]]: Manage messages.
  * <strike>[[MobileMessageCenter]]</strike>
* [[Moderation]]: Report deviations.
* <strike>[[Mood]]: Mood information</strike>
* [[MultiSubmit]]: Upload and submit multiple files at once.
* <strike>[[News]]: Managing News.</strike>
* [[Notes]]: Browse and create notes. Mostly undocumented.
* [[Order]]: Unknown use
* [[Points]]: Give points
  * [[PointsDownload]]: Premium Content or Commission Widgets?
* [[Poll]]: Vote in polls.
* [[PortalCore]]: Browsing Deviations?
* [[Portfolio]]: Managing Portfolios.
* [[Prints]]: Managing Prints.
  * [[PrintShop]]: Add prints to the cart.
* [[ProductTabs]]: Prints sidebar on Deviations.
* [[Ratings]]: Submit/revoke ratings on stuff.
* [[rebilling]]: Rebilling for Core?
* [[Resources]]: Load HTML for pages.
* [[Settings]]: Change site-wide settings.
* <strike>[[ShopModules]]: Shop Modules, Undocumented</strike>
* [[Spam]]: Undocumented.
* [[Stash]]: Stash Uploader.
  * [[Stashes]]: Stash folder managing.
* [[Stats]]: Unknown use
* [[SubmitFeatures]]: Functions on the Submit page
* [[Test]]: Unknown use
* [[Today]]: Fetching (and administrating?) the Today page
* [[User]]: Profile page management and user activity.
* [[Util]]: Unknown use
* [[Valentine]]: Information for the most romantical of categories.
* <strike>[[vms]]: Related to VMS Features</strike>
* [[Wishlist]]: Add/remove items from your wishlist.
* [[Writer]]: Unknown use

## General information
* [[Protocol]]: Describes the mechanism of the DiFi protocol
* [[JS Access]]: Provides examples and snippets to interact with the DiFi protocol with javascript (e.g. userscripts)
* [[DiFi object]]: Explains how the website uses DiFi communications natively

## Other Snippets
* [[Admin Privs]]: List of Admin Privs and associated ids
* [[Resource Types]]: List of resource types on dA, used to identify folder types and comment's `typeid`s
* [[Deleted Classes]]: List of now inaccessible classes
* [[Interesting URLs]]: List of some links on the website worth checking out

## Userscript resources
* [[Fetching Favourite status]]

## Disclaimer
_DiFi is an internal API of deviantART, and can change at any time. deviantART has made no commitment to support applications using it._