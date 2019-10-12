If you need to improve or fix this application, please follow the next steps in order to not break the stable release.

- In order to automated unit testing of all http endpoints, you must start the app before.
- After that, this 3 variables (previously used in the startup) are required:

```
export auth_user=jon
export auth_password=moomoomoomoo
export PORT=8085
```

Finally just run:
```
npm run test
```

Result must be:
```
Endpoints
  /
    ✓ status
    ✓ content
  /oauth2/client
    ✓ client_id and client_secret (516ms)
  /oauth2/token
    ✓ access_token (231ms)
  /oauth2/introspect
    ✓ token must be active (225ms)
```

If any other log is showed, it will mean that your modifications are **wrong!!** and/or Pull request will be denied.