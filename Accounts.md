In Quppy terminology, an account is a user's container for wallets.

[Object] Account
---

| Field              | Type                                            | Description                            |
|--------------------|-------------------------------------------------|----------------------------------------|
| id                 | string                                          | Account ID.                            |
| ref                | string                                          | External account ID.                   |
| address            | [Address](#address) (optional)                  | Address. Only for verified account.    |
| document           | [Document](#document) (optional)                | Document. Only for verified account.   |
| email              | string (optional)                               | Email. Only for verified account.      |
| firstName          | string (optional)                               | First name. Only for verified account. |
| lastName           | string (optional)                               | Last name. Only for verified account.  |
| verificationStatus | [VerificationStatus](#verification-status-enum) | Verification Status.                   |

[Method] Get accounts
---

Returns accounts.

GET /provider/v1/accounts?offset=0&take=100

Query params:

| Param  | Type                           | Description                                               |
|--------|--------------------------------|-----------------------------------------------------------|
| offset | number (optional, default 0)   | The number of entities to skip.                           |
| take   | number (optional, default 100) | The number of entities to take. The maximum value is 100. |

Result format:

| Param      | Type                         | Description                   |
|------------|------------------------------|-------------------------------|
| items      | [Account](#account-entity)[] | Entities.                     |
| hasMore    | bool                         | Are there more entities.      |
| totalCount | number                       | The total number of entities. |

## Get account (method)

Returns an account.

GET /provider/v1/accounts/{accountId}

Route params:

| Param     | Type   | Description |
|-----------|--------|-------------|
| accountId | string | Account ID. |

Returns [Account](#account-entity) entity.

## Create account (method)

Creates an account.

POST /accounts

Request format:

| Param | Type   | Description                                                                                                                                                             |
|-------|--------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ref   | string | External ID. The maximum length is 100 characters. We recommend using a GUID. <br/> Must be unique. If an account with the same ID already exists, it will be returned. |
| email | string | Email.                                                                                                                                                                  |

Returns [Account](#account-entity) entity.