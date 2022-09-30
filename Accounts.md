# Overview

In Quppy terminology, an account is a user's container for wallets.

# Account (object)

| Field              | Type                                            | Description                            |
|--------------------|-------------------------------------------------|----------------------------------------|
| id                 | string                                          | Account ID.                            |
| ref                | string                                          | Account ID in the provider's system.   |
| address            | [Address](#address) (optional)                  | Address. Only for verified account.    |
| document           | [Document](#document) (optional)                | Document. Only for verified account.   |
| email              | string                                          | Email.                                 |
| firstName          | string (optional)                               | First name. Only for verified account. |
| lastName           | string (optional)                               | Last name. Only for verified account.  |
| verificationStatus | [VerificationStatus](#verification-status-enum) | Verification Status.                   |

# Get accounts (method)

GET /provider/v1/accounts?offset=0&take=100

**Query params**

| Param  | Type                           | Description                                               |
|--------|--------------------------------|-----------------------------------------------------------|
| offset | number (optional, default 0)   | The number of accounts to skip.                           |
| take   | number (optional, default 100) | The number of accounts to take. The maximum value is 100. |

**Result format**

| Param      | Type                         | Description                   |
|------------|------------------------------|-------------------------------|
| items      | [Account](#account-object)[] | Accounts.                     |
| hasMore    | bool                         | Are there more accounts.      |
| totalCount | number                       | The total number of accounts. |

# Get account (method)

GET /provider/v1/accounts/{accountId}

**Route params**

| Param     | Type   | Description |
|-----------|--------|-------------|
| accountId | string | Account ID. |

Returns [Account](#account-object).

# Create account (method)

POST /accounts

**Request format**

| Param | Type   | Description                                                                                                                                                                               |
|-------|--------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ref   | string | Account ID in the provider's system. The maximum length is 100 characters. We recommend using a GUID. Must be unique. If an account with the same ID already exists, it will be returned. |
| email | string | Email.                                                                                                                                                                                    |

Returns [Account](#account-object).