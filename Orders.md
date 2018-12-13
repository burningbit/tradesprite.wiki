# Orders APIs

## Create & Modify Order

#### Create Order URL
> `POST {{host}}/api/v1/orders`

#### Modify Order URL
> `PUT {{host}}/api/v1/orders`

`Note: Request & Response payload is same for Create & Modify order`
 
##### Request Header
`X-Authorization-Token`: `{{AUTH_TOKEN}}`

##### Request
```json
 {
    "client_id": "LALIT01",
    "disclosed_quantity": 0,
    "exchange":	"BTC",
    "instrument_token":	3304,
    "market_protection_percentage":	5,
    "order_side": "BUY",
    "order_type": "LIMIT",
    "price": 0.03125,
    "product":	"CNC",
    "quantity":	1,
    "source": "web",
    "trigger_price": 0,
    "user_order_id": 1234,
    "validity":	"DAY"
}
```

##### Order Types
|  Order Type | Description                                                                                                                                                                             | Misc                                          |
|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|
| MARKET      | A market order is an order to buy or  sell a security immediately                                                                                                                       | -                                             |
| LIMIT       | A limit order is an order placed with a brokerage to execute a buy or sell transaction at a set number of shares and at a specified limit price or better.                              | `price` field should be > 0                   |
| SL          | A stop-loss order (also called a stop order or stop market order) is an order whereby the investor instructs the broker to automatically sell the stock if it drops to a certain price. | `price` & `trigger_price` field should be > 0 |

##### Response
```json
{
    "status": "success",
    "message": "Order placed successfully with order id 14356",
    "data": {
        "oms_order_id": 14356
    }
}
```


## Cancel Order

##### Request
> `DELETE {{host}}/api/v1/orders/{OMS_ORDER_ID}?client_id={CLIENT_ID}`

##### Request Header
`X-Authorization-Token`: `{{AUTH_TOKEN}}`

##### Response
```json
{
    "status": "success",
    "message": "Order cancelled successfully.",
    "data": {
        "oms_order_id": {OMS_ORDER_ID}
    }
}
```
#### Example Request:
> `DELETE {{host}}/api/v1/orders/14356?client_id=LALIT01`

## Fetch Orders:
##### Request
> `GET {{host}}/api/v1/orders?client_id={CLIENT_ID}&type={TYPE}`

Available Types(Case Sensitive)

| Status    | Description                                                                    |
|-----------|--------------------------------------------------------------------------------|
| pending   | All orders which are currently waiting(`active`) to be processed and exist in Order Book |
| completed | All Orders which are `inactive`, such as `traded`, `cancelled` etc.                  |

##### Request Header
`X-Authorization-Token`: `{{AUTH_TOKEN}}`

##### Response
```json
{
    "status": "success",
    "message": "",
    "data": {
        "orders": [
            {
                "validity": "UNKNOWN_VALIDITY",
                "user_unique_order_id": 1234,
                "trigger_price": 0,
                "trading_symbol": "ADA-CGC",
                "trade_price": 0,
                "remaining_quantity": 1,
                "rejection_reason": "",
                "quantity": 1,
                "product": "NRML",
                "pro_cli": "CLIENT",
                "price": 0,
                "order_type": "MARKET",
                "order_status": "CANORDER",
                "order_side": "BUY",
                "order_entry_time": 1544007179491866000,
                "oms_order_id": 14027,
                "login_id": "LALIT01",
                "instrument_token": 1311,
                "filled_quantity": 0,
                "exchange_time": 1543997148482825000,
                "exchange_order_id": "100000000004798",
                "exchange": "BTC",
                "disclosed_quantity": 0,
                "client_id": "{CLIENT_ID}",
                "average_trade_price": 0
            }
        ]
    }
}
```
##### Example Request:
> `GET {{host}}/api/v1/orders?client_id=LALIT01&type=completed`
