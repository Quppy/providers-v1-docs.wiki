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

<!-- Получатель -->

# Payee (object)

There are several recipient types. Recipien types depends on the field **type**:\
1 - The sender acts as the recipient himself (means transfer using your verification data as the recipient’s data);\
2 - Individual user;\
3 - Corporate user.

## Self payee (object)

When the payee is the sender himself. The account's verification data is used as the payee data.

| Field | Type   | Description |
|-------|--------|-------------|
| type  | number | Always 1.   |

## Individual payee (object)

| Field     | Type   | Description |
|-----------|--------|-------------|
| type      | number | Always 2.   |
| firstName | string | First name. |
| lastName  | string | Last name.  |

## Corporate payee (object)

| Field | Type   | Description |
|-------|--------|-------------|
| type  | number | Always 3.   |
| name  | string | Name.       |

<!-- Реквизиты -->

# Requisites (object)

There are several types of requisites. The type depends on the **transferMethod** field.

## SEPA Instant requisites (object)

| Field          | Type              | Description |
|----------------|-------------------|-------------|
| transferMethod | number            | Always 1.   |
| iban           | string            | IBAN.       |
| swiftCode      | string (optional) | SWIFT code. |

## CHAPS requisites (object)

| Field          | Type   | Description |
|----------------|--------|-------------|
| transferMethod | number | Always 3.   |
| iban           | string | IBAN.       |

## FPS requisites (object)

| Field          | Type   | Description |
|----------------|--------|-------------|
| transferMethod | number | Always 4.   |
| iban           | string | IBAN.       |

## SWIFT requisites (object)

| Field          | Type   | Description |
|----------------|--------|-------------|
| transferMethod | number | Always 5.   |
| iban           | string | IBAN.       |
| swiftCode      | string | SWIFT code. |

## SEPA requisites (object)

| Field          | Type              | Description |
|----------------|-------------------|-------------|
| transferMethod | number            | Always 6.   |
| iban           | string            | IBAN.       |
| swiftCode      | string (optional) | SWIFT code. |

# Fiat tx request info (object)

| Field     | Type              | Description                 |
|-----------|-------------------|-----------------------------|
| minAmount | number (optional) | Minimum transaction amount. |

---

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

# Get fiat tx request info (method)

GET /provider/v1/txes/request/fiat/info

**Request format**

| Param       | Type                             | Description              |
|-------------|----------------------------------|--------------------------|
| accountId   | string                           | Account ID.              |
| requisites  | [Requisites](#requisites-object) | Requisites.              |
| walletId    | string                           | Wallet ID.               |

Returns [FiatTxRequestInfo](#fiat-tx-request-info-object).

# Request fiat tx (method)

POST /provider/v1/txes/request/fiat

**Request format**

| Param       | Type                             | Description              |
|-------------|----------------------------------|--------------------------|
| accountId   | string                           | Account ID.              |
| amount      | number                           | Amount.                  |
| description | string (optional)                | Transaction description. |
| payee       | [Payee](#payee-object)           | Payee.                   |
| requisites  | [Requisites](#requisites-object) | Requisites.              |
| walletId    | string                           | Wallet ID.               |

Returns [TxRequest](#tx-request-object).

# Confirm tx (method)

POST /provider/v1/txes/confirm

**Request format**

| Param     | Type   | Description |
|-----------|--------|-------------|
| requestId | string | Request ID. |