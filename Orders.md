# Orders APIs

## Create & Modify Order

#### Create Order URL
> `POST {{host}}/api/v1/orders`

#### Modify Order URL
> `PUT {{host}}/api/v1/orders`

> `Note`: Request & Response payload is same for Create & Modify order
 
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