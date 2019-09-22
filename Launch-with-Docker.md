# Build

```sh
docker build --rm -t oauth2-shield .
```

# Run 

If your database is **192.168.1.101** and the desired port **8081**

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