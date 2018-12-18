Welcome to the tradesprite-API wiki!
# Introduction

This is the websocket API for Tradesprite.

Every message sent to the server should have following format.

```json
{"a": "subscribe", "v": [[11, 1301], [11, 1311]], "m": "marketdata"}
```

Field | Description
----- | -----------
`a` | Action to be performed
`v` | Array of `[exchange, token]` pairs
`m` | `mode`


## Messages from the server

All messages from the server are in binary until unless mentioned. It has the following structure.

Position | Type | Field
-------- | ----- | -----
`0 - 1` bytes | `int8` | Mode(see `Modes` below for the codes)
`1-length` | `binary` | Message structure. See `Websocket APIs` for individual message structures.

## API URL

> `wss://alpha.tradesprite.com/hydrasocket/v2/websocket`

## Exchanges

Exchange | Code | Multipler
--------- | --- | ---------
Tradesprite | 11 | 100000000


All prices should be divided by `Multiplier` 

## Modes

Tradesprite has two modes

Mode | Code
---- | -----
`"marketdata"` | `1`
`"full_snapquote"` | `2`
`"snapquote"` | `3`
`"24hrstats:` | `4`

`marketdata` mode gives ltp, best bid, best ask, volume etc.,

`full_snapquote` gives top 10 best bids and asks

`snapquote` gives top 5 best bids and asks

`24hrstats` gives ticks for last 24 hours for subscribed instrument


## Actions

There are three type of actions.

Action | Description
------ | -----------
`subscribe` | Subscribes to data
`unsubscribe` | Unsubscribes to data
`h` | Heartbeat

# Websockets API

## Heartbeat

A heartbeat message has to be sent every `10` seconds to keep the connection alive. If a heartbeat is not sent, server will close the connection automatically.

```json
{"a": "h", "v": [], "m": ""}
```

## Marketdata

You can subscribe to marketdata for multiple instruments at the same time. 

> Example Subscription

```json
{"a": "subscribe", "v": [[11, 1301], [11, 1302]], "m": "marketdata"}
```

For unsubscription, `a` needs to be `unsubcribe`

### Message structure

Byte Position | Type | Field
------------- | ---- | -----
1-5 | int32 | Exchange code
5-9 | int32 | Instrument Token
9-17 | int64 | Last Traded Price
17-25 | int64 | Last Traded Time (Unix Time)
25-33 | int64 | Last Traded Quantity
33-41 | int64 | Trade Volume
41-49 | int64 | Best Bid Price
49-57 | int64 | Best Bid Quantity
57-65 | int64 | Best Ask Price
65-73 | int64 | Best Ask Quantity
73-81 | int64 | Total Buy Quantity
81-89 | int64 | Total Sell Quantity
89-97 | int64 | Average Trade Price
97-105 | int64 | Exchange Timestamp (Unix Time)
105-113 | int64 | Open Price
113-121 | int64 | High Price
121-129 | int64 | Low Price
129-137 | int64 | Close Price
137-145 | int64 | Yearly High Price
145-153 | int64 | Yearly Low Price


## Full Snapquote

You can subscribe to full snapquote for multiple instruments at the same time. 

> Example Subscription

```json
{"a": "subscribe", "v": [[1, 22], [1, 1330]], "m": "full_snapquote"}
```

For unsubscription, `a` needs to be `unsubcribe`

### Message structure

Byte Position | Type | Field
------------- | ---- | -----
1-5 | int32 | Exchange code
5-9 | int32 | Instrument Token
9-49 | Byte array of int32 of length 10 | Top 10 Buyers
49-129 | Byte array of int64 of length 10 | Top 10 bid prices
129-209 | Byte array of int64 of length 10 | Top 10 Bid Quantities
209-249 | Byte array of int32 of length 10 | Top 10 Sellers
249-329 | Byte array of int64 of length 10 | Top 10 Ask prices
329-409 | Byte array of int64 of length 10 | Top 10 Ask Quantities
409-417 | int64 | Exchange Timestamp(Unix Time)


## Snapquote

You can subscribe to snapquote for multiple instruments at the same time. 

> Example Subscription

```json
{"a": "subscribe", "v": [[11, 301], [11, 302]], "m": "snapquote"}
```

For unsubscription, `a` needs to be `unsubcribe`

### Message structure

Byte Position | Type | Field
------------- | ---- | -----
1-5 | int32 | Exchange code
5-9 | int32 | Instrument Token
9-29 | Byte array of int32 of length 5 | Top 5 Buyers
29-69 | Byte array of int64 of length 5 | Top 5 bid prices
69-109 | Byte array of int64 of length 5 | Top 5 Bid Quantities
109-149 | Byte array of int32 of length 5 | Top 5 Sellers
149-189 | Byte array of int64 of length 5 | Top 5 Ask prices
189-229 | Byte array of int64 of length 5 | Top 5 Ask Quantities
229-237 | int64 | Exchange Timestamp(Unix Time)


## 24 Hours Stats

You can subscribe to 24hrstats for multiple instruments at the same time. 

> Example Subscription

```json
{"a": "subscribe", "v": [[11, 1312], [11, 1311]], "m": "24hrstats"}
```

For unsubscription, `a` needs to be `unsubcribe`

### Message structure

Byte Position | Type | Field
------------- | ---- | -----
1-5 | int32 | Exchange code
5-9 | int32 | Instrument Token
9-13 | int32 | Moving Stats in Mins
13-21 | int64 | Open Price
21-29 | int64 | High Price
29-37 | int64 | Low price
37-45 | int64 | Close Price
45-53 | int64 | Volume

## Stats & price ticker | HTTP Endpoint `Deprecated`
> `GET https://alpha.tradesprite.com/hydrasocket/v2/ticker`

## Stats & price ticker | HTTP Endpoint
> `GET https://alpha.tradesprite.com/hydrasocket/v2/ticks`

This API has all the required values divided by 10^8.
