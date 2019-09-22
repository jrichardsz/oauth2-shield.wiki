# Variables

| Variable        | description  |
|:------------- |:-----|
| token_secret      | alphanumeric string required to jwt token generation
| token_life      | string representation of token expiration time. Example: 10s, 50m, 1h,etc
| database_host      | mysql database host. Ip or domain
| database_user      | user to login into mysql database host.
| database_password      | password related to **database_user**.
| database_port      | mysql port. Most of the time is 3306
| database_name      | name of database.
| auth_realm      | alphanumeric string required to basic auth entropy.
| auth_user      | user to perform requests to **/oauth2/credentials** endpoint .
| auth_password      | password related to **auth_user**
| TZ      | Linux timezone. **IMPORTANT FOR DATES AND EXPIRATION TIME**. Example: 'America/Lima'

# Export variables in linux

```
export token_secret=meowmeowmeow
export token_life=60s

export database_host=localhost
export database_user=root
export database_password=woofwoofwoof
export database_port=3306
export database_name=shield

export auth_realm=quackquackquack
export auth_user=jon
export auth_password=moomoomoomoo

export TZ='America/Lima'
```