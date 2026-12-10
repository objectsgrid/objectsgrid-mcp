---
name: objectsgrid-hospitality
description: Build restaurant and lodging apps on ObjectsGrid, with menus, sections and dishes with diets, allergens and nutrition, table reservations, hotel rooms and apartments, nightly prices, and stays that never double-book. Use when an app manages a restaurant's menu or tables, a hotel, B&B or holiday rental's rooms and bookings, or publishes menus for Google.
---

# Hospitality on ObjectsGrid

Restaurants and lodging are Places of a kind (`additionalType`), what they serve or let, and Reservations. Read each
type's fields with `describe_type` before writing it; for appointments and check-ins, see the objectsgrid-bookings
skill.

## Restaurants

A restaurant is a Place of a FoodEstablishment kind (`Restaurant`, `CafeOrCoffeeShop`, `BarOrPub`, `Bakery`,
`FastFoodRestaurant`...) that lists its menus in `hasMenu`. A Menu has MenuSections (`partOfMenu`), a section has
MenuItems (`partOfMenuSection`), and `position` orders both. Create the Menu, then its sections, then the dishes, then
point the restaurant's `hasMenu` to the Menu:

```json
{"name": [{"at_language": "en", "at_value": "Onion soup"}, {"at_language": "fr", "at_value": "Soupe à l'oignon"}],
 "partOfMenuSection": {"at_id": "https://apis.objectsgrid.com/menusections/<starters>"}, "position": 1,
 "suitableForDiet": ["https://schema.org/VegetarianDiet"],
 "allergens": ["Gluten", "Milk", "Celery"],
 "nutrition": {"calories": "420 kcal", "servingSize": "300 g"}}
```

- **Diets** are Schema.org's RestrictedDiet values: `VeganDiet`, `VegetarianDiet`, `GlutenFreeDiet`, `HalalDiet`,
  `KosherDiet`, `LowLactoseDiet`...
- **Allergens** are the EU's 14: `Gluten`, `Crustaceans`, `Eggs`, `Fish`, `Peanuts`, `Soybeans`, `Milk`, `Nuts`,
  `Celery`, `Mustard`, `SesameSeeds`, `SulphurDioxideAndSulphites`, `Lupin`, `Molluscs`. Dishes without one:
  `{"NOT": [{"allergens": {"has": "Peanuts"}}]}`.
- **Prices** are Offers whose `itemOffered` is the MenuItem; `availability` `https://schema.org/SoldOut` marks it
  sold out. Takeaway and delivery use Carts of those Offers (objectsgrid-commerce).
- **Read a whole menu** in one GraphQL request:
  `menu(id: "<dinner>") { name { at_value } hasMenuSection(orderBy: [{position: asc}]) { items { name { at_value } hasMenuItem { items { name { at_value } allergens offers { items { price priceCurrency } } } } } } }`.
- **For Google**, `get_json_ld` on the Menu gives the Schema.org document with its sections and dishes, for the
  restaurant's page.
- **A table** is a Reservation with `additionalType` `FoodEstablishmentReservation`, `reservationFor` the
  restaurant, `startTime` and `partySize`. Tables aren't checked for overlaps: the app keeps its seating plan.

## Lodging

A hotel, B&B, campsite or holiday rental is three things:

1. **The property**: a Place of a lodging kind (`Hotel`, `Motel`, `Hostel`, `BedAndBreakfast`, `Campground`,
   `Resort`, `VacationRental`, `LodgingBusiness`), with `checkinTime`, `checkoutTime`, `numberOfRooms`, `starRating`,
   `petsAllowed` and `amenityFeature`. Other kinds of Place refuse those fields.
2. **What it lets**: an Accommodation per room, suite, apartment or pitch, `containedInPlace` the property, with
   `additionalType` (`HotelRoom`, `Suite`, `Apartment`...), `occupancy` and `bed`:

```json
{"name": [{"at_language": "en", "at_value": "Deluxe double"}], "additionalType": "HotelRoom",
 "occupancy": {"value": 2, "unitCode": "C62"}, "bed": [{"typeOfBed": "Queen", "numberOfBeds": 1}],
 "containedInPlace": {"at_id": "https://apis.objectsgrid.com/places/<hotel>"}}
```

3. **The stays**: Reservations with `additionalType` `LodgingReservation`, `reservationFor` the Accommodation,
   `checkinTime` and `checkoutTime` (date-times; `startTime` and `endTime` are refused), `numAdults`,
   `numChildren`.

- **No double bookings.** A stay of the same Accommodation that overlaps another is refused with `409`
  `STAY_OVERLAPS`, its `detail` naming the Reservation that holds the dates. Checking out and in on the same day
  doesn't overlap. `reservationStatus` `https://schema.org/ReservationCancelled` frees the nights.
- **Prices per night** are Offers of the Accommodation with a `priceSpecification` whose `unitCode` is `DAY`; a
  season is an Offer's `validFrom` and `validThrough`.
- **Selling by category** ("a Deluxe double", not room 214): either book the room itself and assign it at booking,
  which the platform checks, or book the property with `lodgingUnitType` "Deluxe double", which isn't checked: keep
  the free count in the Offer's `inventoryLevel` and assign a room at check-in.
- **Finding rooms**: `query_objects` on Accommodation with
  `{"AND": [{"containedInPlace": {"id": {"equals": "<hotel>"}}}, {"occupancy": {"value": {"gte": 3}}}]}`.

## Worked example: book two nights in a double room

1. `query_objects` on Accommodation in the hotel with `occupancy` of at least 2.
2. For each, `query_objects` on Reservation with `reservationFor` that room and `checkinTime` before the guest's
   check-out, to drop rooms already taken (search lags a few seconds behind writes).
3. `create_objects` a LodgingReservation for the chosen room, Jan 10 15:00 to Jan 12 11:00, `underName` the guest.
4. On `409` `STAY_OVERLAPS`, the room went meanwhile: try the next one. The guest's booking is confirmed only when the
   write succeeds.
