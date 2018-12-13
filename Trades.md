# Trades API

## Fetch Trades
##### Request
`GET {{host}}/api/v1/trades?client_id={CLIENT_ID}&start_time={FROM}&end_time={TO}`

##### Parameters Definition:
| Param      | Type   | Description                                                              | Mandatory? |
|------------|--------|--------------------------------------------------------------------------|------------|
| client_id  | STRING | Client ID for which Trades needs to be fetched                           | Yes        |
| start_time | int64  | Trades where TRADE_TIME >= start_time : In nanoseconds unix epoch format | No         |
| end_time   | int64  | Trades where TRADE_TIME <= end_time : In nanoseconds unix epoch format   | No         |

##### Request Header
`X-Authorization-Token`: `{{AUTH_TOKEN}}`

##### Response
```json
{
    "status": "success",
    "message": "",
    "data": {
        "trades": [
            {
                "trigger_price": 0,
                "trading_symbol": "ETH-CGC",
                "trade_time": 1543310900403323000,
                "trade_quantity": 1,
                "trade_price": 4929,
                "trade_number": "100000000000000001",
                "remaining_quantity": 0,
                "product": "NRML",
                "pro_cli": "CLIENT",
                "order_type": "MARKET",
                "order_side": "SELL",
                "order_entry_time": 1543310900403188000,
                "oms_order_id": 13957,
                "login_id": "LALIT01",
                "instrument_token": 1304,
                "filled_quantity": 1,
                "exchange_order_id": "100000000002022",
                "exchange": "BTC",
                "client_id": "{CLIENT_ID}"
            }
        ]
    }
}
```

##### Example Request 1:
`GET {{host}}/api/v1/trades?client_id=LALIT01&start_time=1543310900403313000&end_time=1543310900403323000`

##### Example Request 2:
`GET {{host}}/api/v1/trades?client_id=LALIT01`