# Bus Schedule Database Design

## Overview

This database stores bus route and schedule data for the CyRide bus schedule mobile app. It is hosted on **Azure SQL** and uses a lean schema designed to minimize redundant data while remaining easy to query.

---

## Technology

| Property | Value |
|---|---|
| Database | Azure SQL (Microsoft SQL Server) |
| Backend | Go (Gin framework) |
| Auth | JWT |

---

## Schema

### `routes`
Stores each bus route.

```sql
CREATE TABLE routes (
    id          INT PRIMARY KEY IDENTITY(1,1),
    name        NVARCHAR(100) NOT NULL,
    origin      NVARCHAR(255) NOT NULL,
    destination NVARCHAR(255) NOT NULL
);
```

| Column | Type | Description |
|---|---|---|
| `id` | `INT` | Auto-incrementing primary key |
| `name` | `NVARCHAR(100)` | Route name e.g. `#1 Red West & South` |
| `origin` | `NVARCHAR(255)` | First stop on the route |
| `destination` | `NVARCHAR(255)` | Last stop on the route |

---

### `stops`
Stores individual bus stops. Stops are global and can be shared across multiple routes.

```sql
CREATE TABLE stops (
    id   INT PRIMARY KEY IDENTITY(1,1),
    name NVARCHAR(255) NOT NULL
);
```

| Column | Type | Description |
|---|---|---|
| `id` | `INT` | Auto-incrementing primary key |
| `name` | `NVARCHAR(255)` | Stop name e.g. `North Grand Mall` |

---

### `route_stops`
Links stops to routes, defines their order, and stores the time offset from the first stop. This avoids storing a departure time for every stop on every trip.

```sql
CREATE TABLE route_stops (
    route_id       INT NOT NULL REFERENCES routes(id),
    stop_id        INT NOT NULL REFERENCES stops(id),
    sequence       INT NOT NULL,
    offset_minutes INT NOT NULL DEFAULT 0,
    PRIMARY KEY (route_id, stop_id)
);
```

| Column | Type | Description |
|---|---|---|
| `route_id` | `INT` | Foreign key to `routes` |
| `stop_id` | `INT` | Foreign key to `stops` |
| `sequence` | `INT` | Order of the stop along the route (1 = first) |
| `offset_minutes` | `INT` | Minutes after the first stop's departure that the bus arrives at this stop |

**Example — Route #1 Red West & South:**

| Stop | Sequence | Offset (mins) |
|---|---|---|
| North Grand Mall | 1 | 0 |
| Mary Greeley Hospital | 2 | 6 |
| City Hall | 3 | 13 |
| Lincoln Way & Beach | 4 | 20 |
| Student Services | 5 | 25 |
| Lincoln Way & Marshall | 6 | 29 |
| Ames Middle School | 7 | 35 |

---

### `trips`
Stores one row per departure from the **first stop** of a route. Arrival times at all other stops are calculated by adding `offset_minutes` from `route_stops`.

```sql
CREATE TABLE trips (
    id             INT PRIMARY KEY IDENTITY(1,1),
    route_id       INT NOT NULL REFERENCES routes(id),
    departure_time TIME NOT NULL,
    days_of_week   NVARCHAR(50) NOT NULL,
    is_active      BIT DEFAULT 1
);
```

| Column | Type | Description |
|---|---|---|
| `id` | `INT` | Auto-incrementing primary key |
| `route_id` | `INT` | Foreign key to `routes` |
| `departure_time` | `TIME` | Departure time from the first stop in 24-hour format |
| `days_of_week` | `NVARCHAR(50)` | Comma-separated days e.g. `MON,TUE,WED,THU,FRI` |
| `is_active` | `BIT` | `1` = active, `0` = disabled. Used to deactivate trips without deleting them |

---

### `users`
Stores registered app users.

```sql
CREATE TABLE users (
    id            UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    email         NVARCHAR(255) NOT NULL UNIQUE,
    password_hash NVARCHAR(255) NOT NULL,
    created_at    DATETIME2 DEFAULT GETUTCDATE()
);
```

| Column | Type | Description |
|---|---|---|
| `id` | `UNIQUEIDENTIFIER` | Auto-generated UUID primary key |
| `email` | `NVARCHAR(255)` | Unique user email address |
| `password_hash` | `NVARCHAR(255)` | Bcrypt hashed password — plain text passwords are never stored |
| `created_at` | `DATETIME2` | Timestamp of when the account was created (UTC) |

---

## Entity Relationship Diagram

```
routes ──< route_stops >── stops
  │
  └──< trips
```

- One **route** has many **route_stops**
- One **stop** can belong to many **route_stops** (stops are reusable across routes)
- One **route** has many **trips**

---

## Design Decisions

**Why is `offset_minutes` stored instead of each stop's departure time?**
Storing a departure time for every stop on every trip would create hundreds of redundant rows as more routes are added. Instead, only one row per trip is stored in `trips`, and arrival times at each stop are calculated at query time by adding the stop's `offset_minutes` to the trip's `departure_time`.

**Why is `stops` a separate global table?**
A stop like `City Hall` could appear on multiple routes. By keeping stops in their own table and linking them via `route_stops`, the stop name is stored once and reused rather than duplicated.

**Why does `users` use `UNIQUEIDENTIFIER` instead of `INT`?**
UUIDs are harder to guess than sequential integers, which adds a layer of security — users cannot enumerate other user IDs by incrementing a number in an API request.

---

## Example Query

Get all stop arrival times for a given route and day:

```sql
SELECT
    s.name AS stop_name,
    DATEADD(MINUTE, rs.offset_minutes, t.departure_time) AS arrival_time
FROM trips t
JOIN route_stops rs ON rs.route_id = t.route_id
JOIN stops s ON s.id = rs.stop_id
WHERE t.route_id = 1
  AND t.days_of_week LIKE '%MON%'
ORDER BY t.departure_time, rs.sequence;
```