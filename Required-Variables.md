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