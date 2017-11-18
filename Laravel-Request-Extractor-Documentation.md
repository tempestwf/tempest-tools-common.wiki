### Forward:
 
The Laravel extractor takes a Laravel request object, and retrieves all the relevant data from it via the extractValues method. This method is called from the ArrayHelper class described elsewhere in the documentation.
 
It is used to populate an ArrayHelper array with crucial information about the current user request.
 
## Sample usage:
```
$arrayHelper = new ArrayHelper();
$laravelExtractor = new Extractor($request);
$arrayHelper->extract([$laravelExtractor, $user]);
```

###Using the Middleware

The Extractor comes with a piece of Middleware you can add to a route in order to use the functionality.

##Installation

Make sure you add the Middleware to your Kernel.php by adding it to the $routeMiddleware.

```
protected $routeMiddleware = [
	'auth.basic' => AuthenticateWithBasicAuth::class,
	'throttle'   => ThrottleRequests::class,
	'acl' => AclMiddleware::class,
	'basic.extractor' => BasicDataExtractorMiddleware::class,
	'prime.controller' => PrimeControllerMiddleware::class
];
```

##Assigning the Middleware to a route

Once you have the Middleware installed you can assign it to any route. It will extract the data and apply to a controller.

Make sure that your controller implements the "HasArrayHelperContract" contract first.

Here is a simple example of a route with the extractor added to it:

```
$api->version(
	'V1',
	[
		'middleware' => ['api.auth', 'basic.extractor', 'acl'],
		'provider'   => 'V1',
		'permissions' => [ArrayExpressionBuilder::template(PermissionsTemplatesConstants::URI_AND_REQUEST_METHOD)]
	],
	function () use ($api)
	{
		$api->get('auth/me', 'App\API\V1\Controllers\UserController@me');
	}
);
```

###Adding custom extractors

The Middleware also allows you to add Objects or ArrayExpressions that return objects. These objects must implement the "ExtractableContract" contract. Put these objects or expressions in the additionalExtractors option for the route.

Extraction will be run on these objects and added to the ArrayObject used by the ArrayHelper.

Here is an example of a route:

```
// For testing:
$api->version(
    'V1',
    [
        'middleware' => ['basic.extractor', 'prime.controller', 'acl'],
        'provider'   => 'V1',
        'permissions' => [ArrayExpressionBuilder::template(PermissionsTemplatesConstants::URI)],
        'additionalExtractors' =>[ArrayExpressionBuilder::closure(function ($params) {
            /** @var UserController $controller */
            $controller = $params['controller'];
            return $controller->getUser();
        })]
    ],
    function () use ($api)
    {
        $api->resources([
            'fail/user'=> UserController::class
        ]);
    }
);
```



