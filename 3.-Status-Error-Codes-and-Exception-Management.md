# Status/Error Codes and Exception Management
APIs are not 100% reliable. For this reason, being able to handle errors caused by timeouts (when the server takes too long to respond), server errors (when the server crashed on the opposite end), or transfer exceptions whent the connection got cut before a ressonse came through.

## Try-Catch API calls
Try-Catch is common in most languages and is used to, for a better word, swallow errors that could break your flow so that your flow continues to completion. There are two components that require each other: try block and catch block. Any cannot be ommited. The try block encapsulates the code you want to normally run, whereas the catch block handles what you want to do when an error is encountered. 
```php
H;
try {
	A;
	B;
	C;
} catch (exception) {
	D;
	E;
}
F;
```

The idea behind try-catch is that on a good day, your code will run H->A->B->C->F and then end. H and F can be there or not. That depends on what you wish to run before and after the try-catch block. The best practice is to put sensitive code - code that might fail such as API calls, reading database or calling a code that sometimes works or fails such as A, B, and C. When the code is running and B fails, the catch will handle the error and continue to D and E. That is, C will not run. Usually D and E statements to help you clean up any file you opened or handle any file you want to delete since it won't be used anymore, or to log the error message from the exception. Every exception shows you the exception or error type, the message and the trace string (a line by line of every code that run before the error in reverse chronology most times)

## Logging
Logging is the act of persisting runtime information to a storage system: database, or file commonly. In Laravel, the default logging is to a file in the `storage/logs` folder. When the logging config is set to daily, the file name begins with `laravel-yyyy-mm-dd.log`. If the logging is set to single file then the filename is `laravel.log`. Logging is one of the easiest ways to debug whilst building code. It requires no extra setup in Laravel. The `\Illuminate\Support\Facades\Log` facade class allows to immediately log variables or arrays/objects. Stings, Integers and Booleans can be logged without any encoding since PHP will automatically convert them to strings. For objects and arrays, you must encode to a string using json_encode before logging else an exception or error will happen. Logging enables one to choose the level of severity of the information logged. The common levels in Laravel are:
* `Log::critical($message);`: to log critical conditions such as the application definitely will break after this error
* `Log::error($message);`: to log errors caught during runtime
* `Log::info($message);`: to log data is informational for the reader such as step that is ongoing 
* `Log::debug($message);`: to log data that is used to understand the code at that point such as revealing what a variable is to understand the rest of the code

**Examples**
```php
Log::error("This is the boy" . $integer);
Log::info("The data is: " . json_encode($array));
```

Sometimes you will see the code as `Log::info("The data is: ", $array);`. You will notice a comma instead and that there is no `json_encode` call on the array. This is because the `Log` function allows you to **pass only arrays not objects** as the second parameter and will automatically convert to a string to be logged.

## Interpreting HTTP Status Codes
**2xx: Successful**
Message	Description
200 OK	The request is OK.
201 Created	The request is complete, and a new resource is created .
202 Accepted	The request is accepted for processing, but the processing is not complete.
204 No Content	A status code and a header are given in the response, but there is no entity-body in the reply.

**3xx: Redirection**
301 Moved Permanently	The requested page has moved to a new url .
302 Found	The requested page has moved temporarily to a new url .
307 Temporary Redirect	The requested page has moved temporarily to a new url.

**4xx: Client Error**
400 Bad Request	The server did not understand the request.
401 Unauthorized	The requested page needs a username and a password.
403 Forbidden	Access is forbidden to the requested page.
404 Not Found	The server can not find the requested page.
405 Method Not Allowed	The method specified in the request is not allowed.
406 Not Acceptable	The server can only generate a response that is not accepted by the client.
408 Request Timeout	The request took longer than the server was prepared to wait.
409 Conflict	The request could not be completed because of a conflict.
413 Request Entity Too Large	The server will not accept the request, because the request entity is too large.

