# DiFi Documentation Home
The goal with this wiki is to document DeviantART's DiFi protocol as much as we can. DiFi stands for "deviantART interactive fragmented interface", meaning that it is the API that deviantART pages use to load parts of the site into a browser window. Using the DiFi API calls you can do quite a bit of manipulation with DeviantART with minimal HTML scraping. 

Virtually all of the included calls were obtained by entering the following filter into Wireshark and surfing dA:

    http.request.uri contains "/difi/" or (data-text-lines contains "DiFi" and data-text-lines contains "status")

Other calls were found by looking through the javascript files on deviantART either using grep to find DiFi calls or by looking by hand.

## Protocol Basics
DiFi calls are sent to `/global/difi/`. HTTP request verbs are either `GET` or `POST`, based on the type of action requested (auth-dependent actions always use POST). A list of DiFi call requests are sent in the c[] param; more than one call may be performed per HTTP request. Each call names an object to perform the call on, a method to call on the object, and a list of params.

For more info on the basic protocol, see [[Protocol]].

##Userscript Requests
The easiest third-party opportunity is to use userscripts which are basically javascript-injections e.g. using 

* Firefox' [Greasemonkey](https://addons.mozilla.org/de/firefox/addon/greasemonkey/), 
* Opera's [Violentmonkey](https://addons.opera.com/de/extensions/details/violent-monkey/?display=en), 
* Chrome's [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) or 
* Safari's [Ninjakit](http://www.deviantart.com/users/outgoing?http://ss-o.net/safari/extension/NinjaKit.safariextz).

[[JS_Access]] shows you how to use DIFI-requests in GET and POST using javascript, especially within userscripts.    

## Browsing the Docs
The easiest way to divide the docs up is by objects:

* [[ActivityFeed]]: Watch Feed and Statuses.
* [[AdminToolbar]]: The Admin only DiFi calls. They have a toolbar for controlling DA.
* [[Aggregations]]: Managing folders.
* [[Apps]]: Browse the channels at the bottom of certain pages.
* [[Badges]]: Sending badges to others.
* [[BPPMsgModules]]: Voting on group stuff?
* [[Cart]]: Shopping cart
* [[CommentAttributes]]: Managing comments
* [[Comments]]: Previewing and posting comments.
* [[CSS]]: Managing skins.
* [[DAChat]]: Provides chat information.
* [[DASubmitDeviation]]: Categorize and submit deviations.
* [[DAWebpageHeader]]: Fetching the main menu bar HTML. (Removed?)
* [[Deck]]: So far, just views category info.
* [[Deviation]]: Managing and favoriting deviations.
  * [[DeviationView]]: Navigating deviations.
* [[DiscoveryTags]]: Interactive #tags.
* [[DomainMap]]: ???
* [[DrawPlz]]: Muro-related methods
  * [[DrawPlzModals]]: Muro-related modals
* [[DREAlerts]]: DRE alerting of objects
* [[Emoticons]]: dA Emoticons. =)
* [[Film]]: Get film metadata. Undocumented.
* [[Forum]]: Manage forums
* [[Friends]]: Manage friends.
* [[Gallections]]: Manage collections, folders, galleries.
* [[Grusers]]: Manage users.
  * [[GrusersAffiliationIncomingModule]]: Affiliate with other Groups.
  * [[GrusersModules]]: Manage modules on your profile page.
  * [[GrusersPrivs]]: Group admin functions?
  * [[GrusersSubmitToGroupsModule]]: Submit art to groups.
  * [[GrusersUserpageinfoModule]]: Manage certain modules. Undocumented.
* [[Journal]]: Unknown use
* [[Logr]]: Unknown use
* [[Logs]]: Unknown use
* [[Menu]]: Load a hierarchy menu for certain page.
* [[MessageCenter]]: Manage messages.
  * [[MobileMessageCenter]]
* [[Moderation]]: Report deviations.
* [[Mood]]: Mood information
* [[News]]: Managing News
* [[Notes]]: Browse and create notes. Mostly undocumented.
* [[Points]]: Give points
* [[Poll]]: Vote in polls.
* [[PortalCore]]: Unknown use
* [[Prints]]: Managing Prints
* [[PrintShop]]: Add prints to the cart.
* [[Ratings]]: Submit/revoke ratings on stuff.
* [[Resources]]: Load HTML for pages.
* [[Settings]]: Change site-wide settings.
* [[ShopModules]]: Shop Modules, Undocumented
* [[Stash]]: Stash Uploader
* [[Stashes]]: Stash folder managing
* [[SubmitFeatures]]: Functions on the Submit page
* [[User]]: Check yourself out. ;D
* [[vms]]: Related to VMS Features
* [[Wishlist]]: Add/remove items from your wishlist.
* [[Writer]]: unknown use

## Other Snippets
* [[Admin Privs]]: List of Admin Privs and associated ids.
* [[Interesting URLs]]: List of interesting URLs on dA.

### Disclaimer
_DiFi is an internal API of deviantART, and can change at any time. deviantART has made no commitment to support applications using it._