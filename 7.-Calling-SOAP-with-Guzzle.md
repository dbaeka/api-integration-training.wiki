# Calling SOAP with Guzzle
Guzzle is a package bundled with Laravel by default. It is an API client for performing all manner of API requests and is heavily armed to perform all your API request needs. 

When integrating a provider, and after exploring the API in Postman, the next step is to create a class file for the API provider such as VISA or MTN and create functions that represent each request you tested in Postman. Some times, you might need other functions to perform common tasks that you don't want to repeat to simply call in your main API functions (this is the **D**-on't **R**-epeat **Y**-ourself principle)

SOAP requires additional setup such as passing the `Content-Type: text/xml` and setting the right XML request to send. Note that responses are sent back as SOAP XML and if you want PHP to interpret the results, you have to manually deserialize the response using packages such as [DracoBlue/Craur](https://github.com/DracoBlue/Craur). **SOAP HTTP Method by default is POST.**

In each class function that makes an API call, the structure is the same.
```php
try {
	1. Perform pre-request tasks here
	2. Initialize Guzzle Client: $client = Client();
	3. Call client with post method and header with Content-Type set to text/xml: $response = $client->post(URL, [soap_string, headers]);
	4. Do additional tasks with $response such as check status code and body
	5. Decode XML string with Craur package into a Craur node: $node = Craur::createFromXml($response->getBody());
	6. Decode the Craur node into an associative array: $array_response = json_decode($node->toJsonString(), true);
	7. Return or perform additional actions with $json_response
} catch (exception) {
	Handle actions you want to perform when there is an exception such as logging
}
```


**Sample Template**
```php
<?php

namespace App/Example; // Namespace should match correct namespacing style
	
// imports of classes used in this file
use GuzzleHttp\Client;
use GuzzleHttp\Exception\ClientException;
use GuzzleHttp\Exception\ServerException;
use GuzzleHttp\Exception\ConnectException;
use Illuminate\Support\Facades\Log;
use Craur; // Additional add here for XML parsing
	
class ProviderName { // Give class name that is recognizable such as the name of the API provider like Reloadly
   public static function actionName($variable1, $variable2) { // Give the function a name that says what it does like getProducts, makeOrder, debitWallet etc
	   try {
		   // Perform any pre-request actions here such as get the token, or call a model from the db or any data that is required before making the request
		   
		   $httpClient = new Client();     
		   $body = "
<?xml version=\"1.0\" encoding=\"UTF-8\"?>
<SOAP-ENV:Envelope xmlns:SOAP-ENV=\"http://schemas.xmlsoap.org/soap/envelope/\" xmlns:xsd=\"http://www.w3.org/2001/XMLSchema\" xmlns:xsi=\"http://www.w3.org/2001/XMLSchema-instance\" xmlns:SOAP-ENC=\"http://schemas.xmlsoap.org/soap/encoding/\">
  <SOAP-ENV:Body>
    <operationName>
        <variable1>$variable1</variable1>
        <variable2>$variable2</variable2>
        <country>GHA</country>
    </operationName>
  </SOAP-ENV:Body>
</SOAP-ENV:Envelope>    
		  ";
		   
		   $uri = env("PROVIDER_NAME_API_URL");

		   $response = $httpClient->post($uri, [
			   'headers' => [
				   'Content-Type' => 'text/html;charset=UTF-8'      
			   ],        
			   'body' => $body,         
		   ]);

		   Log::info("[ProviderName][actionName]\t Status: \t" .
                    $response->getStatusCode() . "\t:\t" . $response->getBody());

		   $node = Craur::createFromXml($response->getBody()); // parse XML into PHP format
		   $array_response = json_decode($node->toJsonString(), true); // toJsonString() returns JSON string which must be converted to PHP array using json_decode with true second variable                
		   if (!empty($array_response) && is_array($array_response)) {
			   // Return response as PHP array for use later or check if an array key exists and get the necessary values
			   // You are free to do any additional work such as removing key-values in the response or remapping the response to a new key-value structure
			   return $array_response;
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