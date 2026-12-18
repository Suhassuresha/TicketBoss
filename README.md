# TicketBoss

A small Node.js and Express API that demonstrates event seat reservations, cancellation, partner lookups, and optimistic version checks. The demo starts with one in-memory event of 500 seats.

## What it demonstrates

- Create reservations for 1–10 seats and reject invalid or unavailable requests.
- Track an event version and return `409 Conflict` when a reservation cannot be applied.
- Cancel a reservation and return its seats to the available pool.
- List active reservations and totals for a partner.

> **Scope:** This is a single-process learning project. Its data lives in memory and resets on restart. It does not provide durable storage or coordination across multiple server instances, so it is not a production ticketing system.

## Run locally

Requirements: Node.js and npm.

```bash
git clone https://github.com/Suhassuresha/TicketBoss.git
cd TicketBoss
npm install
node app.js
```

The API listens at `http://localhost:3000`.

## API

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/hello` | Health-style greeting |
| `GET` | `/event` | Current event and seat counts |
| `POST` | `/reservations` | Reserve seats |
| `GET` | `/reservations/:partnerId` | Active reservations for a partner |
| `DELETE` | `/reservations/:reservationId` | Cancel a reservation |

### Reserve seats

```bash
curl -X POST http://localhost:3000/reservations \
  -H 'Content-Type: application/json' \
  -d '{"partnerId":"partner-1","seats":3}'
```

A successful request returns `201` with a reservation ID. Invalid input returns `400`; a request that cannot be fulfilled returns `409`.

### Read event availability

```bash
curl http://localhost:3000/event
```

### Cancel a reservation

```bash
curl -X DELETE http://localhost:3000/reservations/RESERVATION_ID
```

Cancellation returns `204` when it succeeds and `404` when the reservation is missing or already cancelled.

## Concurrency example

With the server running, execute `node concurrent-test.js` in another terminal. The script sends 20 simultaneous requests for five seats and checks that the final available-seat count matches the accepted reservations. It is a small demonstration against the local in-memory server, not a load or multi-process safety guarantee.

## Implementation

- Express handles JSON requests and routes.
- `uuid` creates reservation IDs.
- An in-memory object stores the event; a `Map` stores reservations.

## License

See the repository license file, if present.
