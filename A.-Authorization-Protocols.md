# Authorization Protocols

Every secure API requires some form of authorization to allow access to the API. Most APIs use tokens that are either derived by calling a Get Token API or the keus are assigned to be used. Calling a secure API endpoint without the correct key or authorization protocl will result in a 401 Unauthorized HTTP Response.

## Basic 
Basic auth is probably the simplest model of Authentication for APIs. To authenticate using basic auth, you should send a set of usernames & password to the API. To send the username & password, you should add the `Authorization` header to your request. The `Authorization` header must start with `Basic` , followed by a Base64 of `username:password`. 

For example, if you are given the username and password as "bobo" and "kala" respectively  then you have to get the Base64 version of bobo:kala (using the username:password format). You can use [Base64 Encode](https://www.base64encode.org/) to generate the Base64 encoded text or in PHP Laravel you can use the following line `$key = base64_encode("bobo:kala");`
* The Base64 of **bobo:kala** would be **Ym9ibzprYWxh**
* Add the Authorization: **Basic Ym9ibzprYWxh** header to the request.

Other times, the key will be given in Base64 encoded form and will not need to encode again. You can recognize if it is encoded if there is no ==*:*== colon in the tring given.

The header field might look like the following:
```shell
Authorization: Basic Ym9ibzprYWxh
```

Make sure Basic authorizations are used over HTTPS protocol since they are not very safe. When the header is intercepted, the username and password can be retrieved by using a Base64 Decoder.

## Bearer
Bearer Authentication, also known as token authentication, is a two-step process. In this model, you, the user of an API, must first acquire a token and then use the token to authenticate & authorize requests.

**The authentication servers, sometimes part of the API you want to use, are in charge of issuing a token for you.** To get a token, you need to authenticate yourself first. Based on the authentication server, you may need to provide your username & password or any other form of Authentication. Once you got the token, a cryptic string, you can pass the token to the API. **The issued tokens are short-lived and expire at some point.**

The most common endpoint for getting the token is `/oauth/token`. A common JSON body to send in the request is:

**Request**
```json
{
    "client_id": "95fde7f3-0c90",
    "client_secret": "gfxizX9zelW2k83n",
    "grant_type": "password",
    "username": "test@example.com",
    "password": "password"
}
```


**Response**
```json
{
    "token_type": "Bearer",
    "expires_in": 31536000,
    "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJ",
    "refresh_token": "def50200aca2eb5666b"
}
```


To pass your token to the API, you should include it as an HTTP header called `Auhtorization`. The value of this field should be in the form of `Bearer {YOUR_TOKEN}`. Unlike Basic Auth, you don’t need to encode the token itself because it’s already encoded for you by the authentication server. The header field might look like the following:
```shell
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJ
```

## Header API Key
Authentication using API keys is very similar to Bearer Authentication, with only one difference, the way you acquire the API key itself. Unlike tokens, API keys do not have an expiry date. Moreover, **API vendors generate an API key for you.**

Most APIs accept API keys via HTTP request headers. However, there is no common header field to send the API key. Please consult your API vendor (or the online documentation) to find the correct HTTP header Key. An example is if Client A tells you the API header key is `X-API-KEY` and the token is `eyJ0eXAiOiJKV1QiLCJhbGciOiJ`, then the header field might look like the following:
```shell
X-API-KEY: eyJ0eXAiOiJKV1QiLCJhbGciOiJ
```

## JWT
**JWT stands for JSON Web Tokens**. Similar to Bearer Tokens, authentication servers issue JWT tokens upon successful logins by users. JWT tokens are retrieved using a password and username against a particular endpoint just like with Bearer Authorization. 

When you want to send a request to an API, you should include the JWT token, usually in the Authorization header using the Bearer prefix. The header field might look like the following:
```shell
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJ
```

## Digest
Digest is one of the most complicated methods of authorization and typically they are used with services that require the highest form of security. Companies like VISA and other top financial instituitions employ the use of Digest. Digest authentication follows a similar flow. An API key and secret is given to the user and is required to be passed on each request using steps similar to below.

You must include Date, Digest, and Authorization headers. Now let’s take a look at how each of these components is constructed:

**Date**
The time you submit your request. This must conform to the **W3C’s date header format.** The full header must look something like:
```shell
Date: Thu, 25 Aug 2016 22:37:14 GMT
```

**Digest**
To form the digest, take your request body and run it through SHA256. The Digest is omitted for **GET** requests since they lack body. Then take this value and get its base64 value. The full header must look something like:
```shell
Digest: SHA-256=gUsPgGzkEGk1T7ieLCO4sMimZaDzh9our5oy/qvkQKs=
```

**Authorization**
The first step is to construct what is known as the `(request-target)`. This is formed using the **lowercased HTTP method used for this endpoint** as well as the request path and any accompanying query parameters. For instance, `post /profiles`. If you include any query parameters, this would look like `post /profiles?foo=bar`

The second step is to construct a signature string based on the following template using all of the components you have already determined:
```shell
(request-target): post /profiles
date: Thu, 25 Aug 2016 22:37:14 GMT
digest: SHA-256=gUsPgGzkEGk1T7ieLCO4sMimZaDzh9our5oy/qvkQKs=
```

Then calculate the HMAC-SHA256 value using the given **API secret as the key and then get the base64**. (Note: You must use the literal character bytes of your API secret. It is not a hex-encoded byte string). The final step is to take everything and compose the authorization header and pass three headers in all:
```shell
Authorization: Signature keyId="API key",algorithm="hmac-sha256",headers="(request-target) date digest",signature="API signature"
Date: Thu, 25 Aug 2016 22:37:14 GMT
Digest: SHA-256=gUsPgGzkEGk1T7ieLCO4sMimZaDzh9our5oy/qvkQKs=
```
