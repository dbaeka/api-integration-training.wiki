# Project – Integrate a real-world API and walk-through

The goal of this project is to fully integrate the [Reloadly Gift Card API](https://docs.reloadly.com/gift-cards) to enable anyone purchase different gift cards from Reloadly. For your integration, you will extend a Laravel application by adding the additional code to complete this project. The project is interactive and should enable you complete the project with ease. Most API integrations will follow these steps. Your API integration will make sure the application can do the following:
**Features**
- Check Account Balance
- Check the Status of a Transaction
- Get list of transaction history
- Buy a Gift Card

**LET'S BEGIN!!**
### Review API Documentation
Visit the API docs [link](https://docs.reloadly.com/gift-cards) to get yourself familiar with the API document. Remember to:
- Identify the necessary URLs. When integrating initially you would be using the sandbox environment.
- Identify all endpoints and understand the request bodies and their responses.
- Identify the authentication method and wonder how you can get the keys (Hint: Keys are provided in the next section.)

### Testing in Postman
**API Client ID: f7YU5YXv9Ij65HQtRBxPs2z4ImLfBLFP**
**API Client Secret: TxVWZNv60O-kR4zNuWhQwM2ox1Sv4z-fEdM3FggyNSW9WR1FtBQTapmtXToodzx**
- Create a collection in Postman and name it Reloadly
- Create variables for the client id and client secret. Remember to use the Current Value for the variable.
- If there is an Authentication request to get the token, create the request to get the request and call it Get Access Token. (The docs should show you how to get the authentication done to get the token). Save the Response as an Example
- Create a request for all the endpoints in the API docs and test them with the authorization token retrieved. Save the Responses as an Example for each Request.
- Identify the API endpoints that will enable you achieve the features listed in the introduction. Be sure to know which APIs depend on each other to completely get the desired effect. In Postman, you can group APIs that need each other together in a folder. 
- Do not move to the next step until you are confident which API endpoints will help you get the features implemeted. You can keep notes with a flow of how to get this done.

### Setting Up Your Environment
- Clone the application into your local machine using `git clone https://github.com/dbaeka/api-integration-training.git`
- Create a new branch by running `git checkout -b feature/reloady-integration`
- Run composer install to install the packages locally
- Create a database called `integration-training` in your choice of database flavors (MySQL, Oracle etc)
- Set up database variables in the `.env` file
- Run `php artisan migrate` to create the tables in the database you created above
- Run `php artisan serve` if you are not using a custom service such as Valet or Variant to host your app locally. If the app is running successfully, sending a POST request to <http://localhost:PORT/api/alive> should return a JSON with message ***I am ALIVE baby!***
- You are now ready to begin integration

### Setting Up Service Class
- Create a foler in the app folder called Services to get `app/Services`
- In the `app/Services` folder create a file called RelaodlyService.php
- Edit the ReloadlyService.php file: add the namespace, define the class name.
- Add a private static function for all the request examples you tested in Postman. Only add those you think you will need to implement the features in the introduction. Key is to search for the ones that will achieve the features and then add all the requests they depend on as well. For instance, you will notice that the request to make an order requires that you get product info, so depends on the get product endpoint. This is the Postman -> PHP phase.
```php
<?php

namespace App\Services;
	
class ReloadlyService {
	private static function getAccessToken() {
			return "Work In Progress";
	}
	
	private static function getBalance() {
		return "Work In Progress";
	}
	
	private static function getCountries() {
		return "Work In Progress";
	}
	
	private static function getCountryByIso() {
		return "Work In Progress";
	}
	
	private static function getProducts() {
		return "Work In Progress";
	}
	//.... Add the rest of the function 
}
```
- Add public static functions for each feature. These are the functions that will connect all the private request functions you defined above. They most likely will not be more in number than the number of features you are building. 
```php
<?php

namespace App\Services;
	
class ReloadlyService {
	public static function checkAccountBalance() {
		return "Work In Progress";
	}
	
	public static function checkTransactionStatus() {
		return "Work In Progress";
	}
	
	public static function getTransactionHistory() {
		return "Work In Progress";
	}
	
	public static function buyGiftCard() {
		return "Work In Progress";
	}
}
```

### Routes
- Edit the **routes/api.php** file to add additional routes for each feature.
- Add the following in the file. **Note** that the POST HTTP method is used for requests that require a body request with more than one parameter. When choosing GET, you will notice that the API documentation will have keywords like **Get** for that endpoint: example ***Get* Account Balance**. When the request also requires only one parameter you can use a GET method and pass the information in the URL. For example "**/get-balance/{phone-number**}". Here, `phone-number` is the parameter that you will add to the URL. If the information is sensitive like password, pass that in the body and make it a POST instead of GET. **Never pass sensitive information in the URL**. As you develop, you might update the methods in the `routes/api.php` as and when  depending on whether we need to pass a lot of information in the request body. As a rule of thumb when the request requires a lot of data to be sent and the data can be sensitive such as personal information it is better to make the route a POST method as it is better at handling such situations.
```php
Route::get('/get-account-balance', 'App\Http\Controllers\ReloadlyController@getBalance')->name('post.get-account-balance'); // The name after the @ sign is the name of the function to call in the controller
Route::get('/get-transaction-status/{id}', 'App\Http\Controllers\ReloadlyController@getTransactionStatus')->name('post.get-transaction-status'); // The {id} means a variable that will be passed in the URL endpoint, so Laravel identifies that as a parameter passed to it
Route::post('/get-transaction-history', 'App\Http\Controllers\ReloadlyController@getTransactionHistory')->name('post.get-transaction-history');
// .... Add the routes for the other features

```

- Add the other routes for the other features following the rule above.

### Controller
- Run `php artisan make:controller ReloadlyController` to create a file called **ReloadlyController.php** in the **app/Http/Controllers** folder
- Edit this controller file and add functions for each feature: create a function for each function. Each route we create later on will call this controller function which will handle data validation, calling the service and returning the values.
```php
<?php
	
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Services\ReloadlyService; // to start using the ReloadlyService created earlier

class ReloadlyController extends Controller {
	public function getBalance(Request $request) {
		// Can perform validation of request data or log some additional info
		try {
			$result = ReloadlyService::checkAccountBalance();    
		} catch (\Exception $exception) {
			// Log error here using what you have learnt
			return response()->json([
				'code' => // design the code you want to use for internal errors and return here,
				'message' => 'Internal error encountered'
			], 400); // 400 is the HTTP status to return. If you want to return 200, remove the 400
		}
		return $result; // Will be worked on later to transform the data into a required form
	}
	
	public function getTransactionStatus($id, Request $request) { // Added the $id variable defined in the routes as a parameter to use later
		try {
			$result = ReloadlyService::getTransactionHistory();    
		} catch (\Exception $exception) {
			// Log error here using what you have learnt
			return response()->json([
				'code' => // design the code you want to use for internal errors and return here,
				'message' => 'Internal error encountered'
			], 400);
		}
		return $result; // Will be worked on later to transform the data into a required form
	}
	
	public function getTransactionHistory(Request $request) {
		try {
			$result = ReloadlyService::getTransactionHistory();    
		} catch (\Exception $exception) {
			// Log error here using what you have learnt
			return response()->json([
				'code' => // design the code you want to use for internal errors and return here,
				'message' => 'Internal error encountered'
			], 400);
		}
		return $result; // Will be worked on later to transform the data into a required form
	}
	
	// .... Create functions for the other two features here
}
...
```

- Create the other features similar to the **getBalance** and **getTransactionHistory** functions, making sure they call the correct ReloadlyService functions.
- At this point, calling the endpoints you defined above should not give you a 404 and should give you a response **"Work In Progress"** in Postman

### Postman Re-visit
- Open up Postman. You can use the same collection you created earlier or create a new collection.
- Create new requests for calling your local application endpoints, similar to what you did for calling the Reloadly endpoints. Create a request to call <http://localhost:PORT/api/get-account-balance> and the others
- For each of these requests, build the correct request body based on what Reloadly requires from their API if it is a POST request. For GET requests like get Balance, there is no need to pass a request body. For a post request like **get transaction history**, design the request body based on the info you feel are important. Most of the time these will be the required fields in the API doc. Referring to the Reloadly API, **Get Transactions** has the following parameters: **size, page, startDate and endDate**. In the original Reloadly API, it is a GET request so you use those as query parameters in the URL. But since we have made our request POST, we will request our users pass in a JSON string. We can also change how we want the names of those values to be. For instance we do not want to use the camel case for **startDate** and **endDate** in our API, so we will use snake case `start_date` and `end_date`
```json
{
	"size": 10,
	"page": 1,
	"start_date": "2020-01-01",
	"end_date": "2021-01-01"
}
```
Notice we are using Y-m-d as our date format but Reloadly requires Y-m-d H:m:s. All these are changes we have made to hide the Reloadly side of things and simplify what we need and how we need it for our application.
- Once you have all the four requests built up, testing them again with the added payloads should say **"Work in Progress"**.

### Adding Validation in Controllers
- Add validation to the requests that come through the controller. Validation helps make sure the right data comes in. 
- In `ReloadlyController.php`, locate the **getTransactionHistory** function and add the line below before `$result = ReloadlyService::getTransactionHistory();`
```php
$data = $request->validate([          
	'size' => 'required|gt:0|lte:200', // field is required and should be greater than 0 but less than or equal to 200
	'page' => 'required|gt:0', // field is required and greater than 0 
	'start_date' => 'required|date_format:Y-m-d',
	'end_date' => 'required|date_format:Y-m-d',
]);
// If there is a missing data or the values fail to meet the validation rules above, an exception is thrown and will be caught if you have a try-catch surrounding this. If there is no error, the code will continue normally with $data containing the values: size, page, start_date, end_date
```
More validation rules for Laravel can be found here [Laravel Validation](https://laravel.com/docs/8.x/validation). Apply these rules based on what you deem fit to check before proceeding with the code.
- Do the same validations for the other functions by changing the parameters in the array for the rules and what to check. Not all functions will need validation. Traditionally **GET** and **DELTE** and **empty payload** requests do not need to be validated.
- For getTransactionStatus, you can do a raw validation to check if $id meets a certain criteria. For instance if you want to make sure $id is only numbers you could add: 
```php
if (!is_numeric($id) {
	return response()->json([
		
	]);
}	
```

### Finishing the First Service Function
- Edit `ReloadlyService.php` file by following the next steps.
- Import Log and Guzzle and the default exceptions in the file by adding 
```php
use GuzzleHttp\Client;
use GuzzleHttp\Exception\ClientException;
use GuzzleHttp\Exception\ServerException;
use GuzzleHttp\Exception\ConnectException;
use Illuminate\Support\Facades\Log; 
```
- Set the environment names in `.env` file with the following. Fill in the correct data:
```yaml
RELOADLY_GIFTCARD_BASE_URL="base_url here"
RELOADLY_GIFTCARD_AUTH_URL="auth url here"
RELOADLY_API_CLIENT_ID="client id here"
RELOADLY_API_CLIENT_SECRET="client secret here"
```
- In the **getAccessToken** function change the content to below
```php
private static function getAccessToken() {
	try {
		$uri = env('RELOADLY_GIFTCARD_AUTH_URL');
		$client_secret = env('RELOADLY_API_CLIENT_SECRET');
		$client_id = env('RELOADLY_API_CLIENT_ID');
		$audience = env('RELOADLY_GIFTCARD_BASE_URL');
		
		$httpClient = new Client();     
		$body = [
			"grant_type" => "client_credentials",	
			"audience" => $uri,	
			"client_id" => $client_id,
			"client_secret" => $client_secret,	   
		];
		
		Log::info("[ReloadlyService][getAccessToken]\t Calling: \t" . $uri);
		
		$response = $httpClient->post($uri, [   
			'headers' => [
				'Accept' => 'application/json',
				'Content' => 'application/json'	  
			],        
			'json' => $body,         
		]);
		   
		Log::info("[ReloadlyService][getAccessToken]\t Status: \t" .
                    $response->getStatusCode() . "\t:\t" . $response->getBody());	   
		$json_response = json_decode($response->getBody(), true); 	 
	
		if (!empty($json_response) && is_array($json_response)) {
			if (array_key_exists('access_token', $json_response)) {
				$token = $json_response['access_token'];   
				return $token;	
			}	 
		}
	} catch (ClientException $exception) { // Exception caught when a 4xx HTTP status is received 
		Log::error("[ReloadlyService][getAccessToken] ... ClientException ... \t"
                . $exception->getResponse()->getBody()->getContents());
	} catch (ConnectException $exception) { // Exception for when there is a connection issue to the API server    
		Log::error("[ReloadlyService][getAccessToken] ... ConnectException... \t"
                . $exception->getResponse()->getBody()->getContents());  
	} catch (ServerException $exception) { // Exception for when there is a 5xx HTTP status
		Log::error("[ReloadlyService][getAccessToken]\t... ServerException ... \t"
                . $exception->getResponse()->getBody()->getContents());
	} catch (\Exception $exception) { // Fallback. Always called when exception is thrown
		Log::error("[ReloadlyService][getAccessToken] ... Exception... \t" . $exception->getMessage());      
		Log::error("[ReloadlyService][getAccessToken] ... Trace... \t" . $exception->getTraceAsString());
	}
	return null;
}
```
- Since the access token is one such endpoints that you can cache since it only changes after it expires, you should implement caching based on the text in [Persistence, Caching and Jobs](https://github.com/dbaeka/api-integration-training/wiki/J.-Persistence,-Caching,-Callbacks-and-Jobs).

### Implementing another Service Function
- Edit the **getBalance** function to the following:
```php
private static function getBalance() {
	try {
		$token = self::getAccessToken(); // Call to get the token to use later
		$uri = env('RELOADLY_GIFTCARD_BASE_URL') . "/accounts/balance"; // Add correct endpoint here
		$httpClient = new Client();     		
		Log::info("[ReloadlyService][getBalance]\t Calling: \t" . $uri);
		
		$response = $httpClient->get($uri, [   
			'headers' => [
				'Accept' => 'application/json',
				'Content' => 'application/json', 
				'Authorization' => 'Bearer ' . $token // Add token here for authorization
			],                
		]);
		   
		Log::info("[ReloadlyService][getBalance]\t Status: \t" .
                    $response->getStatusCode() . "\t:\t" . $response->getBody());	   
		$json_response = json_decode($response->getBody(), true); 	 
	
		if (!empty($json_response) && is_array($json_response)) {			
			return $json_response;		 
		}
	} catch (ClientException $exception) { // Exception caught when a 4xx HTTP status is received 
		Log::error("[ReloadlyService][getBalance] ... ClientException ... \t"
                . $exception->getResponse()->getBody()->getContents());
	} catch (ConnectException $exception) { // Exception for when there is a connection issue to the API server    
		Log::error("[ReloadlyService][getBalance] ... ConnectException... \t"
                . $exception->getResponse()->getBody()->getContents());  
	} catch (ServerException $exception) { // Exception for when there is a 5xx HTTP status
		Log::error("[ReloadlyService][getBalance]\t... ServerException ... \t"
                . $exception->getResponse()->getBody()->getContents());
	} catch (\Exception $exception) { // Fallback. Always called when exception is thrown
		Log::error("[ReloadlyService][getBalance] ... Exception... \t" . $exception->getMessage());      
		Log::error("[ReloadlyService][getBalance] ... Trace... \t" . $exception->getTraceAsString());
	}
	return null;
}
```

### Tying First Feature Together
- Edit the `ReloadlyService.php` file and edit the content of the **checkAccountBalance** function. In this function, we tie all the requests to call before passing the result.
```php
public static function checkAccountBalance() {
	Log::info("[ReloadlyService][checkAccountBalance]\t Checking Account Balance");
	$balance_response = self::getBalance();
	if (!empty($balance_resposne)) {
		return [
			"code" => // Assign a code here for success you will use throughout
			"balance" => $balance_response["balance"],
			"currency" => $balance_response["currencyCode"],
			"message" => "Balance retrieved successfully"
		];
	}
	return [
		"code" => // Assign a code you will use for error getting balance
		"message" => "Could not retrieve the account balance"
	];
}
```
In the above, we transform the data into a format that we like that includes the **code** and **message**. You will do same for all the features you develop. The account balance has been done.

### Tips for the Other Features
- In the `ReloadlyController.php` file, after doing the validate and getting data, if it exists, you should pass $data to the service. For example, in the **getTransactionHistory**, you will change the service call line to ` $result = ReloadlyService::getTransactionHistory($data);`. 
- Recognize that in the Reloadly API not all data is required, so only request and pass data that you require.
- Only use the private static functions in `ReloadlyService` to call APIs. Do not do additional logic in there. Do all pre-request and post-request logic in the public static functions.
- Make sure to return a code and message and any additional information in the public static functions so your responses are uniform.

### Model Persistence
For the **buyGiftCard** function in `ReloadlyService.php`, you are required to save the information in the transactions table using the **Transaction** model found in `app/Models`. If you need more information on model usage, refere to the [Laravel Eloquent Model](https://laravel.com/docs/8.x/eloquent) documentation.
In the public static function buyGiftCard, before calling the requests to buy the Gift Card, create a record using
```php
$transaction = Transaction::create([
	"description" => "",
	"type" => "GIFTCARD", 
	"amount" => ""
	//.... Get the rest of the columns to fill from the DB
]);
```
Some of the fields like status is by default to 411 for Pending. After making the API requests, you will have to edit some fields such as the status to 200 to reflect success using `$transaction->status = 200;`. Don't forget to save after edits using `$transaction->save();`.

**BY THE TIME YOU GET TO THIS POINT, YOU SHOULD HAVE A COMPLETE WORKING APP SATISFYING ALL THE REQUIREMENTS**

### Deploying Changes
- In Terminal, while in the application directory, run `git add .`
- Run `git commit -m "Message here"` to commit changes
- Run `git push` to add your changes.
- Create a pull request by going to the code repository at [API Integration Application](https://github.com/dbaeka/api-integration-training).
- Select `Pull Requests` in the links horizontally on top of the page
- Click `New Pull Request`
- Make sure the **base** is **main** and the **compare** is your branch by selecting from the drop down list.
- Click `Create Pull Request`, you can Leave a Comment, and then Choose a Reviewer on the right pane on the page
- Finally click `Create Pull Request` to create the pull request

**THE NEXT STAGES ARE IMPROVEMENTS TO BE MADE AND YOU SHOULD ONLY PROCEED BELOW IF YOUR PULL REQUEST HAS BEEN REVIEWED**

### Adding Queue Service
In the `ReloadlyService.php` file, you will modify the buyGiftCard to be asynchronous. Instead of returning a Success or Error based on response from Reloadly, you will dispatch a job to run the gift card purchase and then return an intermediate state in your response to suggest Pending.
- Create a job using `php artisan make:job AsyncReloadlyBuyGiftCardJob`. This will create a file called **AsyncReloadlyBuyGiftCardJob** in `app/Jobs` folder. 
- Open the job file you just created and edit the **__construct** function. You will edit the top of class such that it looks similar to below. You can add as many parameters as you want depending on what information you want to pass into the Job to use later.
```php
class AsyncReloadlyBuyGiftCardJob implements ShouldQueue {  
	use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

	private $transaction_id; // Add variable to store variable in class from construct to use in handle function. You can add as many
	
    /**
     * Create a new job instance.
     *
     * @return void
     */
   
	public function __construct($transaction_id) { // Pass transaction id to the job to save
		$this->transaction_id = $transaction_id; // Save in the class private variable
	}
}
```
- In the **handle** function, you will add changes to call the **ReloadlyService** API requests. But you will need to change them in the `ReloadlyService.php` class from private to public to make them accessible
```php
public function handle() {
	$transaction = Transaction::find($this->transaction_id);
	//... Check if $transaction is not empty first before proceeding to call ReloadlyService functions that you called in ReloadlyService::buyGiftCard() function.
}
```
-  In the `ReloadlyService.php` **buyGiftCard** function, edit out the calls to call the private functions to call Reloadly functions to make the order since they are now in the job. Replace with 
```php
dispatch(new AsyncReloadlyBuyGiftCardJob($transaction)); // To dispatch the job onto the queue to call later
//... Continue code here to return the pending response
```
This should make your asynchronoous. 

**Bonus** In your Job, you would typically make a call to the callback_url of the user after the success, There is a callback_url column in the table, so you can get that information and pass it along with other values to save using the transaction model. In your job, making a callback is simply calling Guzzle post method with the body response you want to send back. A good thing to note is that, it might be better to use a new job you can dispatch to send the callback, since callbacks to slow users can result in your system having to wait for them to respond.

### Handling Callbacks
To handle callbacks from clients, all you have to do is provide a route in `routes/api.php`. Add a post route to get the callback and provide a function in the **ReloadlyController** to handle the callback.
**routes/api.php**
```php
Route::post('/reloadly-callback', 'ReloadlyController@handleCallback')->name('post.reloadly-callback');
```

**ReloadlyController.php**
```php
public function handleCallback(Request $request) {
	// Handle logging here and any additional checks can be done. Usually you can validate data based on sample callback payloads the API provider gives you.
	ReloadlyService::processCallback($request->all());
	return "OK"; // Most common thing to do is return with OK which will have a HTTP Status 200
}
```

**ReloadlyService.php**
```php
public static function processCallback($data) {
	// Log callback or process data in callback. You can use it to update the transaction model with new data such as status and reloadly transaction ID
}
```