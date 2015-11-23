This page is a quick and rough collection of notes on what may be quirks or undocumented features of the [ESA Sentinels Scientific Data Hub] (https://scihub.esa.int) API, as well as exceptions that can occur under unusual circumstances such as outages or maintenance of scihub.esa.int. The aim is to collect information useful for making sentinelsat and applications using it more robust. Be sure to read the [official documentation](https://scihub.esa.int/twiki/do/view/SciHubUserGuide/5APIsAndBatchScripting#Open_Search)  first.

This is NOT the place for reporting issues and bugs of sentinelsat: please open an [issue](https://github.com/ibamacsr/sentinelsat/issues) instead. Other than that, you are invited to share your notes and keep this page up to date as [scihub.esa.int](https://scihub.esa.int) evolves, preferably by [striking through](https://help.github.com/articles/github-flavored-markdown/#strikethrough) ~~outdated content~~. 

### API selection
* (23/11/2015) ESA now provides two APIs: The legacy `https://scihub.esa.int/dhus/` and a new one at `https://scihub.esa.int/apihub/`. As of now the new API is only accessible with accounts created prior to 20/11/2015 and only has data back to 16/11/2015. ESA states that *<the new api> is publishing precisely the same data content as the Scientific Data Hub*. We don't know yet whether the length of the rolling archive will differ between those two.

### undocumented or surprising scihub API behaviour
* (29/9/2015) The documented maximum geographic extent of a search polygon is 10 x 10 degrees, however polygons as large as Greenland still seem to work fine.

* (29/9/2015) The documented maximum number of points in a search polygon is 200, however a test polygon with 183 points would not work unless the number of decimal digits in its coordinates is limited to 2. There may be an undocumented limit on the number of bytes in the GeoJSON representation of the poygon.

### exceptions
* (29/9/2015) `SentinelAPI.get_products()` and `SentinelAPI.get_product_info()` can raise `ValueError: No JSON object could be decoded`. This was seen to happen when scihub.esa.int is in maintenance mode and intermittently at other times. It is caused by the server returning an HTTP status code 200 OK (so, no `requests.exceptions.HTTPError` is raised) and an HTML page saying: _'PAGE NOT FOUND - Oops, something went wrong. The page you were trying to access is (temporarily) unavailablby e'_, which of course cannot be parsed as JSON. Note that `SentinelAPI.get_product_info()` is also called by `SentinelAPI.download()`.

* (16/9/2015) `SentinelAPI.download()` and `SentinelAPI.download_all()` can raise `pycurl.error: (52, 'Empty reply from server')`. This was seen to happen when scihub.esa.int is in maintenance mode.