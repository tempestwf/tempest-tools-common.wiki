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
### Example of Extracted data

The method that extracts the data from the framework looks like this (use as a reference when you want to pull something out of it):

```
/**
 * Returns values array with a top level key. Used to get data that will be stored on a array helper array.
 *
 * @return array
 * @throws \RuntimeException
 * @throws \UnexpectedValueException
 * @throws \LogicException
 */
public function extractValues() : array
{
	$request = $this->getRequest();
	$options = $this->getExtractorOptions();
	$requestValues = [];
	if ($options['request']['enabled'] === true) {
		$requestValues['requestObject'] = $request;
		$requestValues['requestParams'] = $request->all();
		$requestValues['eTags'] = $request->getETags();
		$requestValues['defaultLocale'] = $request->getDefaultLocale();
		$requestValues['contentType'] = $request->getContentType();
		$requestValues['content'] = $request->getContent();
		$requestValues['clientIp'] = $request->getClientIp();
		$requestValues['clientIps'] = $request->getClientIps();
		$requestValues['basePath'] = $request->getBasePath();
		$requestValues['baseUrl'] = $request->getBaseUrl();
		$requestValues['method'] = $request->getMethod();
		$requestValues['uri'] = $request->getUri();
		$requestValues['requestUri'] = $request->getRequestUri();
		$requestValues['requestFormat'] = $request->getRequestFormat();
		$requestValues['host'] = $request->getHost();
		$requestValues['httpHost'] = $request->getHttpHost();
		$requestValues['schemeAndHttpHost'] = $request->getSchemeAndHttpHost();
		$requestValues['local'] = $request->getLocale();
		$requestValues['pathInfo'] = $request->getPathInfo();
		$requestValues['port'] = $request->getPort();
		$requestValues['password'] = $request->getPassword();
		$requestValues['preferredLanguage'] = $request->getPreferredLanguage();
		$requestValues['queryString'] = $request->getQueryString();
		$requestValues['scriptName'] = $request->getScriptName();
		$requestValues['user'] = $request->getUser();
		$requestValues['userInfo'] = $request->getUserInfo();
		$requestValues['root'] = $request->root();
		$requestValues['url'] = $request->url();
		$requestValues['fullUrl'] = $request->fullUrl();
		$requestValues['decodePath'] = $request->decodedPath();
		$requestValues['ajax'] = $request->ajax();
		$requestValues['pjax'] = $request->pjax();
		$requestValues['secure'] = $request->secure();
		$requestValues['isJson'] = $request->isJson();
		$requestValues['expectsJson'] = $request->expectsJson();
		$requestValues['wantsJson'] = $request->wantsJson();
		$requestValues['acceptsJson'] = $request->acceptsJson();
		$requestValues['acceptsHtml'] = $request->acceptsHtml();
		$requestValues['bearerToken'] = $request->bearerToken();
		$requestValues['fingerPrint'] =  $request->fingerprint();

		//Not tested:
		if ($options['request']['all'] === true) {
			$requestValues['encodings'] = $request->getEncodings();
			$requestValues['charsets'] = $request->getCharsets();
			$requestValues['userResolver'] = $request->getUserResolver();
			$requestValues['realMethod'] = $request->getRealMethod();
			$requestValues['languages'] = $request->getLanguages();
			$requestValues['routeResolver'] = $request->getRouteResolver();
			$requestValues['session'] = $request->getSession();
			$requestValues['acceptableContentTypes'] = $request->getAcceptableContentTypes();

		}
	}

	$routeValues = [];
	if ($options['route']['enabled'] === true) {
		$route = $request->route();
		$routeValues['actions'] = $route->getAction();
		$routeValues['uri'] = $route->getUri();
		$routeValues['path'] = $route->getPath();
		$routeValues['name'] = $route->getName();
		$routeValues['action'] = $route->getAction();
		$routeValues['actionName'] = $route->getActionName();
		$routeValues['methods'] = $route->getMethods();
		$routeValues['httpOnly'] = $route->httpOnly();
		$routeValues['httpsOnly'] = $route->httpsOnly();
		$routeValues['secure'] = $route->secure();
		$routeValues['domain'] = $route->domain();
		$routeValues['parameters'] = $route->parameters();
	}
	$config = [];
	if ($options['config']['enabled'] === true) {
		$config = Config::all();
	}

	$environment = NULL;
	if ($options['environment']['enabled'] === true) {
		$environment = App::environment();
	}
	$envVars = [];
	if ($options['environmentVars']['enabled'] === true) {
		$envVars = $_ENV;
	}

	return [
		CommonArrayObjectKeyConstants::FRAMEWORK_KEY_NAME=>[
			'request'=>$requestValues,
			'route'=>$routeValues,
			'config'=>$config,
			'environment'=>$environment,
			'environmentVars'=>$envVars
		]
	];
}
```



