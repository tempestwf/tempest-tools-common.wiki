### Forward:
 
The Laravel extractor takes a Laravel request object, and retrieves all the relevant data from it via the extractValues method. This method is called from the ArrayHelper class described elsewhere in the documentation.
 
It is used to populate an ArrayHelper array with crucial information about the current user request.
 
## Sample usage:
```
$arrayHelper = new ArrayHelper();
$laravelExtractor = new Extractor($request);
$arrayHelper->extract([$laravelExtractor, $user]);
```
 
When trying to figure out the path to a specific piece of data, I recommend looking at the array structure in your debugger.
