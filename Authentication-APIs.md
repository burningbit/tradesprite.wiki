## Login/Acquire Auth token

##### URL

> `POST {{host}}/api/v1/login`

##### Request

```json
{
	"login_id": "LALIT",
	"password": "PASSWORD"
}
```

##### Response

```json
{
	"status": "success",
	"message": "Login successful.",
	"data": {
		"twofa_token": "",
		"twofa_enabled": False,
		"reset_password": false,
		"auth_token": "THE_AUTH_TOKEN"
	}
}
```

> `IF Two FA is Enabled for the account, A subsequend API Call to validate TwoFA code is required`:

## Validate TwoFA:

##### URL
> `POST {{host}}/api/v1/checktwofa`

##### Request
```json
{
	"login_id": "{CLIENT_ID}",
	"twofa_token": "{TWOFA_TOKEN}",
	"twofa_code": "{TWOFA_AUTH_CODE}"
}
```
` > Note: twofa_token is provided in the login api response & twofa_code is provided from the application which you have registered it with` 

##### Response
```json
{
    "status": "success",
    "message": "",
    "data": {
        "auth_token": "{AUTH_TOKEN}"
    }
}
```

