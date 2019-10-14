# Parameters Description

| Parameter        | Description  |
|:------------- |:-----|
| token_secret      | alphanumeric string required to jwt token generation
| token_life      | string representation of token expiration time. Example: 10s, 50m, 1h,etc
| database_host      | mysql database host. Ip or domain
| database_user      | user to login into mysql database host.
| database_password      | password related to **database_user**.
| database_port      | mysql port. Most of the time is 3306
| database_name      | name of database.
| database_connection_management      | database connection type: single or pool. Default: single
| database_connection_pool_limit      | The maximum number of database connections to create at once. Check [this](https://www.npmjs.com/package/mysql)
| auth_realm      | alphanumeric string required to basic auth entropy.
| auth_user      | user to perform requests to **/oauth2/credentials** endpoint .
| auth_password      | password related to **auth_user**
| TZ      | Linux timezone. **IMPORTANT FOR DATES AND EXPIRATION TIME**. Example: 'America/Lima'

--- 
# Quickly configuration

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
---
# Database connection pool configuration

```
export token_secret=meowmeowmeow
export token_life=60s

export database_host=localhost
export database_user=root
export database_password=woofwoofwoof
export database_port=3306
export database_name=shield
export database_connection_management=pool
export database_connection_pool_limit=50

export auth_realm=quackquackquack
export auth_user=jon
export auth_password=moomoomoomoo

export TZ='America/Lima'
```

> Adjust **database_connection_pool_limit** value according to your performance tests