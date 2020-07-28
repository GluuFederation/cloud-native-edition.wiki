There needs to be a way to test almost all - if not all - scenarios that are possible with Cloud Native Gluu Server. Described below are all Gluu Server services, all possible scenarios for each, test paths and their expected or non-expected results.

## OXAUTH 
- Responsible for authentication.

#### Expected results
- Successful authentication returns an access token
- Steps:
  - Request access token from authorization server 
  - Authenticate the request with client credentials

#### Posible points of failure:
 - Wrong username
 - wrong password
 - Using an invalid session id e.g `Failed to get session by id: e702fa38-c8f9-452e-873a-54542135b40b`

### Test paths:
 - Coming up...

## OXTRUST API
- Offers REST APIs for the `oxtrust` admin GUI
- Has 2 modes. `Test Mode` and `UMA Mode`

### Test Mode
#### Expected Results.
- Make a request to one of the 'oxtrust' API endpoint using an `access token` from a valid authentication.
 
```
   curl -k -H 'Authorization: Bearer 0d14102c-70e5-485c-8b64-e56f1ecfcf3e' \
    https://demoexample.gluu.org/identity/restv1/api/v1/groups

```
- And the response should be
```
   [
    {
        "status": "ACTIVE",
        "displayName": "Gluu Manager Group",
        "description": "This group is for administrative purpose, with full acces to users",
        "members": [
            "inum=04f0d0e9-a609-4a0a-9580-ebd981a49a61,ou=people,o=gluu"
        ],
        "inum": "60B7",
        "owner": null,
        "organization": null,
        "iname": null
    }
   ]
```

#### Steps
- Enable Test Mode feature in oxtrust UI by:
  - Enable `oxtrust_api_access_policy` by navigating to `Configuration` > `Other Custom Scripts` under the TAB `UMA RPT Policies`
  - Set `oxTrustApiTestMode` to `true`  by navigating to `Configuration` > `oxTrust Configuration` TAB set form field name `oxTrustApiTestMode` to `true`

- Obtain Test mode client credentials from `gluu` ConfigMap and Secret objects.

  - `api_test_client_id`
```
➜  Gluu Federation~: kubectl -n default get cm gluu -o yaml | grep api_test_client_id

  api_test_client_id: 0008-b30eee0f-b83e-40b0-bf43-899429f80889 

```
  - `api_test_client_secret`

```
➜  Gluu Federation~: kubectl get secret -o yaml | grep api_test_client_secret

    api_test_client_secret: b2JHMVNGOWNRVFpQM2xVb0NRYWRYZ3ZT
          f:api_test_client_secret: {}
```

- Use the credentials to authenticate and get a token from Gluu server
```
curl -k -u '0008-b30eee0f-b83e-40b0-bf43-899429f80889:b2JHMVNGOWNRVFpQM2xVb0NRYWRYZ3ZT' \
    https://demoexample.gluu.org/oxauth/restv1/token \
    -d grant_type=client_credentials

```
  - If the request is valid the response should be,

```
{
    "access_token": "0d14102c-70e5-485c-8b64-e56f1ecfcf3e",
    "token_type": "bearer",
    "expires_in": 299
}

```

#### Possible points of failure

- Using invalid URL
  - response: 404
- Using invalid `api_test_client_id` 
- Using invalid `api_test_client_secret`
- Error message when these are encountered
```
    {
    "error_description": "Client authentication failed (e.g. unknown client, no client authentication included, or unsupported authentication method). The authorization server MAY return an HTTP 401 (Unauthorized) status code to indicate which HTTP authentication schemes are supported. If the client attempted to authenticate via the Authorization request header field, the authorization server MUST respond with an HTTP 401 (Unauthorized) status code, and include the WWW-Authenticate response header field matching the authentication scheme used by the client.",
    "error": "invalid_client"
}
``` 
- If the client attempted to authenticate via the Authorization request header field.  
  - response: the authorization server MUST respond with an HTTP 401 

#### Test Paths
- Coming up...

#### References.
- [Oxtrust API guide](https://gluu.org/docs/oxtrust-api/4.1/)