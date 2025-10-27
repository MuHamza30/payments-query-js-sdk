
# Transaction History

Object containing details of the last transaction.

## Structure

`TransactionHistory`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `attemptsLastDay` | [`number \| undefined`](../../doc/models/number.md) | Optional | Number of transactions (successful or abandoned) for this cardholder account within the last 24 hours. |
| `attemptsLastYear` | [`number \| undefined`](../../doc/models/number.md) | Optional | Number of transactions (successful or abandoned) for this cardholder account within the last year. |
| `completedLastSixMonths` | [`number \| undefined`](../../doc/models/number.md) | Optional | Number of purchases with this customer account during the previous six months. |
| `addCardsLastDay` | [`number \| undefined`](../../doc/models/number.md) | Optional | Number of attempts to add a card in the last 24hrs. |
| `shippingAddressFirstUsedAt` | `string \| undefined` | Optional | When the shipping address used for the transaction was first used. |

## Example (as JSON)

```json
{
  "attemptsLastDay": 178,
  "attemptsLastYear": 180,
  "completedLastSixMonths": 56,
  "addCardsLastDay": 96,
  "shippingAddressFirstUsedAt": "shippingAddressFirstUsedAt4"
}
```

