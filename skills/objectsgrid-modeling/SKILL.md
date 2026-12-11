---
name: objectsgrid-modeling
description: Choose ObjectsGrid object types for a business and shape the data well, with Schema.org types, references or embedded values, localized text, enumerations, and GenericObject, JSONObject or Enum for data no built-in type covers. Use when designing what an app stores on ObjectsGrid, mapping a business's data to types, or before creating the first objects of a type.
---

# Modeling data on ObjectsGrid

ObjectsGrid stores objects of Schema.org types (Product, Offer, Order, Place, Reservation, Person...) in an
Organization Account. Pick built-in types first: they are validated field by field, understood by search engines
and other agents, and served as JSON-LD. Never guess field names: read them.

## 1. Find the types

With the MCP server, search by purpose, not by name:

- `list_types` with `search`: "appointment" finds Reservation, "menu" finds Menu, MenuSection and MenuItem.
- `describe_type` for each candidate: its fields, which are required, which `query_objects` can filter and sort
  on, and the shapes stored inside it (PostalAddress, QuantitativeValue) and enumerations (ItemAvailability).

Without it, the catalog is at `https://objectsgrid.com/.well-known/objects-catalog/index.json`, one JSON Schema per
type, and the reference at `https://objectsgrid.com/docs/objects/`.

Common mappings:

| The business has | Types |
|---|---|
| Things it sells | Product (`sku` and `name` required), its prices as Offers whose `itemOffered` is the Product |
| Variants (sizes, colors) | A ProductGroup with `variesBy`; each variant a Product with `isVariantOf` |
| A bundle or kit | A Product with `additionalType` `ProductCollection` and `includesObject` |
| Stock | Inventory, one per product, location and channel |
| Shops, suppliers, customer companies | Organization (not the OrganizationAccount: that is the tenant) |
| Customers, authors, staff | Person (personal data encrypted, erasable) |
| Stores, venues, rooms to book | Place; Accommodation for rooms and apartments |
| Appointments, tables, tickets | Service and EmployeeRole for what is booked, Reservation for the booking |
| Concerts, classes, courses | Event, Course |
| Price lists and menus | OfferCatalog; Menu, MenuSection, MenuItem |
| Wishlists, rankings | ItemList |

## 2. References or embedded values

Schema.org links objects instead of nesting them. A field that points to another object is a Reference:

```json
"brand": {"at_id": "https://apis.objectsgrid.com/brands/<id>"}
```

ObjectsGrid adds `id` and `at_type`; `describe_type` says which types each reference field may point to
("reference to Brand, Organization"). Make something its own object when other objects share it, when it changes on
its own, or when it is listed or searched: a Brand, a MerchantReturnPolicy, a ShippingService.

Small values that only make sense inside their parent are embedded and have no id: PostalAddress, GeoCoordinates,
QuantitativeValue (a weight with its unit), OpeningHoursSpecification, AggregateRating.

Lists that grow as other objects are created are never written: a Product's `offers` and `review` are computed from
the Offers and Reviews that point to it. Create the Offers and Reviews; a write that sends a computed field is
refused.

## 3. Values

- **Text people read** (`name`, `description`) is a list, one entry per language:
  `[{"at_language": "en", "at_value": "Trail Running Shoe"}]`. Always write English: a read with `lang` translates
  from it.
- **Enumerations** take the Schema.org URL: `"availability": ["https://schema.org/InStock"]`. `describe_type` on
  the enumeration (ItemAvailability, OrderStatus) lists the values.
- **Codes** are plain: countries ISO 3166-1 (`DE`), currencies ISO 4217 (`EUR`). `lookup_reference_data` finds them.
- **Typed values**: a PropertyValue uses `valueText`, `valueNumber`, `valueBoolean` or `valueDateTime`.
- **Singular names hold lists**: `isRelatedTo`, `founder`. `describe_type` shows "array of".
- **`hasX` is a relation**, not a boolean: `hasMerchantReturnPolicy` points to a policy.
- **Subtypes** are `additionalType`, never a new type: a Place that is a `Store`, an Event that is a `MusicEvent`.

## 4. Tags for access control

Every object has `tags`, name and value pairs that the account's ABAC policy decides on, such as
`{"name": "department", "val": "marketing"}`. Decide them while modeling: who may read and change what follows from
them. At most 50 per object. The objectsgrid-access-control skill writes the policy and checks it.

## 5. When no built-in type fits

| Need | Type |
|---|---|
| Records of your own kind, filtered and sorted by their values | GenericObject: `objectType`, typed `stringAttributes`, `intAttributes`, `dateAttributes`... |
| A JSON document read whole, such as a form or a layout | JSONObject: `objectType` and `data` up to 256 KB; `data` isn't searchable |
| A value list your app offers, such as sizes | Enum, with an id of your choosing |
| App settings or feature toggles | AppConfiguration, FeatureFlag |

A missing standard type can be requested at `https://objectsgrid.com/docs/support/`.

## Worked example: a bike shop

1. `list_types` with `search` "bicycle repair" and "rental" shows Product, Offer, Service and Reservation.
2. Model: the shop is an Organization with its `address` embedded; each bike a Product, its sale price an Offer
   (`itemOffered` the Product, `offeredBy` the Organization); repairs a Service with its own Offers; rentals and
   repair slots Reservations of the Service; stock an Inventory per bike and store.
3. A return policy is one MerchantReturnPolicy that the Organization names in `hasMerchantReturnPolicy`, not a copy
   on every Offer.
4. Before creating, `describe_type` Product, Offer and Service for their required fields, then `create_objects` up
   to 100 of one type at a time, Organization first, so the others can point to it.
