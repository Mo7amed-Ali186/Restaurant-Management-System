# Restaurant Management API

A Node.js and Express API for booking restaurant tables, placing orders against reservations, tracking inventory and exporting operations data to Excel. MongoDB stores the records; Mongoose references connect reservations, tables, users and menu items.

## From reservation to sales report

1. **Reserve a table.** The [reservation controller](src/modules/reservation/controller/reservation.controller.js) checks for overlapping bookings for the same table before creating a reservation for the signed-in user.
2. **Price an order.** The [order controller](src/modules/Order/controller/Order.controller.js) resolves the reservation’s table, looks up each menu item and calculates the total as the sum of its stored price times the requested quantity. It links the pending order to the reservation and table.
3. **Export the records.** The [report generator](src/modules/reports/controller/report.controller.js) turns order, inventory or reservation records into an ExcelJS workbook. For sales, it resolves menu names, quantities and table numbers before writing the rows.

## Run locally

You need Node.js with npm, a running MongoDB instance and write access to the project directory for report generation. The repository does not pin a Node.js version.

```sh
git clone https://github.com/Mo7amed-Ali186/Restaurant-Management-System.git
cd Restaurant-Management-System
npm ci
```

Create a `config` directory and save the following as **`config/.env`**. Start with a local development database; generate your own JWT signing secret. The server reads this file relative to the project root.

```dotenv
PORT=3000
URI=mongodb://127.0.0.1:27017/restaurant_dev
TOKEN_SIGNATURE=<your-random-local-signing-secret>
BEARER_KEY="Bearer "
SALT_ROUND=12
```

`SALT_ROUND` is the bcrypt cost. With the quoted prefix above, protected requests use `Authorization: Bearer <access-token>`. For local debugging only, the optional `MOOD=DEV` enables additional error details.

```sh
npm start
```

With these settings, the API listens at `http://localhost:3000`. Confirm that the database connection succeeds as well as the HTTP listener starting.

## Selected endpoints

Paths below include their [router mount points](src/bootstrap.js). Login takes `emailOrMobileNumber` and `password`; use the returned `token` in the authorization header.

| Method and path | Route role | Purpose |
| --- | --- | --- |
| `POST /auth/signUp`, `POST /auth/logIn` | Public | Create an account or start a session |
| `POST /table/createTable`, `POST /menu/createMenu` | Admin | Set up dining tables and menu items |
| `GET /menu/getAMI` | User or Admin | List menu items |
| `POST /reservation/createReservation` | User | Book a table for a start and end time |
| `POST /order/createOrder` | User | Create an order using a reservation and menu-item quantities |
| `POST /inventory/createInventory` | Admin | Record inventory stock |
| `POST /report/sales`, `/report/inventory`, `/report/reservation` | Admin | Generate the selected workbook |

**Example: generate a sales workbook.** With a local admin account’s access token in `TOKEN`, run:

```sh
curl -X POST http://localhost:3000/report/sales \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"startDate":"2026-01-01","endDate":"2026-02-01"}'
```

Both date filters are optional. Sales and reservation reports filter on creation time; inventory reports use last update time. The response is JSON containing a message and the server’s **file path**, not a download. Workbooks are written under `Report/Sales/`, `Report/Inventory/` or `Report/Reservation/`.

## Code map

- [`server.js`](server.js) and [`src/bootstrap.js`](src/bootstrap.js): configuration, startup, database connection and routing.
- [`DB/models/`](DB/models): Mongoose schemas for orders, tables, menu items, inventory, reservations and users.
- [`src/modules/`](src/modules): feature routers, Joi request schemas, endpoint role definitions and controllers.
- [`src/middleware/`](src/middleware): authorization and request validation.

**Project status:** Treat this as a local development project, not a production deployment guide. The [package scripts](package.json) include a placeholder `test` command; there is no automated test suite in this repository.
