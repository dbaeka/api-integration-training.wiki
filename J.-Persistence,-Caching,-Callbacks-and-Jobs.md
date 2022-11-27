# Persistence, Caching, Callbacks and Jobs
## Database storage
Databases store data permanently and are useful when you need to track information that you want to be able to use later in other places in you application. Common database flavors include MySQL, PostgreSQL and Oracle SQL. Laravel uses an Object Relational Model (ORM) to abstract the underlying database, so you do not have to worry about the different query syntaxes. Laravel does this using models. Every model is typically connected to a table in the database. The arrow key (->) allows you to access the column from the requested model. You can imagine each model as a row in a Relational Database. 

When integrating an API, you might need information from the database before you can pass the info to the API request through Guzzle. At times, you might need to save the information from a response after Guzzle returns the response.

## Redis caching
Caching is more of a temporary store of information. Redis is one common way to cache information. Caching allows you to not repeat actions in a broad sense. The key question for determining whether to cache is:
**Is the data changing every time I call the API?**

Redis is one good choice for caching because it uses the memory and not the hard disk for storage, which ensures very fast access times. Example situations to cache responses include:
**Getting an access token with an expiry**: On the first API call, you can save this data in Redis with an expiry time, and subsequently, check if the data exists in the Redis store. If it does, return this token, else call the API and save the information.

**Getting a list of countries or products**: Responses such as this hardly change, so you can save this in a Redis store for quick access later.

**Common Redis Functions for Caching**
- `Redis::set($key, $value)`: To store value
- `Redis::get($key)`; To retrieve value
- `Redis::expire($key, $time_in_seconds)`; Delete key after number of defined seconds
- `Redis::del($key)`: Delete key with value

**Template for Caching**
```php

use Illuminate\Support\Facades\Redis;

public static function getInfo() {
	try {
		$saved_value = Redis::get('saved-info'); // Get the saved info
		if (!empty($saved_value)) { // If the info is there return it
			return $saved_value;
		} else { // Call API and save the value in Redis for the future
			$uri = "https://example.com";
			$body = [];
			$httpClient = Client();
			$response = $httpClient->post($uri, [
				'json' => $body,
			]);
			$json_response = json_decode($response, true);
			if (!empty($json_response)) {
				// Store value in Redis before return
				Redis::set('saved-info', $json_response['value']);
				// If you want to expire the info after x seconds then use Redis::expire('saved-info', x);
				return $json_response['value'];
			}
		}
	} catch(\Exception $exception) {
		// Handle error info here
	}
 }
```

**Note** that Redis saves information as strings or numbers, so to save arrays, you have to `json_encode` to a string before saving with Redis. Likewise, when you retrieve the value from Redis, it returns a JSON string if an array was saved, so you have to `json_decode` to get it into PHP array form for use.
## Redis key control
Redis can also be used as a form of feature control. This means you can use Redis to supplement your if-else logic when you want to use the test value later on in the function. An example of this situation is when you want to prevent a particular phone number from getting an SMS more than once. You can add expiry to the Redis key to control how often to prevent this.

To use this, save a key with a value of 1 or true and then use that value to check on the next call of the function whether to run or not. This is similar to caching but here you do not return the cached response.

**Template for Redis Control**
```php

use Illuminate\Support\Facades\Redis;

public static function getInfo() {
	try {
		$already_done = Redis::get('tracking-key'); // Get the key if it exists
		if (!empty($saved_value)) { // Key has been set before so skip to avoid recalling API
			return;
		} else { // Call API and save the value in Redis for the future
			$uri = "https://example.com";
			$body = [];
			$httpClient = Client();
			Redis::set('tracking-key', true);
			// If you want to expire the key after x seconds then use Redis::expire('tracking-key', x);

			$response = $httpClient->post($uri, [
				'json' => $body,
			]);
			$json_response = json_decode($response, true);
			if (!empty($json_response)) {
				return $json_response['value'];
			}
		}
	} catch(\Exception $exception) {
		// Handle error info here
	}
 }
```

## Callbacks
Some APIs are asynchronous and will return an intermediate state when called first. The final response is usually returned through a callback to your system with a body. Callbacks are usually POST requests from the returning server. To receive a callback, you must have a route available to receive the callback. In Laravel, you can define a route and a controller action to handle callbacks. To test callbacks while integrating, sites such as [Webhook.Site](https://webhook.site) can assist to understand the callback returned while testing. 

Most commonly, you will pass the callback URL in your initial API request, which allows you to change the callback at runtime. Other times, your provider will request you provide them callback URL to be set at their end or for you to set it in your API developer account settings.

## Jobs
Jobs are actions that can be queued or run synchronously. The prime use of jobs in API integrations is to leverage the asynchronous nature of jobs. By using Jobs you can pospone actions to run later, so that you can return early to your code without waiting so long to finish additional tasks. Tasks such as saving data, sending notifications etc are relegated to jobs to not hold up your code since some of them may make further API calls. Laravel allows you to create jobs using `php artisan make:job JobName`, and will create a Job Class in the app/Jobs directory in your application. The `function handle()` in the Job class allows you run the additional code. To call a Job in your API request code, use `dispatch(new JobName());`. You can also add delays using the `delay`. Read more on jobs through [Laravel Jobs](https://laravel.com/docs/8.x/queues)