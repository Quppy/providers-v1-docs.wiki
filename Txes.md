# Tx (object)

| Field        | Type                        | Description                                                                       |
|--------------|-----------------------------|-----------------------------------------------------------------------------------|
| id           | string                      | Transaction ID.                                                                   |
| amount       | number                      | Transaction amount. Positive for incoming transactions and negative for outgoing. |
| currencyCode | string                      | Currency code.                                                                    |
| status       | [TxStatus](#tx-status-enum) | Transaction status.                                                               |
| time         | Date                        | Transaction time.                                                                 |
| type         | [TxType](#tx-type-enum)     | Transaction type.                                                                 |
| walletId     | string                      | Wallet ID.                                                                        |

## Tx status (enum)

| Value | Description |
|-------|-------------|
| -1    | Rejected.   |
| 0     | Waiting.    |
| 1     | Confirmed.  |

## Tx type (enum)

| Value | Description  |
|-------|--------------|
| 0     | Crypto.      |
| 1     | Fiat.        |
| 2     | Centralized. |

# Get txes (method)

GET /provider/v1/txes?offset=0&take=100

**Query params**

| Param     | Type                           | Description                                   |
|-----------|--------------------------------|-----------------------------------------------|
| offset    | number (optional, default 0)   | The number to skip.                           |
| take      | number (optional, default 100) | The number to take. The maximum value is 100. |
| accountId | string (optional)              | Account ID.                                   |
| walletId  | string (optional)              | Wallet ID.                                    |

**Result format**

| Param      | Type               | Description       |
|------------|--------------------|-------------------|
| items      | [Tx](#tx-object)[] |                   |
| hasMore    | bool               | Are there more.   |
| totalCount | number             | The total number. |

# Tx request (object)

| Field | Type   | Description             |
|-------|--------|-------------------------|
| id    | string | Transaction request ID. |
| fee   | number | Transaction fee.        |

# Request centralized tx (method)

POST /provider/v1/txes/request/centralized

**Request format**

| Param       | Type                             | Description                                                                |
|-------------|----------------------------------|----------------------------------------------------------------------------|
| amount      | number                           | Amount.                                                                    |
| requisites  | [Requisites](#requisites-object) | Requisites.                                                                |
| subtractFee | bool                             | Whether it is necessary to deduct the commission from the sending amounts. |
| walletId    | string                           | Wallet ID.                                                                 |

Returns [TxRequest](#tx-request-object).

# Request fiat tx (method)

POST /provider/v1/txes/request/fiat

**Request format**

| Param       | Type                             | Description              |
|-------------|----------------------------------|--------------------------|
| amount      | number                           | Amount.                  |
| description | string (optional)                | Transaction description. |
| payee       | [Recipient](#recipient-object)   | Recipient.               |
| requisites  | [Requisites](#requisites-object) | Requisites.              |
| walletId    | string                           | Wallet ID.               |

Returns [TxRequest](#tx-request-object).

# Confirm tx (method)

POST /provider/v1/txes/confirm

**Request format**

| Param     | Type   | Description |
|-----------|--------|-------------|
| requestId | string | Request ID. |