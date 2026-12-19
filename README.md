# EventHive Event Booking Database

## Project Overview
EventHive is a PostgreSQL database project for an event and ticket booking platform.
It stores users, events and bookings and answers practical questions such as which events have never received a booking, which tech events still have seats and how much each popular event has earned.

The project shows relational design (primary keys, foreign keys, constraints) together with the four core SQL query types: joins, existence checks, filtering and grouping.

## Design Considerations
- The database has three tables: `users`, `events` and `bookings`.
- One user can book the same event more than once and one event can be booked by many users.
- Roles and booking statuses use PostgreSQL ENUM types (`user_role`, `booking_status`), so only the allowed values can be stored.
- A booking keeps its total price as it was at the time of booking. A later change to an event's ticket price does not change old bookings.
- The number of available seats always stays between zero and the total number of seats (inclusive).
- An organizer can book tickets for events run by someone else, but not for their own events (enforced by a trigger).
- Cancelling a booking keeps the record in the history. Cancelled bookings are excluded from ticket sales and revenue.
- Passwords are stored as hashes, never as plain text.
- Every table has `created_at` and `updated_at` timestamps that fill in automatically, and `updated_at` is refreshed on every update by a trigger.
- SQL keywords are written in UPPERCASE and every table has a short alias to keep the queries readable.

## Database Tables

### Users Table
Stores the people who use the platform.

Attributes:
- `id` (Primary Key, auto-generated)
- `name` (required)
- `email` (Unique, required)
- `password` (required, hashed)
- `role` (`attendee` or `organizer`, default `attendee`)
- `created_at`, `updated_at`

### Events Table
Stores the events that organizers run.

Attributes:
- `id` (Primary Key, auto-generated)
- `title` (required, not unique because different events can share a title)
- `description` (required)
- `category` (required)
- `date` (required, date and time with time zone)
- `location` (required)
- `total_seats` (greater than 0)
- `available_seats` (between 0 and `total_seats`, starts equal to `total_seats`)
- `price` (0 or more, two decimal places)
- `organizer_id` (Foreign Key referencing Users)
- `created_at`, `updated_at`

### Bookings Table
Stores every time a user books tickets for an event. It links users and events.

Attributes:
- `id` (Primary Key, auto-generated)
- `event_id` (Foreign Key referencing Events)
- `attendee_id` (Foreign Key referencing Users)
- `tickets_booked` (at least 1)
- `total_price` (0 or more, fixed at booking time: tickets x price)
- `status` (`confirmed` or `cancelled`, default `confirmed`)
- `created_at`, `updated_at`

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
| --- | --- | --- | --- |
| User organizes Events | 1:N | N:1 | An organizer can run zero or more events. Each event has one organizer. |
| User makes Bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event receives Bookings | 1:N | N:1 | An event can have zero or more bookings. Each booking is for one event. |
| Users ↔ Events (attendance) | M:N | M:N | A user can attend many events and an event can have many attendees. The `bookings` table sits in the middle and holds the extra data such as tickets, total price and status. |

## ERD
[EventHive ERD]( https://tinyurl.com/bdf22nt9)

## queries.sql Explanation
All four queries are written in the `queries.sql` file, in order and each one is labelled with a comment.

### Query 1: INNER JOIN
**Requirement:**
Show every booking with the attendee's name and the event's title, including cancelled bookings, ordered by booking ID.

**Explanation:**
The `bookings` table is joined to `users` through `attendee_id` and to `events` through `event_id`, both with `INNER JOIN`.
Every booking has a valid user and a valid event because of the foreign keys, so no booking is lost.
Confirmed and cancelled bookings both appear and `ORDER BY` booking ID gives the required order.

### Query 2: NOT EXISTS
**Requirement:**
Find events that have never received a booking.

**Explanation:**
For each event, the inner `SELECT` looks for any row in `bookings` that points to it.
`NOT EXISTS` keeps the event only when that search finds nothing.
An event whose only bookings were cancelled still has booking history, so it is not listed.

### Query 3: WHERE
**Requirement:**
List tech events that still have at least one available seat and start on or after 1 February 2027 at 09:00 in Dhaka.

**Explanation:**
Three conditions are joined with `AND`: the category is `tech`, `available_seats` is at least 1 and the event date is on or after `2027-02-01 09:00:00+06` (the cutoff time itself is included).
An event that is fully booked is filtered out.
The result is sorted by start time, then by event ID.

### Query 4: GROUP BY and HAVING
**Requirement:**
Find events with more than two confirmed bookings and show how many confirmed bookings, tickets sold and revenue each has.

**Explanation:**
`WHERE` removes cancelled bookings before the grouping happens, because `WHERE` filters rows.
`GROUP BY` event ID and title makes one group per event, which keeps two events with the same title separate.
`HAVING COUNT(...) > 2` then removes groups with two or fewer confirmed bookings, because `HAVING` filters groups after `COUNT` and `SUM` are calculated.
The result is sorted by revenue (highest first), then by event ID.

## Key Features
- Clean three-table design with proper keys and constraints
- Booking total stored as a price snapshot at booking time
- Use of `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT` and `SUM`
- Queries tested in PostgreSQL against the sample dataset (5 users, 7 events, 15 bookings); column names, row order and values match the expected results

## Viva Video
Question 1 & 2:https://drive.google.com/file/d/1HuYFgjUav_Pr9dlI9NCv9obizfM_NHaL/view?usp=sharing
Question 3 & 4:https://drive.google.com/file/d/1V1LhKy-aKNx3FXpmeHc3IPn4TTtrOCRm/view?usp=sharing
PASTE_YOUR_VIDEO_LINK_HERE

## Conclusion
EventHive shows how an event booking platform can be modelled with three related tables and queried with joins, existence checks, filters and grouped reports.
