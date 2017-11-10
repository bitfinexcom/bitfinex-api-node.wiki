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
const bfxRest = const bfxRest = new BFX(apiKey, apiSecretKey, opts).rest
BFX.ticker('BTCUSD', (err, data) => {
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
const bfxRest = const bfxRest = new BFX(apiKey, apiSecretKey, opts).rest
BFX.stats('BTCUSD', (err, data) => {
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
const bfxRest = const bfxRest = new BFX(apiKey, apiSecretKey, opts).rest
const options = {'limit_asks': 30, 'limit_bids': 30}
BFX.fundingbook('USD', options, (err, data) => {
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
const bfxRest = const bfxRest = new BFX(apiKey, apiSecretKey, opts).rest
BFX.orderbook('BTCUSD', (err, data) => {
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
const bfxRest = const bfxRest = new BFX(apiKey, apiSecretKey, opts).rest
BFX.trades('USD', (err, data) => {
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
const bfxRest = const bfxRest = new BFX(apiKey, apiSecretKey, opts).rest
BFX.lends('BTCUSD', (err, data) => {
  if (err) console.log(err)
  console.log('Lends:', data)
})
```

## BFX.get_symbols(pair, cb)

| Param | Type | Description
| --- | --- | --- |
| cb | <code>function</code> | callback with error, result as params

Example:
```js
const bfxRest = const bfxRest = new BFX(apiKey, apiSecretKey, opts).rest
BFX.get_symbols((err, data) => {
  if (err) console.log(err)
  console.log('Symbols:', data)
})
```

## BFX.symbols_details(pair, cb)

| Param | Type | Description
| --- | --- | --- |
| cb | <code>function</code> | callback with error, result as params

Example:
```js
const bfxRest = const bfxRest = new BFX(apiKey, apiSecretKey, opts).rest
BFX.symbols_details((err, data) => {
  if (err) console.log(err)
  console.log('Symbols Details:', data)
})
```

Actively working...