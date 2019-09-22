
# Credentials generation

----
  Client id and client secret generation

## API

 `http://host:port`  

## ENDPOINT

 `/oauth2/credentials`

## Method

  `POST`

## HEADERS

Name		  | Type	         	| Value
------------- | ------------------- | -------------
Content-Type  | string 				| application/json
Authorization  | string 				| Basic am9uOmRvZQ==

> Note that **am9uOmRvZQ==** is an example. In your case you will need to generate it using base64. Fox example https://www.blitter.se/utils/basic-authentication-header-generator/

## BODY

```json
{
  "application_name": "starcraft-api"
}
```

## Parameter description

Name		  | Type	| Required  | Description
------------- |:------------------- |:---------------------:| ------------
application_name | string | true | Server or application identifier that will use the credentials. 


## Success Response

```json
{
    "client_id": "OaLHnGgt4DyGivoikCzwzdWs1bEcSs8P.app.com",
    "client_secret": "HZW8BnvUWSzE5YWQt8qHptKXbBvapUjW"
}
```

## Response description

Name		  | Type	 | Description
:------------- | ------------------- |:---------------------
client_id |	string	|	client_id to exchange for the token 
client_secret |	string	|	secret related to **client_id**

> Note 1: Save this values, because you will need to create a new ones if lost them.

> Note 2: As [spec](https://tools.ietf.org/html/rfc6749#section-4.4.3) says, **refresh token** must not be returned for clients. To get a new token simply initiate another Client Credentials Grant flow to the /oauth/token endpoint. There is no user interaction involved, so your application can do this at any time. [Source](https://community.auth0.com/t/how-to-get-refresh-token-with-client-credentials/7028)
