# API Headers and SSL
## Content-type, Accept, Custom key headers
For APIs, two headers are particularly important and can be determining factors in whether your request goes through or not: they are the Content-Type and Accept headers.
### Content-Type Header
This header is used to identify the nature of the body sent in the request. Common values for this header include 
* **application/json, application/ld+json** for JSON request body
* **application/xml** for XML request body
* **application/x-www-form-urlencoded** for form type request body. Commonly used for web pages with forms
* **multipart/form-data** for file upload
The header looks like this:
```shell
Content-Type: application/json
```

### Accept Header
The accept header tells the server what kind of data to respond with. When omitted, responses will by default come as HTML pages. The common value to pass for this header is **applicaion/json** to receive JSON content
```shell
Accept: application/json
```

### Other Headers
Sometimes, the client will request additional headers be passed to ensure a successful request. The key will be given and the value to pass as well. Assuming the key to pass is X-PHONE and the value is a phone number like 2335038585, then the header will look like:
```shell
X-PHONE: 233503695535
```

## SSL with PEM file and password using Guzzle
Some requests will have an additional layer of encryption that would require a certificate, key (optional) and password (optional) be used. The password can be ommitted if not provided. SSL happens over HTTPS protocol and encrypts all requests between both parties. Without the correct certificate, the request sent will not make sense to the receiver and the response will also not make sense to the sender. Certificates are short lived and have to be regenerated after the expirty which can be retrieved from the SSL certificate. An example using Guzzle is below:

```php
 $httpClient = new \GuzzleHttp\Client\Client();
 $requestBody = [];
 $httpResponse = $httpClient->post(
	 			 "https://example.com/profiles",
							[
								'body' => $requestBody,
								'headers' => ["Content-Type" => "application/json"],
								'verify' => false,
								'cert' => [base_path("certificate.pem"),"password"],
								'ssl_key' => null
							]);
```


The cert parameter takes a two element array where the first element is the full path to the ssl certificate and the second element is the password. If the ssl_key is provided, then it is also the full path to the ssl key