## Fetch Wallet Balances

##### URL

> `GET {{host}}/api/v1/funds?client_id=LALIT01`

##### Request Headers
`X-Authorization-Token`: `{{AUTH_TOKEN}}`

#####  Response

```json
{
    "status": "success",
    "message": "",
    "data": [
        {
            "withdrawal_allowed": true,
            "freeze_balance": 0,
            "denomination_name": "",
            "denomination": 100000000,
            "currency_name": "Cardano",
            "currency": "ADA",
            "client_id": "LALIT01",
            "brokerage_value": 1,
            "brokerage_type": 1,
            "balance": 800022903.26496,
            "address": "ADDRESS"
        },
        {
            "withdrawal_allowed": true,
            "freeze_balance": 0,
            "denomination_name": "",
            "denomination": 100000000,
            "currency_name": "Bitcoin Cash",
            "currency": "BCH",
            "client_id": "LALIT01",
            "brokerage_value": 1,
            "brokerage_type": 1,
            "balance": 150000,
            "address": "ADDRESS"
        },
        {
            "withdrawal_allowed": true,
            "freeze_balance": 0.09363,
            "denomination_name": "",
            "denomination": 100000000,
            "currency_name": "Bitcoin",
            "currency": "BTC",
            "client_id": "LALIT01",
            "brokerage_value": 1,
            "brokerage_type": 1,
            "balance": 31949.3564528,
            "address": "ADDRESS"
        },
        {
            "withdrawal_allowed": true,
            "freeze_balance": 0,
            "denomination_name": "",
            "denomination": 100000000,
            "currency_name": "Crowd Genie Token",
            "currency": "CGC",
            "client_id": "LALIT01",
            "brokerage_value": 1,
            "brokerage_type": 1,
            "balance": 905875767.4659319,
            "address": "ADDRESS"
        },
        {
            "withdrawal_allowed": true,
            "freeze_balance": 0,
            "denomination_name": "",
            "denomination": 100000000,
            "currency_name": "Dash",
            "currency": "DASH",
            "client_id": "LALIT01",
            "brokerage_value": 1,
            "brokerage_type": 1,
            "balance": 400001.06239997,
            "address": "ADDRESS"
        },
        {
            "withdrawal_allowed": true,
            "freeze_balance": 0,
            "denomination_name": "",
            "denomination": 100000000,
            "currency_name": "Eos",
            "currency": "EOS",
            "client_id": "LALIT01",
            "brokerage_value": 1,
            "brokerage_type": 1,
            "balance": 15000003.4957991,
            "address": "ADDRESS"
        },
        {
            "withdrawal_allowed": true,
            "freeze_balance": 6,
            "denomination_name": "",
            "denomination": 100000000,
            "currency_name": "Ethereum",
            "currency": "ETH",
            "client_id": "LALIT01",
            "brokerage_value": 1,
            "brokerage_type": 1,
            "balance": 298587.50362038,
            "address": "ADDRESS"
        },
        {
            "withdrawal_allowed": true,
            "freeze_balance": 0,
            "denomination_name": "",
            "denomination": 100000000,
            "currency_name": "ImmVRse",
            "currency": "IMVR",
            "client_id": "LALIT01",
            "brokerage_value": 0,
            "brokerage_type": 0,
            "balance": 0,
            "address": "ADDRESS"
        },
        {
            "withdrawal_allowed": true,
            "freeze_balance": 0,
            "denomination_name": "",
            "denomination": 100000000,
            "currency_name": "Neo",
            "currency": "NEO",
            "client_id": "LALIT01",
            "brokerage_value": 1,
            "brokerage_type": 1,
            "balance": 4000001.798,
            "address": "ADDRESS"
        },
        {
            "withdrawal_allowed": true,
            "freeze_balance": 6586.79,
            "denomination_name": "",
            "denomination": 100000000,
            "currency_name": "Tether",
            "currency": "USDT",
            "client_id": "LALIT01",
            "brokerage_value": 1,
            "brokerage_type": 1,
            "balance": 80089298.41211522,
            "address": "ADDRESS"
        },
        {
            "withdrawal_allowed": true,
            "freeze_balance": 0,
            "denomination_name": "",
            "denomination": 100000000,
            "currency_name": "Stellar",
            "currency": "XLM",
            "client_id": "LALIT01",
            "brokerage_value": 1,
            "brokerage_type": 1,
            "balance": 349999984.999,
            "address": "ADDRESS"
        },
        {
            "withdrawal_allowed": true,
            "freeze_balance": 0,
            "denomination_name": "",
            "denomination": 100000000,
            "currency_name": "Ripple",
            "currency": "XRP",
            "client_id": "LALIT01",
            "brokerage_value": 1,
            "brokerage_type": 1,
            "balance": 249999989.5,
            "address": "ADDRESS"
        }
    ]
}
```

##### URL

> `POST {{host}}/api/v1/wallet`

##### Request

```json
{
	"client_id": "LALIT01",
	"currency": "BTC"
}
```

##### Request Headers
`X-Authorization-Token`: `{{AUTH_TOKEN}}`

##### Response

```json
{
	"status": "success",
	"message": "Wallet address generated successfully",
	"data": {"public_address": "1234567890"}
}
```


## Fetch wallet withdrawal requests

##### URL

> `GET {{host}}/api/v1/wallet/withdrawal?client_id=LALIT01`


##### Request Headers
`X-Authorization-Token`: `{{AUTH_TOKEN}}`


##### Response

```json
{
	"status": "success",
	"message": "",
	"data": [
		{
			"wallet_withdrawal_status": "PENDING",
			"wallet_request_id": 3,
			"currency": "BTC",
			"credit_wallet_address": "1234567890",
			"client_id": "LALIT01",
			"amount": 10000000
		}
	]
}
```

## Single Wallet Details Fetch

##### URL

> `GET {{host}}/api/v1/wallet/details?client_id={CLIENT_ID}&currency={CURRENCY}`

##### Request Headers
`X-Authorization-Token`: `{{AUTH_TOKEN}}`

##### Response
```json
{
    "status": "success",
    "message": "",
    "data": {
        "wallet_balance": {
            "withdrawal_allowed": false,
            "freeze_balance": 0,
            "denomination_name": "",
            "denomination": 100000000,
            "currency_name": "{CURRENCY_NAME}",
            "currency": "{CURRENCY}",
            "client_id": "{CLIENT_ID}",
            "brokerage_value": 1,
            "brokerage_type": 1,
            "balance": 100099900,
            "address": "1234567890"
        },
        "currency": "{CURRENCY}",
        "client_id": "{CLIENT_ID}"
    }
}
```

##### Request Example:

> `GET {{host}}/api/v1/wallet/details?client_id=LALIT01&currency=ETH`
