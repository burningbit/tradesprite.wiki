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

> `Note: These are sample creds, trying to login with these creds is waste of time.`
