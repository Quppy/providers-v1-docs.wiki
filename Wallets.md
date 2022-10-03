# Wallet (object)

| Field        | Type                                          | Description                                                                                               |
|--------------|-----------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| id           | string                                        | Wallet ID.                                                                                                |
| ref          | string                                        | Wallet ID in the provider's system.                                                                       |
| balance      | number                                        | Wallet balance.                                                                                           |
| currencyCode | string                                        | Currency code.                                                                                            |
| isReady      | bool                                          | Wallet ready to use flag. For example, allocating iban when creating a fiat wallet may take a short time. |
| requisites   | [WalletRequisites](#wallet-requisites-object) | Requisites.                                                                                               |
| type         | [WalletType](#wallet-type-enum)               | Wallet type.                                                                                              |

# Wallet requisites (object)

| Field        | Type                                          | Description                                                                                               |
|--------------|-----------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| id           | string                                        | Wallet ID.                                                                                                |
| ref          | string                                        | Wallet ID in the provider's system.                                                                       |
| balance      | number                                        | Wallet balance.                                                                                           |
| currencyCode | string                                        | Currency code.                                                                                            |
| isReady      | bool                                          | Wallet ready to use flag. For example, allocating iban when creating a fiat wallet may take a short time. |
| requisites   | [WalletRequisites](#wallet-requisites-object) | Requisites.                                                                                               |
| type         | [WalletType](#wallet-type-enum)               | Wallet type.                                                                                              |

# Get wallets (method)

GET /provider/v1/wallets?offset=0&take=100$accountId=[accountId]

**Query params**

| Param     | Type                           | Description                                   |
|-----------|--------------------------------|-----------------------------------------------|
| offset    | number (optional, default 0)   | The number to skip.                           |
| take      | number (optional, default 100) | The number to take. The maximum value is 100. |
| accountId | string (optional)              | Account ID.                                   |

**Result format**

| Param      | Type                       | Description       |
|------------|----------------------------|-------------------|
| items      | [Wallet](#wallet-object)[] |                   |
| hasMore    | bool                       | Are there more.   |
| totalCount | number                     | The total number. |

# Get wallet (method)

GET /provider/v1/wallets/{walletId}

**Route params**

| Param    | Type   | Description |
|----------|--------|-------------|
| walletId | string | Wallet ID.  |

Returns [Wallet](#wallet-object).

# Create centralized wallet (method)

POST /provider/v1/wallets/centralized

**Request format**

| Param        | Type   | Description                                                                                                                                                                            |
|--------------|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| accountId    | string | Account ID.                                                                                                                                                                            |
| currencyCode | string | Currency code.                                                                                                                                                                         |
| name         | string | Wallet name.                                                                                                                                                                           |
| ref          | string | Wallet ID in the provider's system. The maximum length is 100 characters. We recommend using a GUID. Must be unique. If a wallet with the same ID already exists, it will be returned. |

Returns [Wallet](#wallet-object).

# Create fiat wallet (method)

POST /provider/v1/wallets/fiat

**Request format**

| Param        | Type   | Description                                                                                                                                                                            |
|--------------|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| accountId    | string | Account ID.                                                                                                                                                                            |
| currencyCode | string | Currency code.                                                                                                                                                                         |
| name         | string | Wallet name.                                                                                                                                                                           |
| ref          | string | Wallet ID in the provider's system. The maximum length is 100 characters. We recommend using a GUID. Must be unique. If a wallet with the same ID already exists, it will be returned. |

Returns [Wallet](#wallet-object).