---
name: objectsgrid-commerce
description: Build a shop on ObjectsGrid, with products and offers, stock, carts priced on read, checkout into orders, discount codes, payments recorded as PayActions, returns, and return and shipping policies. Use when setting up a catalog, adding a cart or checkout to an app, recording payments or refunds, or handling returns on ObjectsGrid.
---

# Commerce on ObjectsGrid

A shop keeps its catalog, carts and orders in ObjectsGrid. ObjectsGrid takes no payments and stores no card data:
the payment provider does that, and the app records the outcome. Read the fields of each type with `describe_type`
before writing it; for the types themselves, see the objectsgrid-modeling skill.

## The catalog

Create in this order, so each object can point to the ones before:

1. **The seller**, an Organization, with its `hasMerchantReturnPolicy` and `hasShippingService` once those exist.
2. **Products**: `name` and `sku` required. Variants are Products with `isVariantOf` a ProductGroup; a bundle has
   `additionalType` `ProductCollection` and its contents in `includesObject`.
3. **Offers**, the prices: `name` and `priceCurrency` required, `price`, `itemOffered` the Product, `offeredBy` the
   Organization, `availability` such as `["https://schema.org/InStock"]`. One Product can have several Offers, per
   country or channel. A sale price keeps the old one in `priceSpecification` with `priceType`
   `https://schema.org/StrikethroughPrice`; a member price names `validForMemberTier`.
4. **Inventory**, one per Product, location and channel, with `availableQuantity` as a QuantitativeValue
   (`{"value": 12, "unitCode": "C62"}`) or `isInfinite` for downloads. ObjectsGrid never changes the quantities: the
   app does, after an order or a delivery.

```json
{"type": "Offer", "objects": [{
  "name": [{"at_language": "en", "at_value": "Trail Running Shoe, EU"}],
  "price": 89.90, "priceCurrency": "EUR",
  "availability": ["https://schema.org/InStock"],
  "itemOffered": {"at_id": "https://apis.objectsgrid.com/products/<product>"},
  "offeredBy": {"at_id": "https://apis.objectsgrid.com/organizations/<shop>"}}]}
```

That is the input of `create_objects`; up to 100 objects of one type in a call, all or none. A Product's `offers`
is computed from the Offers that point to it: never write it.

Find what is for sale with `query_objects` on Offer:
`{"AND": [{"price": {"lte": 100}}, {"availability": {"has": "https://schema.org/InStock"}}]}`.

## Carts

A Cart's lines name an Offer and a quantity, at most 100:

```json
{"seller": {"at_id": "https://apis.objectsgrid.com/organizations/<shop>"},
 "cartItem": [{"offer": {"at_id": "https://apis.objectsgrid.com/offers/<offer>"}, "quantity": 2}]}
```

- Prices are never stored: a read of one cart adds each line's current price and `totalPrice`, per currency. Lists
  of carts carry the lines without prices.
- `customer` is optional: a guest's cart has none.
- A cart expires 30 days after its last change, unless `expires` says otherwise.
- From a browser, the default policy lets a public API key create carts and read and change one by its id: keep the
  id in the visitor's browser. Checkout needs the shop's server.

## Checkout

`checkout_cart` (`POST /carts/{id}/checkout`, GraphQL `checkoutCart`) turns the cart into an Order with the fields
the cart lacks: `orderNumber`, `billingAddress`, `orderDelivery`, and `customer` for a guest. The Order needs
a `seller`: put it on the cart, or send it here.

- The Order keeps the cart's id, and its `acceptedOffer` names each Offer at the version read, so the price the
  shopper saw stays readable.
- It is refused with `409` when a line's Offer is gone, past `validThrough`, `OutOfStock`, `Discontinued` or
  `SoldOut`, or the Product's Inventories hold less than the quantity: code `CART_LINES_UNAVAILABLE`, its `detail`
  naming the lines (`/cartItem/0: only 1 in stock`). Tell the shopper, change the cart, check out again. A Product
  without an Inventory isn't checked, and a new Inventory counts a few seconds after it is written.
- Checking out again answers the same Order with `200`, so a retry is safe.
- The app then sets `orderStatus` as the order moves: `https://schema.org/OrderProcessing`, `OrderInTransit`,
  `OrderDelivered`.

## Discount codes

A DiscountCode's id is the code (stored in upper case): `percentOff`, or `amountOff` with `priceCurrency`, or
`freeShipping`, which the app applies; with `validFrom`, `validThrough`, `minimumOrderValue`, `eligibleOffers`,
`eligibleCategories`, `eligibleCustomerTags`, `maxUses` and `maxUsesPerCustomer`.

- Put the code in the cart's `discountCode`: a read shows `discount` and the lower `totalPrice`, or
  `discountRefused` with the reason.
- Checkout checks it again and counts the use with the Order; a code that ran out refuses it with `409`
  `DISCOUNT_CODE_NOT_APPLICABLE`, and nothing is ordered.

## Payments

When the provider's webhook says how a payment went, record a PayAction:

```json
{"object": {"at_id": "https://apis.objectsgrid.com/orders/<order>"},
 "agent": {"at_id": "https://apis.objectsgrid.com/persons/<customer>"},
 "recipient": {"at_id": "https://apis.objectsgrid.com/organizations/<shop>"},
 "price": 49.90, "priceCurrency": "EUR",
 "actionStatus": "https://schema.org/CompletedActionStatus",
 "providerPaymentId": "pi_3Q0a1b2c3d4e5f",
 "instrument": {"at_type": "PaymentCard", "paymentMethodType": "card", "name": "Visa ending 4242"}}
```

- Find it again by `providerPaymentId` when the next webhook comes; `FailedActionStatus` with `error` for a failure.
- A refund is a PayAction the other way, from the shop to the customer, with `refundOf` naming the payment.
- Never send card numbers, expiry dates, security codes or tokens: they are refused.
- Recording a payment changes nothing else: the app sets the Order's `orderStatus` and an Invoice's
  `paymentStatus`.

## Returns

A ReturnAction returns some of an Order's lines: `object` the Order, `returnedItem` (each `orderItemNumber`, `quantity` and
`returnReason`), `agent` the customer, `recipient` the shop, `actionStatus` `PotentialActionStatus` when asked for and
`CompletedActionStatus` when refunded, `refundType` and `refundAmount`. Record the refund itself as a PayAction.

## Return and shipping policies

Define them once and point to them. A MerchantReturnPolicy on the Organization applies to everything it sells, one
on an Offer or Product where it differs: apps take the Offer's, then the Product's, then the seller's. A
ShippingService's `conditions` say where it ships and at what rate; free shipping above an amount is a second
condition whose `orderValue` starts there, with a rate of 0.

## Worked example: a guest buys two pairs of shoes

1. The browser creates a Cart with the Offer and quantity 2, using the public API key, and keeps the cart id.
2. The shopper enters `SUMMER25`; the app patches `discountCode`, and the cart read shows `discount` and the new
   `totalPrice`.
3. The shopper confirms; the app's server calls `checkout_cart` with `orderNumber`, `customer` and `billingAddress`.
   On `409` it shows the lines the message names, and nothing is ordered.
4. The server charges the Order's total with its payment provider.
5. On the provider's webhook, it records a PayAction with `CompletedActionStatus`, patches the Order to
   `https://schema.org/OrderProcessing`, and lowers the Inventory's `availableQuantity` by 2.
