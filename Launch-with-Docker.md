# Build

Just clone the repository and execute:

```sh
docker build --rm -t oauth2-shield .
```

# Database

Use any mysql (5.7) or try it with docker

```sh
docker run -d -p 3306:3306 --name mysql -e MYSQL_ROOT_PASSWORD=woofwoofwoof mysql:5.7 --character-set-server=utf8 --collation-server=utf8_general_ci
```

# Run 

If your database is **192.168.1.101** and the desired port for app is **8081**, execute this:

```
docker run -d \
--name oauth2-shield \
-p 8081:8080 \
-e "token_secret=meowmeowmeow" \
-e "token_life=60s" \
-e "database_host=192.168.1.101" \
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