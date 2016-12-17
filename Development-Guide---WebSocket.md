## Introduction

This page is a quick guide to create a websocket client to an exchange. 

## Template file
A python file [exch_ws_template.py](https://github.com/gavincyi/BitcoinExchangeFH/blob/master/python/exch_ws_template.py) is a template file for developing exchange connection with websocket. The examples of exchange providing websocket are BitMEX, Huobi and OKCoin. All the exchanges share some same structures on providing market data (e.g. order book with top bids/asks, trades). Developers can just copy the template file, make a few code changes and deploy it immediately. I recommend you to follow the below procedures.

### 1. Have a feel first!
The template file is initialized and ready to connect to BitMEX. You can just run the script exch_ws_template.py and have a look on the print out. If it is successfully run, you can see the order book and trade like the follows.

```
2016-12-17 21:54:11,675 - INFO
[SqlClientTemplate]
Execute command = insert into exch_template_xbtusd_book (id,date_time,b1,b2,b3,b4,b5,a1,a2,a3,a4,a5,bq1,bq2,bq3,bq4,bq5,aq1,aq2,aq3,aq4,aq5) values (1,'20161217 13:54:09.535',787.46000000,787.44000000,786.83000000,786.65000000,786.64000000,787.74000000,787.75000000,787.85000000,787.90000000,788.70000000,3000.00000000,20000.00000000,4000.00000000,300.00000000,20000.00000000,3000.00000000,2000.00000000,1500.00000000,2000.00000000,1500.00000000)

2016-12-17 21:54:11,753 - INFO
[SqlClientTemplate]
Execute command = insert into exch_template_xbtusd_trades (id,date_time,trade_id,trade_price,trade_volume,trade_side) values (1,'20161217 13:47:50.254','fb4b58ae-fa98-9082-fe3e-69ef644db78b',787.45000000,2000,1)
```

### 2. Clone it and make simple changes

Then copy the script and rename the copied one as "exch_xxxx.py", where "xxxx" is the whole, or abbreviation if too long, exchange name. 

There are two classes in the script, one is the exchange API socket (prefixed as "ExchGwApi") and the exchange interface (prefixed as only "ExchGw"). The exchange API socket controls all the API calls, and message decoding and parsing, while the exchange interface manages the API socket and the database object.

First, please replace all the keywords "Template" with the complete exchange name (or its abbreviation again). You can find it in the following parts:

> i) Class name "ExchGwApiTemplate"

> ii) Class name "ExchGwTemplate"

> iii) In the class "ExchGwApiTemplate" constructor, the passing parameter of the exchange name.

> iv) Return value of class method "get_exchange_name" in class "ExchGwTemplate"

> v) Variable name "exchange_name" in the main section

Try to run the script after your changes. It should be working as part 1.

### 3. Customization

It's the climax! 

First set up your instrument first. 

Change the instrument name and code in the main section. Instrument name (instmt_name ) is an arbitrary name of the instrument. It does not impact the exchange API but the application (e.g. database table name). Instrument code (instmt_code) is the exchange instrument code. Please refer to the exchange API specification for a correct instrument code (e.g. XBTUSD or BTCCNY). 

Second identify the websocket API link of your target exchange. Change it in the return value of the class method "get_link". 

Third identify how to subscribe the order book and trades. In the method "on_open_handler" of the exchange interface class, the subscription is sent out immediately after the socket is successfully open. You can just change the return values of the two methods "get_order_book_subscription_string" and "get_trades_subscription_string". It is expected to return the subscription json string as mentioned in exchange API specification.

