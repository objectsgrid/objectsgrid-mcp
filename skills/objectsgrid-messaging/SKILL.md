---
name: objectsgrid-messaging
description: Keep conversations and messages between a business and its customers, product and listing questions with answers, and wishlists and curated lists on ObjectsGrid, with message text erased with its sender and private by default. Use when an app adds customer messaging, Q&A on products, places or listings, wishlists, or staff-picked lists.
---

# Messages, questions and lists on ObjectsGrid

Three things most shops, hotels and marketplaces need besides what they sell, each in Schema.org's types:
Conversation and Message, Question and Answer, and ItemList. Read each type's fields with `describe_type` before
writing it.

## Conversations and messages

A Conversation is one thread between the business and a customer: a buyer asking about a listing, a guest writing
before arrival. Each Message is in one Conversation (`isPartOf`), from a `sender`, a Person or an Organization:

```json
{"isPartOf": {"at_id": "https://apis.objectsgrid.com/conversations/<thread>"},
 "sender": {"at_id": "https://apis.objectsgrid.com/persons/<guest>"},
 "text": "Can we check in early?"}
```

- **The text is personal data.** A Person's message is encrypted with that Person's key: erasing the Person erases
  their words, while the business's replies stay readable. Text is never searchable and never in events or webhooks.
- **Private by default.** Conversations and Messages have no JSON-LD document, and the default policy never shows
  them to anonymous callers. To let customers read their own threads, tag each Conversation, such as
  `{"name": "participant", "val": "<person id>"}`, and add a policy rule on that tag.
- **A thread's messages**: `query_objects` on Message with `{"isPartOf": {"id": {"equals": "<thread>"}}}`, ordered
  by `[{"dateSent": "asc"}]`, or the Conversation's `hasPart` in GraphQL.
- **Not a chat service.** ObjectsGrid stores messages and sends a `MessageCreated` webhook; push notifications,
  typing indicators and read receipts are the app's, and `dateRead` is the app's to set.

## Questions and answers

A Question is `about` the object asked about (a Product, a Place, an Accommodation, a listing); an Answer's
`parentItem` is its Question. Answers come from other customers (a Person) or from the seller (its Organization).

```json
{"name": [{"at_language": "en", "at_value": "Is it quiet when it boils?"}],
 "about": {"at_id": "https://apis.objectsgrid.com/products/<kettle>"},
 "author": {"at_id": "https://apis.objectsgrid.com/persons/<shopper>"}}
```

- **The answers** of a Question are listed from Answer, `{"parentItem": {"id": {"equals": "<question>"}}}`, or read
  as its `suggestedAnswer` in GraphQL: never write `suggestedAnswer`. Patch the Question's `acceptedAnswer` to the one
  chosen.
- **Votes** are `upvoteCount` and `downvoteCount`, which the app patches; who voted isn't stored.
- **Moderation**: tag a Question or Answer `{"name": "visibility", "val": "public"}` once approved, and a new
  account's default policy shows anonymous visitors only those.
- `QuestionCreated` and `AnswerCreated` webhooks tell the team a question is waiting.
- An FAQ the business writes itself isn't this: it is page content.

## Wishlists and lists

An ItemList's entries (`itemListElement`) each have a `position` and an `item`, a Reference to any object.

```json
{"name": [{"at_language": "en", "at_value": "Wishlist"}],
 "author": {"at_id": "https://apis.objectsgrid.com/persons/<shopper>"},
 "tags": [{"name": "list-type", "val": "wishlist"}],
 "itemListElement": [{"position": 1, "item": {"at_id": "https://apis.objectsgrid.com/products/<kettle>"},
                      "dateAdded": "2026-12-03T10:00:00Z"}]}
```

- **A wishlist** is an ItemList tagged `list-type` = `wishlist` with the shopper as `author`: Schema.org has no
  wishlist type. A shopper's lists: `{"author": {"id": {"equals": "<shopper>"}}}`.
- **The business's own lists** ("Staff picks", "Top 10 in Lyon") have its Organization as `author`; tagged
  `visibility` = `public`, the site reads them with its public API key.
- `numberOfItems` is set by ObjectsGrid. GraphQL reads a list with the objects it lists in one request.
- A wishlist has no prices and never checks out: "move to cart" is the app adding a line to a Cart.

## Worked example: a guest asks the hotel a question

1. The guest's app creates a Conversation tagged `participant` = the guest's Person id, then a Message with the
   guest as `sender`.
2. The hotel's backend receives the `MessageCreated` webhook (with no text in it) and notifies the front desk.
3. Staff read the thread with `query_objects` on Message, and reply with a Message whose `sender` is the hotel's
   Organization.
4. If the guest later asks to be forgotten, erasing their Person erases their messages' text; the hotel's replies
   stay.
