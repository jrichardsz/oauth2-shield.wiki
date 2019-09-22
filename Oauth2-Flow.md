# Oauth2 Flow

In order to use this application to get credentials and tokens, the following steps are required:

# 1 - Get Credentials

In this step, you must enter the application name that will need a token to perform requests to protected resources.

Follow this [guide](https://github.com/jrichardsz/oauth2-shield/wiki/Endpoint-:-Credentials-Generation) using postman, soapui, curl or another http client.

**Result:** A valid client_id and client_secret

# 2 - Get Token

In this step, you must use the previously generated credentials(client_id and client_secret)

Follow this [guide](https://github.com/jrichardsz/oauth2-shield/wiki/Endpoint-:-Token-Generation) using postman, soapui, curl or another http client.

**Result:** A valid access_token

# 3 - Token Introspection or Validation

In this step, someone (kong, api gateway, etc) needs to determine if **access_token** is valid. 

Follow this [guide](https://github.com/jrichardsz/oauth2-shield/wiki/Endpoint-:-Token-Introspect) using postman, soapui, curl or another http client.

**Result:** Metadata to determine **access_token** validation.