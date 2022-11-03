# Get exchanges info (method)

GET /exchanges/info

**Result format**

| Param               | Type                              | Description                                                                                                         |
|---------------------|-----------------------------------|---------------------------------------------------------------------------------------------------------------------|
| availableDirections | string[][]                        | Available exchange directions                                                                                       |

# Exchange (object)

| Param              | Type   | Description           |
|--------------------|--------|-----------------------|
| id                 | string | Exchange ID.          |
| accountId          | string | Account ID.           |
| amount             | number | Exchange amount.      |
| rate               | number | Exchange rate.        |
| sourceCurrencyCode | string | Source currency code. |
| sourceWalletId     | string | Source wallet ID.     |
| targetCurrencyCode | string | Target currency code. |
| targetWalletId     | string | Target wallet ID.     |

# Get exchange info (method)

GET /exchanges/exchange-info?sourceCurrencyCode=BTC&targetCurrencyCode=EUR

**Query params**

| Param              | Type   | Description           |
|--------------------|--------|-----------------------|
| sourceCurrencyCode | string | Source currency code. |
| targetCurrencyCode | string | Target currency code. |

**Result format**

| Param    | Type   | Description              |
|----------|--------|--------------------------|
| minLimit | number | Minimum exchange amount. |
| maxLimit | number | Maximum exchange amount. |
| rate     | number | Exchange rate.           |

# Request exchange (method)

POST /exchanges

**Request format**

| Param          | Type                              | Description                                                                                                         |
|----------------|-----------------------------------|---------------------------------------------------------------------------------------------------------------------|
| accountId      | string                            | Account ID.                                                                                                         |
| amount         | number                            | Exchange amount.                                                                                                    |
| sourceWalletId | string                            | Source wallet ID.                                                                                                   |
| targetWalletId | string                            | Target wallet ID.                                                                                                   |
| subtractFee    | boolean (optional, default false) | Is it necessary to deduct the commission from the exchange amount. Necessary only when exchanging cryptocurrencies. |

**Result format**

| Param    | Type                         | Description |
|----------|------------------------------|-------------|
| exchange | [Exchange](#exchange-object) | Exchange.   |

# Confirm exchange (method)

POST /exchanges/{exchangeId}/confirm

**Route params**

| Param      | Type    | Description  |
|------------|---------|--------------|
| exchangeId | string  | Exchange ID. |