A recurring problem is how to check, if a deviation was faved or collected by a user.
In the past, [`Deviation::is_favourite`](Deviation#isfavourite) did solve this issue. This Method was removed in early 2017, though.

Now here are 2 common ways presented to check for a favourite status without this call.

## First option: a request to the deviation.
Since the method was removed, the information whether a deviation is in one's favourites is transferred together with the webpage. 
### How to check:
At the moment, a deviation will show a <div> element with `id="gmi-ResourceViewFavouriteButton"` and `name="gmi-ResourceViewFavouriteButton"`. In case the deviation is faved, this button will have the class `active` and the XML attribute `gmi-is_faved="1"`. Otherwise both are missing.
Aside from going directly to the deviation's page, you can also make a DiFi Call to access this information: [DeviationView::getExtrasHTML](https://github.com/danopia/deviantart-difi/wiki/DeviationView#getextrashtml). it takes 4 arguments: the deviation id, an empty string "", an empty array [] and another empty array [] for this purpose: `c[]="DeviationView","getMainHTML",["621827341"]`. the information is stored in `html_col2` property of the response along with most of the other source code.
### Notice and Disadvantages:
* Since this is a full page request, it may take some time (~1 s per page), creates much traffic for you and the server (~250 kb per page) and you have to parse the site's source code to get to the important information.
* Note that Deviantart doesn't support the `Range` http-header, so you can not target specific response byte ranges with your request.
* excessive use of continuous site requests (50-100) can trigger deviantart's defense system, which will block off your requests for a few minutes.
* If you anyway access the deviation's page for information, this should be the prefered way to access this information.
* Using DeviationView::getExtrasHTML takes ~ 600 ms, doesn't trigger the defense system, and delivers only ~100 kb per page.


## Second option: generating an offline Database
Instead of checking for a deviation at hand, if it is in a favourite folder, you can scan through the favourite folders and store the information in a database (e.g. localstorage, indexedDB or GM_setValue).
### How to Check
For userscripts and addons, in principle, you can go to user.deviantart.com/favourites/ and, with endless scroll mode enabled, invoke a scroll event. The title, url, id and author is provided in the target link of the thumbnail.
### Notice and Disadvantages:
* Most deviants have thousands to millions of favourites. scanning them will take time.
* If you manipulate the website while you scan, you will likely block the browser for the user during this time.
* Your database will not keep itself up to date. You will need to take care of added and removed favourites.

## Other options:
**TODO:**
- Using the `https://www.deviantart.com/deviation/[deviation_id]/favourites` method
- Using [[DeveloperConsole]]'s `/deviation/{deviationid}` and checking `"is_favourited"` property
- By examining the [[Gallections]] content, 
  check if there is a way to get a favourite-folder's list of deviations via DiFi.
