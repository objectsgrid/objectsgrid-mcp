---
name: objectsgrid-bookings
description: Build appointment booking on ObjectsGrid, with services, staff and their working hours, free slots, appointments that never double-book, classes and events with tickets, memberships and check-ins. Use when an app books haircuts, consultations, repairs, classes or tickets, shows a provider's free times, or records who came in.
---

# Bookings on ObjectsGrid

A booking business is three kinds of object: **what is booked** (a Service, an Event, a Place), **who provides it**
(a Person with an EmployeeRole), and **the booking**, a Reservation. Read each type's fields with `describe_type`
before writing it; for tables and hotel stays, see the objectsgrid-hospitality skill.

## Set up the business

1. **The business**: an Organization, or a Place of a local business kind (`additionalType` `HairSalon`,
   `Dentist`...), with its `address` and `openingHoursSpecification`.
2. **What it offers**: a Service per bookable thing, `name` and `provider` the Organization; its prices are Offers
   whose `itemOffered` is the Service.
3. **The staff**: a Person per staff member, and an EmployeeRole for each, with `employee` the Person, `employer` the
   business, `providesService` the Services, and `workSchedule`, their working hours:

```json
{"employee": {"at_id": "https://apis.objectsgrid.com/persons/<ana>"},
 "employer": {"at_id": "https://apis.objectsgrid.com/places/<salon>"},
 "roleName": [{"at_language": "en", "at_value": "Stylist"}],
 "providesService": [{"at_id": "https://apis.objectsgrid.com/services/<haircut>"}],
 "workSchedule": [{"byDay": ["https://schema.org/Monday", "https://schema.org/Tuesday"],
                   "startTime": "09:00:00", "endTime": "17:00:00",
                   "repeatFrequency": "P1W", "scheduleTimezone": "Europe/Berlin"}]}
```

A Schedule repeats every `repeatFrequency` (`P2W` for every other week), from `startDate` to `endDate`, skipping
the dates in `exceptDate` (holidays). Several Schedules make split shifts.

## Free slots

`find_free_slots` (GraphQL `availableSlots`) gives a provider's working hours less their appointments, as slots of
`duration` between `from` and `to`, at most 31 days apart:

```json
{"provider": "https://apis.objectsgrid.com/persons/<ana>",
 "from": "2027-01-11T00:00:00+01:00", "to": "2027-01-18T00:00:00+01:00", "duration": "PT30M"}
```

Appointments are read from search, seconds behind a write: a slot just booked can still show as free.

## Appointments

An appointment is a Reservation with no `additionalType`: `reservationFor` the Service, `provider` the staff
member, `underName` the customer, and `startTime` and `endTime`:

```json
{"reservationFor": {"at_id": "https://apis.objectsgrid.com/services/<haircut>"},
 "provider": {"at_id": "https://apis.objectsgrid.com/persons/<ana>"},
 "underName": {"at_id": "https://apis.objectsgrid.com/persons/<customer>"},
 "startTime": "2027-01-11T09:00:00+01:00", "endTime": "2027-01-11T09:30:00+01:00",
 "reservationStatus": "https://schema.org/ReservationConfirmed"}
```

- **No double bookings.** Another appointment of the same provider that overlaps is refused with `409`
  `APPOINTMENT_OVERLAPS` (GraphQL `CONFLICT`), also when both arrive at the same moment; the `detail` names the
  Reservation holding the time. So book first, and tell the customer the slot is theirs only when the write
  succeeds; on `409`, show the free slots again.
- **Cancel** by patching `reservationStatus` to `https://schema.org/ReservationCancelled`: that frees the time, and
  the record stays. Deleting frees it too.
- **A staff member's day** is one list: `query_objects` on Reservation with
  `{"AND": [{"provider": {"id": {"equals": "<ana>"}}}, {"startTime": {"gte": "2027-01-11T00:00:00+01:00"}}, {"startTime": {"lt": "2027-01-12T00:00:00+01:00"}}]}`.
- A Reservation is a private record of a customer: it has no JSON-LD document.

## Classes, courses and events

- **An event** (a concert, a talk) is an Event with `name`, `startDate` and `location` a Place; its ticket prices
  are Offers whose `itemOffered` is the Event. `maximumAttendeeCapacity` and `remainingAttendeeCapacity` are the
  app's to keep.
- **A weekly class** is one Event with an `eventSchedule`.
- **A course** is a Course, and each run of it an Event with `additionalType` `CourseInstance`, `instanceOf` the
  Course, `courseSchedule` its sessions and `instructor`.
- **A ticket** is a Reservation with `additionalType` `EventReservation`, `reservationFor` the Event; its tickets and
  seats are in `reservedTicket`. Event bookings aren't checked for capacity or overlaps: the app counts.

## Memberships and check-ins

- **A membership** (a gym, a club) is a ProgramMembership: `member` the Person, `hostingOrganization`, the
  `membershipNumber`, `validFrom` and `validThrough`. A Reservation made with it names it in
  `programMembershipUsed`.
- **A check-in** is a CheckInAction: `agent` who came in, `object` what admitted them (a ProgramMembership or a
  Reservation), `location`. A ticket admits once: a second completed check-in of the same Reservation is refused
  with `409` `TICKET_ALREADY_USED`, naming the first. A membership admits again and again. Record a refused entry
  with `actionStatus` `https://schema.org/FailedActionStatus` and the reason in `error`. Check-ins can't be
  changed: delete a mistake, which frees the ticket.

## Worked example: book a 30-minute haircut on Monday

1. `query_objects` on EmployeeRole with `{"providesService": {"some": {"id": {"equals": "<haircut>"}}}}` gives the
   stylists who cut hair.
2. `find_free_slots` for each, from Monday 00:00 to Tuesday 00:00, `PT30M`; offer the customer the union.
3. The customer picks 10:00 with Ana: `create_objects` a Reservation of the Service, `provider` Ana, 10:00 to 10:30.
4. On `409` `APPOINTMENT_OVERLAPS`, someone took it a moment ago: `find_free_slots` again and offer the next ones.
5. On the day, the front desk records a CheckInAction with the Reservation as `object`.
