# Option 1:  Quickly launch  with Docker compose

[coming soon](#)

# Option 2:  Run public image

If your database is **10.11.12.13** and the desired port for app is **8081**, execute this:

```
docker run -d \
--name oauth2-shield \
-p 8081:8080 \
-e "token_secret=meowmeowmeow" \
-e "token_life=60s" \
-e "database_host=10.11.12.13" \
-e "database_user=root" \
-e "database_password=woofwoofwoof" \
-e "database_port=3306" \
-e "database_name=shield" \
-e "auth_realm=quackquackquack" \
-e "auth_user=jon" \
-e "auth_password=moomoomoomoo" \
-e TZ=America/Lima \
-i -t jrichardsz/oauth2-shield
```

> note the use of a public docker image: **jrichardsz/oauth2-shield** 

---

# Option 3: Build and run your own image

Just clone the repository and execute:

```sh
docker build --rm -t oauth2-shield .
```

## Database startup

```sh
docker run -d -p 3306:3306 --name mysql -e MYSQL_ROOT_PASSWORD=woofwoofwoof mysql:5.7 --character-set-server=utf8 --collation-server=utf8_general_ci
```
Execute sql script : /ddl.sql using some mysql [IDE](https://dbeaver.io) or client.

## Run you local image

```
docker run -d \
--name oauth2-shield \
-p 8081:8080 \
-e "token_secret=meowmeowmeow" \
-e "token_life=60s" \
-e "database_host=10.11.12.13" \
-e "database_user=root" \
-e "database_password=woofwoofwoof" \
-e "database_port=3306" \
-e "database_name=shield" \
-e "auth_realm=quackquackquack" \
-e "auth_user=jon" \
-e "auth_password=moomoomoomoo" \
-e TZ=America/Lima \
-i -t oauth2-shield
```