**5xx: Server Error**
500 Internal Server Error	The request was not completed. The server met an unexpected condition.
502 Bad Gateway	The request was not completed. The server received an invalid response from the upstream server.
503 Service Unavailable	The request was not completed. The server is temporarily overloading or down.
504 Gateway Timeout	The gateway has timed out.

## Guzzle Exceptions (Client, Server, Connect) 
Guzzle which is the most common client you will use for API calls, throws a number of exceptions. The most important ones are the `ClientException`, `ServerException` and `ConnectException`.
* **ClientException**: is thrown for 400 level errors. For these errors there could be a response body with content that can be read. An example could be an explanation of what was wrong with the request you sent and how to fix it. It is important to get the content when this happens, and if you have to process it you process it. 
* **ServerException**: is thrown for 500 level errors
* **ConnectException**: is thrown when the connection disconnects due to timeouts or internet failure
* **Exception**: generic exception to catch at the end of all catches

```php
 public function callPostApi() {
	 Log::debug("[ApiService][callPostApi]\t...Called");
	 try {
		 $httpClient = new Client();
		 $credentials = ['username' => $this->username, 'password' => $this->password];
		 $httpResponse = $httpClient->post("https://example.com/post-api",
										   ['verify' => false, 'form_params' => $credentials]);        
	 } catch (ServerException $exception) {
            Log::error("[ApiService][callPostApi]\t... Server Exception ".$exception->getResponse()->getBody()->getContents());
	 } catch (ClientException $exception){
            Log::error("[ApiService][callPostApi]\t... ClientException  ".$exception->getResponse()->getBody()->getContents());
	 } catch (ConnectException $exception){
             Log::error("[ApiService][callPostApi]\t... Connect Exception ".$exception->getResponse()->getBody()->getContents());
	 } catch (\Exception $exception){
		 Log::error("[ApiService][callPostApi]\t... Exception  ". $exception->getMessage());
		 Log::error("[ApiService][callPostApi]\t... Trace  " . $exception->getTraceAsString());
	 }
	 return null;
 }
```

## Client-specific error codes and messages
Sometimes, a client's API will return a status 200 to show that the request was successful but not necessarily mean that the task was successful. For example, when you request an API to transfer money to a bank account, the response status code could be a 2xx to mean successful. However, the money transfer could have failed. In such circumstances. the response body from the server will show the status. Take note of the following examples wihich both respond with a 2xx HTTP code.

**Task Sucessful**
```json
{
	"status_code": 200,
	"status_message": "Processed successfully"
}
```

**Task Unsucessful**
```json
{
	"status_code": 400,
	"status_message": "Failed to process successfully"
}
```

In this case, the user must read the response and get the `"status_code"` value and then interpret the client specific code. For this client a 400 status_code means transaction failed.

In some cases, the failure response will come as a HTTP 400 Bad Request with the response body for task unsuccessful. In such a situation, an exception will be thrown because all HTTP Codes 4xx and 5xx are seen as exceptions by Guzzle in PHP. It is important to catch this 400 or 500 error in the `ClientException` or `ServerException` catch and then read the response in that catch body before finishing the function. Testing the clien't API with POSTMAN or reading the documentation will help decide on which exception to apply to.
```php
try {
// API called here	
} catch (ServerException $exception) {
	$response = $exception->getResponse();
	$responseBodyAsString = $response->getBody()->getContents();
	if (do some test here) {
		// Handle failure here
	}
} catch (ClientException $exception){
	Log::error("[ApiService][callPostApi]\t... ClientException  ".$exception->getResponse()->getBody()->getContents());
} catch (ConnectException $exception){
	Log::error("[ApiService][callPostApi]\t... Connect Exception ".$exception->getResponse()->getBody()->getContents());
} catch (\Exception $exception){
	Log::error("[ApiService][callPostApi]\t... Exception  ". $exception->getMessage());
	Log::error("[ApiService][callPostApi]\t... Trace  " . $exception->getTraceAsString());
}
return null;
```