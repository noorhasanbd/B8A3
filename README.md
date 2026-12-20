# EventHive: Database Design and SQL Queries

EventHive is an event and ticket booking platform. Organizers create events,
and users book tickets for events run by other people. This project contains
the PostgreSQL database design and four SQL reports that answer questions an
organizer would ask: which events have never been booked, and how much the
popular events have earned.

## Tables

- **users**: id, name, unique email, hashed password, role (`attendee` by default, or `organizer`).
- **events**: id, title, description, category, date, location, total_seats, available_seats, price, organizer_id.
- **bookings**: id, event_id, attendee_id, tickets_booked, total_price, status (`confirmed` by default, or `cancelled`).

All three tables have an `id` primary key and automatically filled `created_at` and `updated_at` timestamps. A trigger refreshes `updated_at` whenever a row changes.

## Relationships

| Relationship | Forward | Reverse | Foreign key |
|---|---|---|---|
| User organizes events | 1:N | N:1 | `events.organizer_id` -> `users.id` |
| User makes bookings | 1:N | N:1 | `bookings.attendee_id` -> `users.id` |
| Event receives bookings | 1:N | N:1 | `bookings.event_id` -> `events.id` |

Attendance is many-to-many: a user can attend many events, and an event can have many attendees. This is resolved through the `bookings` table, which sits between `users` and `events`.

## Business rules

- Capacity must be positive. Available seats stay between 0 and total seats.
- Price can be zero but never negative. Money is stored as `NUMERIC(10,2)`.
- A booking reserves at least one ticket. A user can book the same event more than once.
- A booking's `total_price` is saved at booking time, so later price changes do not alter earlier totals.
- Cancelled bookings stay in the history but are excluded from ticket sales and revenue.

## Files

| File | Purpose |
|---|---|
| `schema.sql` | Creates the tables, constraints, and `updated_at` trigger |
| `seed.sql` | Loads the sample data |
| `queries.sql` | The four SQL reports |
| `erd.png` | Entity relationship diagram |

Run them in this order: `schema.sql`, then `seed.sql`, then `queries.sql`.

## Queries

1. **Booking history**: every booking, including cancelled ones, using `INNER JOIN` across all three tables.
2. **Events with no booking history**: `NOT EXISTS`. An event with only cancelled bookings still has history.
3. **Available tech events**: tech events with seats left, starting on or after 2027-02-01 09:00 (Dhaka).
4. **Ticket sales and revenue**: events with more than two confirmed bookings, using `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM`.
