
# Token introspect

----
  Endpoint to introspect the access_token

## Api

 `http://host:port`  

## Endpoint

 `/oauth2/introspect`

## Method

  `POST`

## Headers

Name		  | Type	         	| Value
------------- | ------------------- | -------------
Content-Type  | string 				| application/json


## BODY

```json
{
  "token": "eyJhbGIkpXVCJ9.eyJjbGllbV7ov_-geAx2bFfc"
}
```

## Parameter description

Name		  | Type	| Required  | Description
------------- |:------------------- |:---------------------:| ------------
token | string | true | access_token previously generated using credentials.


## Success Response

```json
{
    "client_id": "OaLHwzdWs1bEcSs8P.app.com",
    "iat": 1569187825,
    "exp": 1569187885,
    "active": true,
    "remaining_time": 43
}
```

## Response description

Name		  | Type	 | Description
:------------- | ------------------- |:---------------------
client_id |	string	|	client_id used in token generation
iat |	string	| Integer timestamp, measured in the number of seconds since January 1 1970 UTC, indicating when this token was originally issued, as defined in JWT
exp |	string	|	Integer timestamp, measured in the number of seconds since January 1 1970 UTC, indicating when this token will expire, as defined in JWT
remaining_time |	string	|	remaining time before token expire

> Note: According to [specification](https://tools.ietf.org/html/rfc7662), just **active** value must be used to determinate token validation.
