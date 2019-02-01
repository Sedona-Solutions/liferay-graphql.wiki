# Authentication

This module uses the JAX-RS Liferay extension and thus, it uses the OAuth2 modules to manage the authentication/authorization layer.

It is important to configure the endpoint:
1. Go to the `OAuth2 Administration` in the `Control Panel`
2. Create a new OAuth2 application
3. Give it the name you want
4. After validating the creation of the application, it should get a generated client and secret ids.
5. Edit the created application
6. Ensure that in the `Allowed Authorization Types` section, the option `Client Credentials` is checked
7. In the `Scopes` tab, in the `GraphQL.Rest` section, check the options `make HTTP GET requests` and `make HTTP POST requests`.

To retrieve an access token, you can execute the following HTTP request on Liferay server:
**POST /o/oauth2/token**
* Headers:
  - Content-Type: application/x-www-form-urlencoded
  - Accept: application/json
  - Authorization: Basic <*Base64("client id":"secret")*>
* Body:
  - grant_type=client_credentials

Example response:

```json
{
    "access_token": "76521931259bf7251be0dc7535c0639db12e9e5bbedbfbd19e85dbf7159d10",
    "token_type": "Bearer",
    "expires_in": 600,
    "scope": "GET POST"
}
```

With this response, you will have access to the different endpoints described above. You will need to add the following header: `Authorization: Bearer <access token>`.
