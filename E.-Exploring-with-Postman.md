# Exploring with Postman
## Local Variables, Environment Variables
Variables enable you to re-use values in your collections and requests. Local variables are only accessible within a collection. Meanwhile, environment variables are accessable all through your collections. If we need to modify a value, we need to do it in only one place. Thus, the variables help to minimise the chance of errors and increase efficiency.

In Postman, an environment consists of a key-value pair. It helps to identify each request separately. As we create environments, we can modify key-value pairs and that will produce varied responses from the same request.

The key in the key−value pair in the environment is known as the Environment variable. There can be multiple environments and each of them can also have multiple variables. However, we can work with a single environment at one time.

In short, an environment allows the execution of requests and collections in a varied data set. We can create environments for production, testing and development. Each of these environments will have different parameters like URL, password, and so on.

**Create Environment**
Follow the steps given below to create an environment in Postman

**Step 1** − Navigate to the **New menu** and then click on **Environment**.

**Step 2** − **MANAGE ENVIRONMENTS** pop-up gets opened. We have to enter the Environment name. Then, add a variable name and value.

**Step 3** − The new Environment gets reflected as one of the items in the No Environment dropdown.

**Step 4** − Select the environment and enter **{{*variableName*}}** in the address bar. To utilise an Environment variable in a request, we have to enclose it with double curly braces *({Environment variable name}}*.

**Step 5** − Then, click on **Send**. This variable can be used instead of the actual URL. We have received the Response code 200 0K (meaning the request is successful).

Environment Variables Scope
The scope of an Environment variable is within the environment for which it is created. This means it has a local scope confined to that environment. If we select another environment, and try to access the same Environment variable, we shall get an error.

## Pre-request script
Pre-request scripts allow you to run JavaScripts scripts before the request is made. One key advantage is to perform actions like encryptions and inserting them as variables in the request headers or body before being sent. Two example scripts are below for simply encrypting a request body and another for calculating the digest authorization headers before the request.
**Digest Script**
```javascript
function computeHttpSignature(config, headerHash) {
  var template = 'keyid="${keyId}",algorithm="${algorithm}",headers="${headers}",signature="${signature}"',
   sig = template;

  // compute sig here
  var signingBase = '';
  config.headers.forEach(function(h){
    if (signingBase !== '') { signingBase += '\n'; }
    signingBase += h.toLowerCase() + ": " + headerHash[h];
  });


  var hashf = (function() {
      switch (config.algorithm) {
        case 'HmacSHA1': return CryptoJS.HmacSHA1;
        case 'HmacSHA256': return CryptoJS.HmacSHA256;
        case 'HmacSHA512': return CryptoJS.HmacSHA512;
        default : return null;
      }
    }());

  var key = CryptoJS.enc.Base64.parse(config.secretkey);
  var hash = hashf(signingBase, key);
  
  var signatureOptions = {
        keyId : config.keyId,
        algorithm: config.algorithm,
        headers: config.headers,
        signature : CryptoJS.enc.Base64.stringify(hash)
      };

  // build sig string here
  Object.keys(signatureOptions).forEach(function(key) {
    var pattern = "${" + key + "}",
        value = (typeof signatureOptions[key] != 'string') ? signatureOptions[key].join(' ') : signatureOptions[key];
    sig = sig.replace(pattern, value);
  });

  return sig;
}


var curDate = new Date().toGMTString();
var targetUrl = request.url.trim(); 
var matches = targetUrl.match(/^https?\:\/\/([^\/?#]+)(?:[\/?#]|$)/i);
var hostname = matches && matches[1];
targetUrl = targetUrl.replace(new RegExp('^https?://[^/]+/'),'/'); // strip hostname
var method = request.method.toLowerCase();
var sha256digest = CryptoJS.SHA256(request.data);
var base64sha256 = CryptoJS.enc.Base64.stringify(sha256digest);
var computedDigest = 'SHA-256=' + base64sha256;
var merchant_id = environment["mid"]

var headerHash = {
     host: hostname,
     date : curDate,
     digest : computedDigest,
     '(request-target)' : method + ' ' + targetUrl,
     'v-c-merchant-id': merchant_id
     };

var headers = method == 'get' ? ['host','date','(request-target)','v-c-merchant-id'] : ['host','date','(request-target)','digest','v-c-merchant-id']

var config = {
      algorithm : 'HmacSHA256',
      keyId : environment['key-id'],
      secretkey : environment['shared-secret'],
      headers : headers
    };

var sig = computeHttpSignature(config, headerHash);

postman.setEnvironmentVariable('sig', sig);
postman.setEnvironmentVariable('computed-digest', computedDigest);
postman.setEnvironmentVariable('host', hostname);
postman.setEnvironmentVariable("current-date", curDate);
postman.setEnvironmentVariable("target-url", targetUrl);
```

The above sets the signature **sig**, digest **computed-digest**, host **host**, date **current-date**, target url **target-url** for use in headers. Companies like VISA use the above authorization method.


**Encrypt Payload Script**
```javascript
var key = environment['key'];
var iv = environment['iv'];
function encrypt(data, key, iv) {
  var key = CryptoJS.enc.Utf8.parse(key);
  var iv = CryptoJS.enc.Utf8.parse(iv);
	
  var result = CryptoJS.AES.encrypt(data, key, {
    iv: iv,
    mode: CryptoJS.mode.CBC
  });

  return result.toString();
}

data = {
    "amount": "1",
    "reference": "ABCD1234",
    "city": "Accra",
    "country": "GH",
    "firstName": "Delmwin",
    "lastName": "Baeka",
}

var encrypted = encrypt(JSON.stringify(data), key, iv);
pm.globals.set("ciphertext", encrypted);
```

This sets the encrypted data as **ciphertext**
## Testing Client API and Understanding Flow
Anytime, you get the API documentation, understand if a Postman collection is available from the client. If one is readily available, import the collection and test that all API calls work with test credentials given to you. If there is no collection, implement every API call in the documentation to verify the type of request payload that is accepted and the responses to expect. Save this responses by using the **Save as Example** action after each request you make in Postman. This helps when you have limited times to call the API due to funds or some other reason. 

Doing this is important because it allows you to understand the interpendence between all API calls and to develop a workflow that works. 