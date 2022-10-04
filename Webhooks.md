# Handle request from Quppy

Quppy sends events to your webhook endpoint as part of a POST request with a JSON payload.

**Check request signature**

Authentication of requests from Quppy works in exactly [the same way](./Authentication).

**Check event object**

Each event is structured as an event object with a type, id, and additional related data. Your endpoint must check the event type and then parse the event object.

**Return a 200 response**

Your endpoint must return a 200 HTTP status code. Quppy webhooks have built-in retry methods for 3xx, 4xx, or 5xx response status codes.

# Event (abstract object)

| Field | Type   | Description   |
|-------|--------|---------------|
| id    | string | Webhook ID.   |
| type  | string | Webhook type. |

Depending on the field value **type** becomes:

| Value               | Entity                                                           |
|---------------------|------------------------------------------------------------------|
| accountVerification | [AccountVerificationWebhook](#account-verification-event-object) |

# Account verification event (object)

Inherited from [Event](#event-abstract-object).

| Field   | Type                                 | Description |
|---------|--------------------------------------|-------------|
| account | [Account](./Accounts#account-object) | Account.    |