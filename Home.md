## <img src="https://s.deviantart.net/emoticons/d/deviantart.png" width="12" height="19" /> DiFi Documentation Home

DiFi stands for **deviantART interactive fragmented interface** and is by used by deviantART to populate parts of the site into the browser, as well as sending commands to the deviantART server.  Using the DiFi API calls you can do quite a bit of manipulation with DeviantART with minimal HTML scraping. &nbsp;[Read more…](Protocol)

This Wiki's goal is to document the DeviantART's DiFi protocol as much as possible, by reverse engineering network calls and parsing available source codes.

Almost all of the classes and their method calls are discovered by the following combination of methods:
* looking through the javascript files on deviantART, either using grep to find DiFi calls or manually by hand
* using the following filters into Wireshark and surfing dA:
    - `http.request.uri contains "/difi"`
    - `data-text-lines contains "DiFi" and data-text-lines contains "status"`
* using the Chrome Developer Menu (<kbd>F12</kbd> → _Network_ tab), and either entering `/difi` or filtering **XHR** requests

The original source code files that are un-minified and contain comments are also available (more information on the [[Reverse-engineering]] page).

## Protocol Basics
DiFi calls are sent to `/global/difi/`. HTTP request verbs are either `GET` or `POST`, based on the type of action requested (auth-dependent actions always use POST).  A list of DiFi call requests are sent in the `c[]` param; more than one call may be performed per HTTP request. Each call names an object to perform the call on, a method to call on the object, and a list of params.

For more info on the basic protocol, see [[Protocol]].

## Userscript Requests
The easiest third-party opportunity is to use userscripts which are basically javascript-injections e.g. using 

* Firefox' [Greasemonkey](https://addons.mozilla.org/de/firefox/addon/greasemonkey/), 
* Opera's [Violentmonkey](https://addons.opera.com/de/extensions/details/violent-monkey/?display=en), 
* Chrome's [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) or 
* Safari's [Ninjakit](https://web.archive.org/web/20160408234254if_/http://ss-o.net/safari/extension/NinjaKit.safariextz).

[[JS Access]] shows you how to use DiFi requests using javascript and especially within userscripts.

[[DiFi object]] is used natively by DeviantArt to perform DiFi requests.

## Browsing the Classes
The easiest way to divide the docs up is by objects:

* [[ActivityFeed]]: Watch Feed and Statuses.
* [[AdminToolbar]]: The Admin only DiFi calls. They have a toolbar for controlling DA.
* <strike>[[Aggregations]]: Managing folders.</strike>
* [[Apps]]: Browse the channels at the bottom of certain pages.
* [[Badges]]: Sending badges to others.
* [[BPPMsgModules]]: Voting on group stuff?
* [[Cart]]: Shopping cart.
* [[CategoriesContests]]: Access information for the contest categories.
* [[Comments]]: Previewing and posting comments.
  * [[CommentAttributes]]: Managing comments.
* [[Critique]]: Critique box.
* [[CSS]]: Managing skins.
* [[DAChat]]: Provides chat information.
* [[DailyDeviation]]: Calling (and administrating?) Daily Deviations.
* [[DASubmitDeviation]]: Categorize and submit deviations.
* <strike>[[DAMinish]]: ???</strike>
* [[DAWebpageHeader]]: Fetching the main menu bar HTML.
* [[Deck]]: So far, just views category info.
* [[DeveloperConsole]]: Managing some of the functions of the console on the developers page.
* [[Deviation]]: Managing and favouriting deviations.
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
* [[MessageCenter]]: Manage notifications (i.e. messages).
  * <strike>[[MobileMessageCenter]]</strike>
* [[Moderation]]: Report deviations.
* <strike>[[Mood]]: Mood information</strike>
* [[MultiSubmit]]: Upload and submit multiple files at once.
* <strike>[[News]]: Managing News.</strike>
* [[Notes]]: View and send notes.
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
* <strike>[[Today]]</strike>: Fetching (and administrating?) the Today page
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
* [[Glossary]]: List of DeviantArt technology words

## Other Snippets
* [[Dialog]]: A common DiFi response format that contains a lot of HTML/CSS data.
* [[Admin Privs]]: List of Admin Privs and associated ids
* [[Resource Types]]: List of resource types on dA, used to identify folder types and comment's `typeid`s
* [[Deleted Classes]]: List of now inaccessible classes
* [[Interesting URLs]]: List of some links on the website worth checking out
* [[Reverse-engineering]]: List of methods used to reverse-engineer the source code

## Userscript resources
* [[Fetching Favourite status]]

## Links to outside
* [DiFi on the DeviantArt Wiki](https://deviantart.wikia.com/wiki/DiFi)
* [DiFi on the Botdom documentation Wiki](https://botdom.com/documentation/DiFi)

## Contribution
We welcome and appreciate any contribution to the wiki!  
Please, [create an issue](https://github.com/danopia/deviantart-difi/issues) to either:
* get write access to the wiki
* report missing, deprecated, erroneous or any new information

Thank you for using our Wiki!

## Disclaimer
_DiFi is an internal API of deviantART, and can change at any time. deviantART has made no commitment to support applications using it._