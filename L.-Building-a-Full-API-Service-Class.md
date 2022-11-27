# Building a Full API Service Class
Most API integrations are similar and hence repeatable. This allows us to have templates and generic steps to follow when integrating APIs. A lot of the time, integrating an API means making it possible to call an API provider's service in your application and interpret the responses into a usable or specified format. Here, the API will be used in other classes or products within the application. Other times, you would be required to expose the integrated API in your own format or way, and you would have to define routes and controllers based on your API design. Creating routes and a controller also helps with testing your application using Postman or any API testing tool by exposing them

## Routes [Optional]
In a Laravel application, you define the routes in routes/api.php. For every endpoint you want to have you add a route using the following format: `Route::get('/endpoint-name', 'YourController@functionNameInController')->name('creative.name.here');`

The ::get can be changed to ::post or any HTTP method that you want the endpoint to have. The `endpoint-name` should match what the route will do, and it's the part after the base url. `YourController` should be the path to your controller class. `functionNameInController` should match the function in the class you want to handle the call to the route. `creative.name.here` can be any name to identify that route.
## Controller [Optional]
Controllers are classes that sit between the View for web or Requests for APIs and the Business Logic or Services that will handle the actual logic. Controllers are created in laravel using `php artisan make:controller ControllerName`. Every function in the controller class should handle exactly one route and call the required Service class which will be defined later on.

**Template for Controller**
```php
<?php

namespace App\Http\Controllers;

use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Log;

class YourController extends Controller
{
    public function functionName(Request $request)
    {
        try {
			// Prepare values to pass to service class and or do validation as well
            $parameters = [];
            $variable1 = $request->variable;
            Log::debug("[YourController][functionName]\t...Calling ServiceClass Service");
            $result = ServiceClass::doAction($variable1, $parameters); // Call service class with the required action 
        } catch (\Exception $e) { // Catch any exception and respond with a json following a format
            Log::error("[YourController][functionName]\t...Error: " . $e->getMessage());
            Log::error("[YourController][functionName]\t...Error: " . $e->getTraceAsString());
            return response()->json([
                "success" => false,
                "code" => 99,
                "errors" => null,
            ], 500);
        }

        return $result; // Return $result if service class was called successfully
    }
}

```

## API Service template
```php
<?php

namespace App/Service/Example; // Namespace should match correct namespacing style
	
// imports of classes used in this file
use GuzzleHttp\Client;
use GuzzleHttp\Exception\ClientException;
use GuzzleHttp\Exception\ServerException;
use GuzzleHttp\Exception\ConnectException;
use Illuminate\Support\Facades\Log;
	
class ServiceClassName { // Give class name that is recognizable such as the name of the API provider like Reloadly
   public static function actionName($variable1, $variable2) { // Give the function a name that says what it does like getProducts, makeOrder, debitWallet etc
	   try {
		   // Perform any pre-request actions here such as get the token, or call a model from the db or any data that is required before making the request
		   $token = "....";
		   
		   $httpClient = new Client();     
		   $body = [
			   "variable1" => $variable1,
			   "variable2" => $variable2,
			   "country" => "GHA", 
		   ];
		   
		   $uri = env("PROVIDER_NAME_API_URL") . "/endpoint";

		   $response = $httpClient->post($uri, [
			   'headers' => [
				   'Accept' => 'application/json',
				   'Authorization' => 'Bearer ' . $token,          
			   ],        
			   'json' => $body,         
		   ]);

		   Log::info("[ProviderName][actionName]\t Status: \t" .
                    $response->getStatusCode() . "\t:\t" . $response->getBody());

		   $json_response = json_decode($response->getBody(), true); // getBody() returns JSON string which must be converted to PHP array using json_decode with true second variable                
		   if (!empty($json_response) && is_array($json_response)) {
			   // Return response as PHP array for use later or check if an array key exists and get the necessary values
			   // You are free to do any additional work such as removing key-values in the response or remapping the response to a new key-value structure
			   return $json_response;
		   }
        } catch (ClientException $exception) { // Exception caught when a 4xx HTTP status is received
		   Log::error("[ProviderName][actionName] ... ClientException ... \t"
                . $exception->getResponse()->getBody()->getContents());
        } catch (ConnectException $exception) { // Exception for when there is a connection issue to the API server    
		   Log::error("[ProviderName][actionName] ... ConnectException... \t"
                . $exception->getResponse()->getBody()->getContents());
        } catch (ServerException $exception) { // Exception for when there is a 5xx HTTP status
		   Log::error("[ProviderName][actionName]\t... ServerException ... \t"
                . $exception->getResponse()->getBody()->getContents());
        } catch (\Exception $exception) { // Fallback. Always called when exception is thrown
		   Log::error("[ProviderName][actionName] ... Exception... \t" . $exception->getMessage());      
		   Log::error("[ProviderName][actionName] ... Trace... \t" . $exception->getTraceAsString());
        }
        return null; // Called when no return has been called anywhere before. Useful to return null as a form of failure
    }	
}
```