
# Token generation

----
  access_token generation

## Api

 `http://host:port`  

## Endpoint

 `/oauth2/token`

## Method

  `POST`

## Headers

Name		  | Type	         	| Value
------------- | ------------------- | -------------
Content-Type  | string 				| application/json


## BODY

```json
{
    "client_id": "OaLHnGgt4DyGivoikCzwzdWs1bEcSs8P.app.com",
    "client_secret": "HZW8BnvUWSzE5YWQt8qHptKXbBvapUjW"
}
```

## Parameter description

Name		  | Type	| Required  | Description
------------- |:------------------- |:---------------------:| ------------
client_id | string | true | Server or application identifier. 
client_secret | string | true | secret related to **client_id** 


## Success Response

```json
{
    "access_token": "eyJhbGIkpXVCJ9.eyJjbGllbV7ov_-geAx2bFfc",
    "token_type": "bearer",
    "expires_in": "60s"
}
```

## Response description

Name		  | TYpe	 | Description
------------- | ------------------- |:---------------------:| ------------
access_token |	string	|	token to be used in oauth2 flow 
token_type |	string	|	toke type
expires_in |	string	|	The lifetime of the access token. [s] mean seconds, [m] minutes, etc

> Note: According to [specification](https://tools.ietf.org/html/rfc6749), this value is temporary. If expires , use credentials to get a new access_token.
