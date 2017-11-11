# v1 REST API

Here is some documentation that will help you along your way. If you would like to read more, visit the [Bitfinex Docs](https://docs.bitfinex.com)

* [v1 REST API](#v1-rest-api)
    * [Install](#install)
    * [new BitfinexWS(APIKey, APISecret)](#new-bfxapikey-apisecret-optsrest)
    * [BFX.ticker(pair, cb)](#bfxtickerpair-cb)
    * _instance_
        * [.ticker([pair])](#BitfinexWS+subscribeOrderBook)

## Install

Install bitfinex-api-node via npm:

```js
npm install bitfinex-api-node
```
## new BFX(APIKey, APISecret, opts).rest

| Param | Type | Description
| --- | --- | --- |
| APIKey | <code>string</code> | Your BFX API Key
| APISecret | <code>string</code> | Your BFX Secret Key
| Opts | <code>object</code> | opts = {version: 1}

where Opts consists of:
```js
const opts = {
  version: 1 // for v1
}
```

## BFX.ticker(pair, cb)

| Param | Type | Description
| --- | --- | --- |
| pair | <code>string</code> | BTCUSD, LTCUSD, ETHUSD...
| cb | <code>function</code> | callback of error, result

Example:
```js
const bfxRest = new BFX(apiKey, apiSecretKey, opts).rest
bfxRest.ticker('BTCUSD', (err, data) => {
  if (err) console.log(err)
  console.log('Ticker:', data)
})
```

## BFX.stats(pair, cb)

| Param | Type | Description
| --- | --- | --- |
| pair | <code>string</code> | BTCUSD, LTCUSD, ETHUSD...
| cb | <code>function</code> | callback of error, result

Example:
```js
const bfxRest = new BFX(apiKey, apiSecretKey, opts).rest
bfxRest.stats('BTCUSD', (err, data) => {
  if (err) console.log(err)
  console.log('Stats:', data)
})
```

## BFX.fundingbook(currency, {options}, cb)

| Param | Type | Description
| --- | --- | --- |
| currency | <code>string</code> | USD, GBP, JPY
| options | <code>sting</code> | i.e. options = {'limit_asks': 2, 'limit_bids': 2}.
| cb | <code>function</code> | callback with error, result as params

Example:
```js
const bfxRest = new BFX(apiKey, apiSecretKey, opts).rest
const options = {'limit_asks': 30, 'limit_bids': 30}
bfxRest.fundingbook('USD', options, (err, data) => {
  if (err) console.log(err)
  console.log('Funding Book:', data)
})
```

## BFX.orderbook(pair, cb)

| Param | Type | Description
| --- | --- | --- |
| pair | <code>string</code> | BTCUSD, ETHUSD, LTCUSD
| cb | <code>function</code> | callback with error, result as params

Example:
```js
const bfxRest = new BFX(apiKey, apiSecretKey, opts).rest
bfxRest.orderbook('BTCUSD', (err, data) => {
  if (err) console.log(err)
  console.log('Orderbook:', data)
})
```

## BFX.trades(currency, cb)

| Param | Type | Description
| --- | --- | --- |
| currency | <code>string</code> | USD, GBP, JPY
| cb | <code>function</code> | callback with error, result as params

Example:
```js
const bfxRest = new BFX(apiKey, apiSecretKey, opts).rest
bfxRest.trades('USD', (err, data) => {
  if (err) console.log(err)
  console.log('Trades:', data)
})
```

## BFX.lends(pair, cb)

| Param | Type | Description
| --- | --- | --- |
| pair | <code>string</code> | BTCUSD, ETHUSD, LTCUSD
| cb | <code>function</code> | callback with error, result as params

Example:
```js
const bfxRest = new BFX(apiKey, apiSecretKey, opts).rest
bfxRest.lends('BTCUSD', (err, data) => {
  if (err) console.log(err)
  console.log('Lends:', data)
})
```

## BFX.get_symbols(cb)

| Param | Type | Description
| --- | --- | --- |
| cb | <code>function</code> | callback with error, result as params

Example:
```js
const bfxRest = new BFX(apiKey, apiSecretKey, opts).rest
bfxRest.get_symbols((err, data) => {
  if (err) console.log(err)
  console.log('Symbols:', data)
})
```

## BFX.symbols_details(cb)

| Param | Type | Description
| --- | --- | --- |
| cb | <code>function</code> | callback with error, result as params

Example:
```js
const bfxRest = new BFX(apiKey, apiSecretKey, opts).rest
bfxRest.symbols_details((err, data) => {
  if (err) console.log(err)
  console.log('Symbols Details:', data)
})
```

## BFX.account_infos(cb)

| Param | Type | Description
| --- | --- | --- |
| cb | <code>function</code> | callback with error, result as params

Example:
```js
const bfxRest = new BFX(apiKey, apiSecretKey, opts).rest
bfxRest.account_infos((err, data) => {
  if (err) console.log(err)
  console.log('Symbols Details:', data)
})
```

## BFX.account_fees
**NOT IMPLEMENTED**

## BFX.summary
**NOT IMPLEMENTED**

## BFX.new_deposit(currency, method, wallet, cb)

** DOC DISCREPENCY ** will look into this! currency should not be there

| Param | Type | Description
| --- | --- | --- |
| currency | <code>string</code> | BTC
| method | <code>string</code> | bitcoin, litecoin, ethereum, ...
| wallet | <code>string</code> | trading, exchange, deposit, ...
| cb | <code>function</code> | callback with error, result as params

Example:
```js
const bfxRest = new BFX(apiKey, apiSecretKey, opts).rest
bfxRest.new_deposit('BTC', 'deposit', 'exchange', (err, data) => {
  if (err) console.log(err)
  console.log('Symbols Details:', data)
})
```

## BFX.key_permissions
**NOT IMPLEMENTED**

## BFX.margin_infos(cb)

| Param | Type | Description
| --- | --- | --- |
| cb | <code>function</code> | callback with error, result as params

Example:
```js
// or use bitfinex-api-node
const BFX = require('bitfinex-api-node')
const bfxRest = new BFX(apiKey, apiSecretKey, {version: 1}).rest
bfxRest.margin_infos((err, res) => {
  if (err) console.log(err)
  console.log(result)
})
```

## BFX.wallet_balances(cb)

**NEED TO TEST ON PRODUCTION**

| Param | Type | Description
| --- | --- | --- |
| cb | <code>function</code> | callback with error, result as params

Example:
```js
// or use bitfinex-api-node
const BFX = require('bitfinex-api-node')
const bfxRest = new BFX(apiKey, apiSecretKey, {version: 1}).rest
bfxRest.wallet_balances((err, res) => {
  if (err) console.log(err)
  console.log(result)
})
```

## BFX.transfer(amount, currency, walletfrom, walletto, cb)

**NEED TO TEST ON PRODUCTION**

| Param | Type | Description
| --- | --- | --- |
| amount | <code>decimal string</code> | '1.0', '26'...
| currency | <code>string</code> | BTC, USD ...
| walletfrom | <code>string</code> | exchange, trading, deposit
| walletto | <code>string</code> | exchange, trading, deposit
| cb | <code>function</code> | callback with error, result as params

Example:
```js
// or use bitfinex-api-node
const BFX = require('bitfinex-api-node')
const bfxRest = new BFX(apiKey, apiSecretKey, {version: 1}).rest
bfxRest.transfer((err, res) => {
  if (err) console.log(err)
  console.log(result)
})
```

## BFX.withdraw(withdraw_type, walletselected, amount, address, cb)

| Param | Type | Description
| --- | --- | --- |
| withdraw_type | <code>string</code> | 'bitcoin', 'ethereum', ...
| walletselected | <code>string</code> | 'exchange', 'trading', 'desposit'
| amount | <code>decimal string</code> | '1000.1'
| walletto | <code>string</code> | '1DKwqRhDmVyHJDL4FUYpDmQMYA3Rsxtvur'
| cb | <code>function</code> | callback with error, result as params

Example:
```js
const BFX = require('bitfinex-api-node')
const bfxRest = new BFX(apiKey, apiSecretKey, {version: 1}).rest
bfxRest.withdraw(withdraw_type, walletselected, amount, address, (err, res) => {
  if (err) console.log(err)
  console.log(result)
})
```

## BFX.new_order(symbol, amount, price, exchange, side, type, is_hidden, postOnly, cb)

| Param | Type | Description
| --- | --- | --- |
| symbol | <code>string</code> | 'BTCUSD', 'LTCUSD', ...
| amount | <code>decimal string</code> | '1.0'
| price | <code>decimal string</code> | '1000.1'
| exchange | <code>string</code> | 'bitfinex'
| side | <code>string</code> | 'buy' or 'sell'
| type | <code>string</code> | 'market', 'limit', 'stop', 'trailing-stop', 'fill-or-kill', 'exchange market', 'exchange stop', 'exchange trailing-stop'
| is_hidden | <code>boolean</code> | true or false. is optional
| postOnly | <code>boolean</code> | true or false. is optional
| cb | <code>function</code> | callback with error, result as params

Example:
```js
const BFX = require('bitfinex-api-node')
const bfxRest = new BFX(apiKey, apiSecretKey, {version: 1}).rest
bfxRest.new_order('BTCUSD', '1.269', '1000', 'bitfinex', 'sell', 'exchange market', (err, res) => {
  if (err) console.log(err)
  console.log(result)
})
```

## BFX.multiple_new_orders(orders, cb)

| Param | Type | Description
| --- | --- | --- |
| orders | <code>array</code> | An array of orders. Use BFX.new_order to see order params
| cb | <code>function</code> | callback with error, result as params

Example:
```js
const BFX = require('bitfinex-api-node')
const bfxRest = new BFX(apiKey, apiSecretKey, {version: 1}).rest

const orderOne = {
  symbol: 'BTCUSD',
  amount: '0.011',
  price: '1000',
  exchange: 'bitfinex',
  side: 'buy',
  type: 'exchange market'
}

const orderTwo = {
  symbol: 'BTCUSD',
  amount: '0.022',
  price: '1000',
  exchange: 'bitfinex',
  side: 'buy',
  type: 'exchange market'
}
const orderThree = {
  symbol: 'BTCUSD',
  amount: '0.033',
  price: '1000',
  exchange: 'bitfinex',
  side: 'buy',
  type: 'exchange market'
}
const orders = [orderOne, orderTwo, orderThree]

bfxRest.multiple_new_orders(orders, (err, res) => {
  if (err) console.log(err)
  console.log(result)
})
```

## BFX.cancel_order(id, cb)

| Param | Type | Description
| --- | --- | --- |
| id | <code>integer</code> | Order ID
| cb | <code>function</code> | callback with error, result as params

```js
bfxRest.cancel_order(order.id, (err, res) => {
  if (err) console.log(err)
  console.log(res)
})
```


Actively working...