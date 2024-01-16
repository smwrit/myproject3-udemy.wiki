This is the technical writing sample for API documentation.

# Sample Stripe API Documentation
## Introduction
 -> What is Stripe, What's the API about, Use this API for...financial management of online stores...
## How to Connect to the Stripe API
...To connect to the Stripe API, you need to use the https://api.stripe.com base URL.
You also need to register for an account Stripe.com to be able to get full access...

## How to Authenticate to the Stripe API
Go there...do that...obtain the API key.
Stripe API supports the following types of authentication
 -  Bearer token
    Give an example of how it may look

## Requests and Responses of the Stripe API
what are the requests you can use...
what can you expect as a response...

## Functionality
What you can do using the Stripe API?

As the developer using the Stripe API, you can:
 - Check the balance on a credit card


Other:
* Create Charges
* Work w/Customers
* View Disputes
* Create Events
* Create Files

### Balance
You can use the balance request to find out what's the amount available on a credit card....

`GET` operation is possible only for this request!
End-point for this operation: `{{baseUrl}}/v1/balance`

#### Responses
Responses will return standard codes.

Response Code `200 OK`

`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "usd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "usd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `]`
`}`

Response Code `400 Bad Request`

XXXXXXXXXXXX

#### Parameters (Query Params in Postmas)

`parameter1` - this is when you should use it; type; optional/mandatory; do we have prefixed values; enter an example...
