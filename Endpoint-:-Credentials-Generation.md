
# Credentials generation

----
  Client id and client secret generation

## API

 `http://host:port`  

## ENDPOINT

 `/oauth2/credentials`

## Method

  `POST`

## Cabeceras de la Petición

Nombre		  | Tipo	         	| Valor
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

Name		  | TYpe	 | Description
------------- | ------------------- |:---------------------:| ------------
client_id |	string	|	client_id to exchange for the token 
client_secret |	string	|	secret related to **client_id**

> Note: Save this values, because you will need to create a new ones if lost them.
