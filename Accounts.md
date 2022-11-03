# Overview

In Quppy terminology, an account is a user's container for wallets.

# Account (object)

| Field              | Type                                                          | Description                            |
|--------------------|---------------------------------------------------------------|----------------------------------------|
| id                 | string                                                        | Account ID.                            |
| ref                | string                                                        | Account ID in the provider's system.   |
| address            | [Address](#address-object) (optional)                         | Address. Only for verified account.    |
| document           | [Document](#document-object) (optional)                       | Document. Only for verified account.   |
| email              | string                                                        | Email.                                 |
| firstName          | string (optional)                                             | First name. Only for verified account. |
| lastName           | string (optional)                                             | Last name. Only for verified account.  |
| verificationStatus | [VerificationStatus](./Verification#verification-status-enum) | Verification status.                   |

## Address (object)

| Field       | Type   | Description                                                                          |
|-------------|--------|--------------------------------------------------------------------------------------|
| city        | string | City.                                                                                |
| countryCode | string | Country code. [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) |
| street      | string | Street.                                                                              |
| zip         | string | ZIP code.                                                                            |

## Document (object)

| Field       | Type                                | Description                                                                          |
|-------------|-------------------------------------|--------------------------------------------------------------------------------------|
| countryCode | string                              | Country code. [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) |
| issuedBy    | string                              | Who issued the document.                                                             |
| issuedDate  | Date                                | Date of issue of the document.                                                       |
| number      | string                              | Document number.                                                                     |
| type        | [DocumentType](#document-type-enum) | Document type.                                                                       |

### Document type (enum)

| Value | Description       |
|-------|-------------------|
| 0     | Passport.         |
| 1     | ID card.          |
| 2     | Driver license.   |
| 3     | Residence permit. |

# Get accounts (method)

GET /provider/v1/accounts?offset=0&take=100

**Query params**

| Param  | Type                           | Description                                   |
|--------|--------------------------------|-----------------------------------------------|
| offset | number (optional, default 0)   | The number to skip.                           |
| take   | number (optional, default 100) | The number to take. The maximum value is 100. |

**Result format**

| Param      | Type                         | Description       |
|------------|------------------------------|-------------------|
| items      | [Account](#account-object)[] |                   |
| hasMore    | bool                         | Are there more.   |
| totalCount | number                       | The total number. |

# Get account (method)

GET /provider/v1/accounts/{accountId}
GET /provider/v1/accounts/ref_{accountRef}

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