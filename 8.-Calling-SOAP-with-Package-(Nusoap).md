# Calling SOAP with Package (Nusoap)
Guzzle is a package bundled with Laravel by default. It is an API client for performing all manner of API requests and is heavily armed to perform all your API request needs. 

When integrating a provider, and after exploring the API in Postman, the next step is to create a class file for the API provider such as VISA or MTN and create functions that represent each request you tested in Postman. Some times, you might need other functions to perform common tasks that you don't want to repeat to simply call in your main API functions (this is the **D**-on't **R**-epeat **Y**-ourself principle)

[Nusoap](https://github.com/dbaeka/nusoap) is a package that allows you to interact with SOAP APIs using regular PHP arrays (JSON format) rather than XML. The Nusoap package must be added to the Laravel app using composer. The package is a private package and requires that you add the repository to the `composer.json` before running `composer require dbaeka/nusoap` to add the package. **Nusoap package requires you know the WSDL URL for the web service. You can get this from the API provider.** You can use the -`$client>operations` after initializing the client to get the accepted operations/methods.

**composer.json**
```json
{
	...
	"repositories": [
		{ 
			"type": "git",
			"url": "https://github.com/dbaeka/cybersource-sdk-php-laravel.git",      
			"reference": "master"
		}
	],
	...
	
}
```

In each class function that makes an API call, the structure is the same.
```php
try {
	1. Perform pre-request tasks here
	2. Initialize Nusoap Client: $client = nusoap_client(URL, "wsdl");
	3. Set encoding: $client->soap_defencoding = 'UTF-8';
	4. Call client with call and method/operation with the body: $response = $client->call(operation, [parent_tag => parameters]);
	5. Serialize and Deserialize $response to ensure all nests are associative arrays: $response = json_decode(json_encode($response), true);
	6. Check for faults if error XML returned: $client->fault
	7. Return or perform additional actions with $response which already is decoded for PHP use
} catch (exception) {
	Handle actions you want to perform when there is an exception such as logging
}
```


**Sample Template**
```php
<?php

namespace App/Example; // Namespace should match correct namespacing style
	
// imports of classes used in this file
use Dbaeka\Nusoap\nusoap_client;
use Illuminate\Support\Facades\Log;

class ProviderName { // Give class name that is recognizable such as the name of the API provider like Reloadly
   public static function actionName($variable1, $variable2) { // Give the function a name that says what it does like getProducts, makeOrder, debitWallet etc
	   try {
		   // Perform any pre-request actions here such as get the token, or call a model from the db or any data that is required before making the request
		   
		   $uri = env("PROVIDER_NAME_API_WSDL_URL");
		   $httpClient = new nusoap_client($uri, "wsdl");    
		   $httpClient->soap_defencoding = 'UTF-8';
		   $body = [
			   "variable1" => $variable1,
			   "variable2" => $variable2,
			   "country" => "GHA", 
		   ];

		   $response = $httpClient->call("operationName", [
			   'parentTag' => $body,         
		   ]); // Where operation name is the method name being called from the list of available operations retrieved using $httpClient->operations. Second parameter is an array with the parent tag of the body elements as the key and the body containing those elements

		   Log::info("[ProviderName][actionName]\t Response: \t" .
                    $response->responseData);
		   
		   if (is_array($response)) { // Serialize and deserialize to ensure array       
			   $response = json_decode(json_encode($response), true);         
		   }

		   if ($this->client->fault) { // Will be true if an error was encountered
			   // Handle errors returned in $response by confirming which field holds the errors
		   }
		   return $response;
	   } catch (\Exception $exception) { 
		   Log::error("[ProviderName][actionName] ... Exception... \t" . $exception->getMessage());      
		   Log::error("[ProviderName][actionName] ... Trace... \t" . $exception->getTraceAsString());
        }
        return null; // Called when no return has been called anywhere before. Useful to return null as a form of failure
    }	
}
```