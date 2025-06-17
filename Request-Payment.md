# **Request Payment**
Make Request Payment.

## Create Request Payment
This endpoint for making request create request payment (Penagihan) not Invoice!

### Parameter data:
| Parameter     | Type     | Description                                                 | Requirement |
| ------------- | -------- | ----------------------------------------------------------- | ----------- |
| `name`        | string   | Name of the customer or client.                             | Required    |
| `email`       | string   | Email address of the customer or client.                    | Required    |
| `amount`      | integer  | Amount of the payment.                                      | Required    |
| `mobile`      | string   | Customer's phone number (in international format).          | Required    |
| `redirectUrl` | string   | Redirect URL after transaction.                             | Required    |
| `description` | string   | Description or additional note related to the transaction.  | Required    |
| `expiredAt`   | ISO 8601 | Payment expiration date and time in ISO 8601 format.        | Optional    |