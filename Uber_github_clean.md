# Uber — Complete System Design

---

## 🚗 What is Uber?

Uber is a ride-sharing platform that connects passengers with drivers who offer transportation services in personal vehicles. It allows users to book rides on-demand from their smartphones, matching them with a nearby driver who will take them from their location to their desired destination.

The core challenge is **real-time, location-aware matching at massive scale** — connecting the right rider with the right driver, quickly, reliably, and fairly, across millions of concurrent users in hundreds of cities worldwide.

---

## 📋 Functional Requirements

### Core Requirements

1. Riders should be able to input a start location and a destination and get a fare estimate.

2. Riders should be able to request a ride based on the estimated fare.

3. Upon request, riders should be matched with a driver who is nearby and available.

4. Drivers should be able to accept/decline a request and navigate to pickup/drop-off.

### Below the line (out of scope)

- Riders rating rides and drivers post-trip

- Drivers rating passengers

- Scheduling rides in advance

- Different ride categories (X, XL, Comfort, Black)

- Surge pricing algorithms

- Payment processing

- Driver onboarding and verification

- Trip history and receipts

- Split fare between riders

- Multi-stop rides

> 💡 **Interview tip:** Listing out-of-scope items shows product thinking and gives your interviewer a chance to reprioritize. If additional features are not coming to you quickly, don't waste time — move on.

---

## ⚡ Non-Functional Requirements

### Core Requirements

1. **Low Latency Matching:** The system should match a rider with a driver in under 1 minute or return a failure. From the rider's perspective, every second of waiting feels like an eternity.

2. **Strong Consistency in Ride Matching:** A driver must NEVER be assigned multiple rides simultaneously. This is not an "eventual consistency is fine" situation — double-booking a driver creates a terrible experience for everyone involved.

3. **High Throughput:** The system must handle massive spikes during peak hours, special events, and holidays (e.g., 100K ride requests from the same metropolitan area during New Year's Eve).

4. **High Availability:** The system should target 99.99% uptime. When people need rides (late at night, during emergencies, in unfamiliar cities), the system must be there.

5. **Location Accuracy:** Driver locations must be fresh enough (within seconds) to make good matching decisions. Stale location data leads to poor matches, longer pickup times, and unhappy riders.

### Below the line (out of scope)

- Security and privacy compliance (GDPR, data encryption)

- Redundancy and failover mechanisms (assume standard cloud HA)

- Monitoring, logging, and alerting infrastructure

- CI/CD pipelines and deployment strategies

- Cost optimization

> 🧠 **Why strong consistency for matching?** Unlike the Facebook Live Comments system where eventual consistency was fine (a viewer seeing a comment late is a minor inconvenience), double-booking a driver on Uber is a critical failure. A driver can't pick up two riders at once. This means we need distributed locks and careful coordination — very different from the AP approach in the comments system.

> 🧠 **Why < 1 minute for matching?** Uber's internal data shows that match times over 60 seconds lead to significant rider cancellation rates. Every 10 seconds of waiting increases cancellation probability. The system should aim for < 15 seconds for typical matches, with 1 minute as the hard failure boundary.

---

## 🔢 Capacity Estimation (Back-of-the-Envelope)

### Assumptions

- 100 million registered riders globally

- 10 million registered drivers globally

- ~2 million drivers online at peak

- ~500K concurrent ride requests at peak

- Average ride duration: 15 minutes

- Driver location update frequency: every 5 seconds

- Operating in 500+ cities worldwide

### Location Update Throughput

- 2M online drivers × 1 update every 5 seconds = **400K location updates/sec**

- Each update: ~100 bytes (driverId, lat, long, timestamp, status) = **40 MB/sec** of location data

- This is enormous write throughput that traditional databases cannot handle cost-effectively

### Ride Request Throughput

- 500K concurrent rides / 15 min average = **~555 new ride requests/sec** globally

- During peak events (New Year's Eve in NYC): could spike to **10K+ requests/sec** from a single metro area

- Each request triggers: fare calculation, matching algorithm, driver notification, acceptance flow

### Matching Throughput

- Each match attempt may query 10-50 nearby drivers

- 555 matches/sec × 25 avg drivers queried = **~14K proximity queries/sec**

- Each proximity query must return results in < 50ms to stay within our latency budget

### Storage

- Ride records: 555/sec × 86400 sec/day × 500 bytes = **~24 GB/day** of ride data

- Fare estimates: higher volume (many estimates never become rides) — maybe 5x ride volume = **~120 GB/day**

- Driver locations: ephemeral, in-memory only — no durable storage needed for real-time positions

> 💡 **Key insight from the math:** The **location update volume** (400K writes/sec) dwarfs everything else. This single requirement drives our most important architectural decision — we need a specialized in-memory geospatial store for locations, not a traditional database.

---

## 🏗️ Core Entities

### 1. Rider

A user who requests rides on the platform.

- `riderId` — string, UUID

- `name` — string

- `email` — string

- `phone` — string

- `paymentMethods` — array of payment method references

- `rating` — float (out of scope but worth mentioning)

Owned by the User/Identity service. We reference `riderId` from the JWT.

### 2. Driver

A user registered as a driver on the platform.

- `driverId` — string, UUID

- `name` — string

- `phone` — string

- `vehicleInfo` — object (make, model, year, color, licensePlate)

- `status` — enum: `OFFLINE`, `AVAILABLE`, `BUSY`, `ON_TRIP`

- `rating` — float

### 3. Fare

An estimated fare for a potential ride. Created when a rider searches for a destination. May or may not become a ride.

- `fareId` — string, UUID

- `riderId` — string

- `pickupLocation` — object (lat, long, address)

- `destination` — object (lat, long, address)

- `estimatedPrice` — decimal (cents to avoid floating point issues)

- `estimatedDuration` — integer (seconds)

- `estimatedDistance` — integer (meters)

- `surgeMultiplier` — float (1.0 = no surge)

- `expiresAt` — timestamp (fare estimates are time-limited, typically 5 minutes)

- `createdAt` — timestamp

> 🧠 **Why separate Fare from Ride?** A fare estimate is speculative — the rider may never request the ride. Keeping it separate means our Ride table only contains actual rides, making it cleaner for analytics, billing, and operational queries. It also allows us to expire old fare estimates without affecting ride records. That said, combining them into one entity with a status field is also valid — there's no single right answer here.

> ⚠️ **Security note on Fare:** The `estimatedPrice` is stored server-side and referenced by `fareId`. We NEVER accept a fare amount from the client. If we did, a malicious user could modify the request to pay \$0 for a ride. The client sends `fareId`, and the server looks up the price.

### 4. Ride

Represents an actual ride from request to completion.

- `rideId` — string, UUID

- `riderId` — string

- `driverId` — string (null until matched)

- `fareId` — string (reference to the accepted fare estimate)

- `status` — enum: `REQUESTED`, `MATCHING`, `DRIVER_ASSIGNED`, `DRIVER_EN_ROUTE`, `ARRIVED`, `IN_PROGRESS`, `COMPLETED`, `CANCELLED`

- `pickupLocation` — object (lat, long, address)

- `destination` — object (lat, long, address)

- `actualPrice` — decimal (may differ from estimate due to route changes, tolls, etc.)

- `requestedAt` — timestamp

- `matchedAt` — timestamp

- `pickupAt` — timestamp

- `dropoffAt` — timestamp

- `cancelledAt` — timestamp (null if not cancelled)

- `cancellationReason` — string (null if not cancelled)

> 🧠 **Ride status state machine:** The status field follows a strict state machine. Valid transitions are:

> - `REQUESTED` → `MATCHING` → `DRIVER_ASSIGNED` → `DRIVER_EN_ROUTE` → `ARRIVED` → `IN_PROGRESS` → `COMPLETED`

> - Any state before `IN_PROGRESS` → `CANCELLED`

> - Invalid transitions (e.g., `COMPLETED` → `REQUESTED`) should be rejected by the service.

### 5. Location (Ephemeral)

Real-time location of drivers. Stored in Redis, NOT in a traditional database.

- `driverId` — string (the key)

- `latitude` — float

- `longitude` — float

- `timestamp` — epoch milliseconds

- `heading` — float (degrees, 0-360)

- `speed` — float (km/h)

This entity is ephemeral by design. It exists only in Redis and is overwritten every time the driver sends a new location update. There is no history — we only care about where the driver is RIGHT NOW.

---

## 🔌 API Design

### 1. Get Fare Estimate

```
POST /api/v1/fares

Authorization: Bearer <JWT>

Content-Type: application/json
```

**Request Body:**

```json
{

"pickupLocation": {

"latitude": 40.7128,

"longitude": -74.0060

},

"destination": {

"latitude": 40.7580,

"longitude": -73.9855

}

}
```

**Response: 201 Created**

```json
{

"fareId": "fare_abc123",

"riderId": "rider_xyz",

"pickupLocation": { "..." : "..." },

"destination": { "..." : "..." },

"estimatedPrice": 2450,

"estimatedDuration": 960,

"estimatedDistance": 7200,

"surgeMultiplier": 1.2,

"expiresAt": 1679900300000,

"createdAt": 1679900000000

}
```

**Why POST and not GET?** We are creating a new Fare entity in the database. The fare estimate has an ID, an expiration, and is persisted. This is a resource creation, not a read. Additionally, we send location data in the body, which is awkward in GET query params.

**Error Responses:**

- `400` — invalid coordinates (lat outside -90 to 90, long outside -180 to 180)

- `401` — invalid or expired JWT

- `422` — pickup and destination are the same, or no route exists between them

- `503` — third-party mapping service unavailable

> 🧠 **Price is in cents (integer), not dollars (float).** Floating point arithmetic causes rounding errors. \$24.50 is stored as `2450` cents. This is standard practice in financial systems.

### 2. Request a Ride

```
POST /api/v1/rides

Authorization: Bearer <JWT>

Content-Type: application/json
```

**Request Body:**

```json
{

"fareId": "fare_abc123"

}
```

**Response: 201 Created**

```json
{

"rideId": "ride_def456",

"riderId": "rider_xyz",

"fareId": "fare_abc123",

"status": "MATCHING",

"pickupLocation": { "..." : "..." },

"destination": { "..." : "..." },

"estimatedPrice": 2450,

"requestedAt": 1679900010000

}
```

**Design decisions:**

- The client sends ONLY the `fareId`. The server looks up all ride details (pickup, destination, price) from the Fare entity. This prevents tampering.

- The server validates that the fare has not expired (`expiresAt > now()`). Expired fares return `410 Gone`.

- The server validates that the rider does not already have an active ride. One rider, one active ride at a time.

- Upon creation, the ride status is set to `MATCHING` and the matching workflow is triggered asynchronously.

**Error Responses:**

- `400` — missing fareId

- `401` — unauthorized

- `404` — fareId not found

- `409` — rider already has an active ride

- `410` — fare estimate has expired

- `429` — rate limited (prevent spamming ride requests)

### 3. Update Driver Location

```
POST /api/v1/drivers/location

Authorization: Bearer <JWT>

Content-Type: application/json
```

**Request Body:**

```json
{

"latitude": 40.7138,

"longitude": -74.0050,

"heading": 45.0,

"speed": 32.5

}
```

**Response: 200 OK**

```json
{

"status": "ok"

}
```

**Design decisions:**

- `driverId` is extracted from the JWT — never from the request body. This prevents location spoofing.

- `timestamp` is generated server-side — never from the client. Client clocks are unreliable and can be manipulated.

- This endpoint is called very frequently (every 3-10 seconds per driver). It must be extremely lightweight — minimal processing, no database writes (goes to Redis only).

- We validate coordinates are within reasonable bounds. Coordinates in the ocean or at (0,0) are rejected.

- The endpoint is idempotent — duplicate updates are harmless since each overwrites the previous.

> ⚠️ **Security emphasis:** Three things should NEVER come from the client: `userId` (from JWT), `timestamp` (server-generated), and any pricing/fare data (looked up from DB). This is a common interview pitfall — candidates who pass these in request bodies are showing a security anti-pattern.

### 4. Accept or Decline Ride Request

```
PATCH /api/v1/rides/{rideId}

Authorization: Bearer <JWT>

Content-Type: application/json
```

**Request Body:**

```json
{

"action": "ACCEPT"

}
```

**Response: 200 OK**

```json
{

"rideId": "ride_def456",

"status": "DRIVER_ASSIGNED",

"riderId": "rider_xyz",

"driverId": "driver_abc",

"pickupLocation": { "..." : "..." },

"destination": { "..." : "..." },

"estimatedPrice": 2450

}
```

**Design decisions:**

- `action` is either `ACCEPT` or `DECLINE`. No other values accepted.

- The server validates that this driver is the one who was actually offered this ride (prevents a driver from accepting someone else's ride offer).

- The server validates the ride is still in `DRIVER_ASSIGNED` status (the offer hasn't expired).

- On `ACCEPT`: ride status transitions to `DRIVER_EN_ROUTE`, rider is notified, driver receives navigation details.

- On `DECLINE`: the matching workflow is notified to try the next driver in the ranked list.

**Error Responses:**

- `400` — invalid action

- `401` — unauthorized

- `403` — this driver was not offered this ride

- `404` — ride not found

- `409` — ride is no longer in a state that can be accepted (already accepted by another driver, cancelled, or expired)

### 5. Get Ride Status

```
GET /api/v1/rides/{rideId}

Authorization: Bearer <JWT>
```

**Response: 200 OK**

```json
{

"rideId": "ride_def456",

"status": "DRIVER_EN_ROUTE",

"driverId": "driver_abc",

"driverName": "John",

"vehicleInfo": {

"make": "Toyota",

"model": "Camry",

"color": "Silver",

"licensePlate": "ABC1234"

},

"driverLocation": {

"latitude": 40.7135,

"longitude": -74.0055

},

"estimatedArrival": 180,

"pickupLocation": { "..." : "..." },

"destination": { "..." : "..." }

}
```

This endpoint is used by the rider client to track their ride status and the driver's location. In practice, this would likely use WebSockets or push notifications for real-time updates rather than polling, but the REST endpoint serves as a fallback.

---

## 🏛️ High-Level Design

### Requirement 1: Riders get a fare estimate

**Components:**

1. **Rider Client (iOS/Android)** — The mobile app where riders enter pickup and destination locations.

2. **API Gateway** — Entry point for all client requests. Handles TLS termination, authentication (JWT validation), rate limiting, and routes to the appropriate microservice.

3. **Ride Service** — Manages ride lifecycle, starting with fare estimation. Calls the mapping API, applies pricing model, and persists fare estimates.

4. **Third-Party Mapping API (Google Maps / Mapbox)** — Provides routing, distance, and duration calculations. We don't build our own mapping engine — this is a solved problem.

5. **Database (PostgreSQL)** — Stores Fare and Ride entities durably.

**Flow:**

1. Rider enters pickup location and destination in the app

2. Client sends `POST /api/v1/fares` with coordinates

3. API Gateway validates JWT and rate limits, forwards to Ride Service

4. Ride Service calls the Third-Party Mapping API:

- Gets the optimal route between pickup and destination

- Receives distance (meters) and estimated duration (seconds)

5. Ride Service applies the pricing model:

- `price = baseFare + (distanceRate × distance) + (timeRate × duration) × surgeMultiplier`

- Surge multiplier comes from a separate pricing service (out of scope, but it factors in current demand/supply ratio in the area)

6. Ride Service creates a Fare entity in PostgreSQL with a 5-minute TTL

7. Returns the Fare to the client

**Why PostgreSQL for Fare and Ride data?**

| Requirement | PostgreSQL Capability |
| --- | --- |
| ACID transactions (critical for ride matching consistency) | ✅ Full ACID support |
| Complex queries (join rider, driver, fare, ride) | ✅ Relational joins |
| Ride status state machine (update with WHERE clause) | ✅ Conditional updates |
| Strong consistency | ✅ Default behavior |
| Moderate write volume (~555 rides/sec) | ✅ Easily handled |

Unlike the Live Comments system where we needed DynamoDB for massive write throughput (2M/sec), Uber's ride volume is much lower (hundreds/sec). PostgreSQL's relational capabilities, ACID transactions, and strong consistency are far more valuable here than raw write throughput.

> 🧠 **Why not cache fare estimates in Redis?** Fare estimates are personalized (specific rider, specific route, specific time), short-lived (5 min TTL), and queried exactly once (when the rider requests the ride). There's no cache reuse. PostgreSQL is fine.

---

### Requirement 2: Riders request a ride

Building on the existing components — no new services needed.

**Flow:**

1. Rider reviews the fare estimate and taps "Request Ride"

2. Client sends `POST /api/v1/rides` with `fareId`

3. API Gateway validates JWT and forwards to Ride Service

4. Ride Service:

- a. Looks up the Fare entity by `fareId`

- b. Validates: fare not expired, rider doesn't have an active ride, fare belongs to this rider

- c. Creates a new Ride entity in PostgreSQL with status `MATCHING`

- d. Publishes a ride match request to the Ride Matching Queue (Kafka)

- e. Returns the Ride entity to the client with status `MATCHING`

5. The rider sees a "Finding your driver..." screen

**Database Schema (PostgreSQL):**

```sql
CREATE TABLE fares (

fare_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

rider_id UUID NOT NULL REFERENCES riders(rider_id),

pickup_lat DOUBLE PRECISION NOT NULL,

pickup_long DOUBLE PRECISION NOT NULL,

pickup_address TEXT,

dest_lat DOUBLE PRECISION NOT NULL,

dest_long DOUBLE PRECISION NOT NULL,

dest_address TEXT,

estimated_price_cents INTEGER NOT NULL,

estimated_duration_sec INTEGER NOT NULL,

estimated_distance_meters INTEGER NOT NULL,

surge_multiplier NUMERIC(3,2) DEFAULT 1.00,

expires_at TIMESTAMP NOT NULL,

created_at TIMESTAMP NOT NULL DEFAULT NOW()

);

CREATE INDEX idx_fares_rider ON fares(rider_id);

CREATE INDEX idx_fares_expires ON fares(expires_at);

CREATE TABLE rides (

ride_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

rider_id UUID NOT NULL REFERENCES riders(rider_id),

driver_id UUID REFERENCES drivers(driver_id),

fare_id UUID NOT NULL REFERENCES fares(fare_id),

status VARCHAR(20) NOT NULL DEFAULT 'MATCHING',

pickup_lat DOUBLE PRECISION NOT NULL,

pickup_long DOUBLE PRECISION NOT NULL,

dest_lat DOUBLE PRECISION NOT NULL,

dest_long DOUBLE PRECISION NOT NULL,

actual_price_cents INTEGER,

requested_at TIMESTAMP NOT NULL DEFAULT NOW(),

matched_at TIMESTAMP,

pickup_at TIMESTAMP,

dropoff_at TIMESTAMP,

cancelled_at TIMESTAMP,

cancellation_reason TEXT,

CONSTRAINT valid_status CHECK (status IN (

'REQUESTED', 'MATCHING', 'DRIVER_ASSIGNED',

'DRIVER_EN_ROUTE', 'ARRIVED', 'IN_PROGRESS',

'COMPLETED', 'CANCELLED'

))

);

CREATE INDEX idx_rides_rider ON rides(rider_id, status);

CREATE INDEX idx_rides_driver ON rides(driver_id, status);

CREATE INDEX idx_rides_status ON rides(status);
```

**Why `status` as a VARCHAR with CHECK constraint instead of an enum?**

PostgreSQL enums require `ALTER TYPE` to add new values, which takes an `ACCESS EXCLUSIVE` lock on any table using that type. In a production system under load, this can cause downtime. VARCHAR with a CHECK constraint is more operationally flexible — you can add new values with `ALTER TABLE ... DROP CONSTRAINT / ADD CONSTRAINT` which is much less disruptive.

---

### Requirement 3: Rider is matched with a nearby available driver

This is where the real complexity begins. We need several new components.

**New Components:**

1. **Driver Client (iOS/Android)** — The driver's mobile app that sends location updates and receives ride requests.

2. **Location Service** — Receives location updates from drivers and stores them in Redis. Provides proximity queries to the Ride Matching Service.

3. **Ride Matching Service** — Consumes ride requests from the queue, queries for nearby drivers, ranks them, and orchestrates the offer/accept/decline flow.

4. **Redis (Geospatial)** — In-memory store for real-time driver locations. Handles 400K writes/sec and fast proximity queries.

5. **Ride Matching Queue (Kafka)** — Decouples ride requests from matching, provides durability and scalability.

**Flow:**

1. **Continuously:** Drivers send location updates every 3-10 seconds via `POST /api/v1/drivers/location`

2. Location Service receives the update and writes to Redis using `GEOADD`

3. When a ride request is published to Kafka, the Ride Matching Service consumes it

4. Ride Matching Service queries Redis using `GEOSEARCH` to find available drivers within a radius of the pickup location

5. Matching algorithm ranks the drivers (by proximity, rating, acceptance rate, vehicle type, etc.)

6. Ride Matching Service attempts to match with the top-ranked driver:

- Acquires a distributed lock on the driver (Redis `SET driverId NX EX 10`)

- If lock acquired: sends push notification to driver

- If lock failed: driver is already being offered another ride, skip to next driver

7. Driver receives notification and has 10 seconds to accept or decline

8. On accept: ride status updated to `DRIVER_ASSIGNED`, rider notified

9. On decline or timeout: lock expires, next driver in the list is tried

**Architecture flow:**

```
RIDER CLIENT DRIVER CLIENT

│ │

│ POST /rides │ POST /drivers/location

│ │ (every 3-10 sec)

▼ ▼

┌─────────┐ ┌─────────────┐

│ API │ │ Location │

│ Gateway │ │ Service │

└────┬────┘ └──────┬──────┘

│ │

▼ │ GEOADD

┌──────────┐ Publish to Kafka ┌──────▼──────┐

│ Ride │ ──────────────────────┐ │ Redis │

│ Service │ │ │ (Geospatial) │

└──────────┘ │ └──────▲──────┘

│ │

▼ │ GEOSEARCH

┌──────────────┐ │

│ Kafka │ │

│ (Ride │ │

│ Matching │ │

│ Queue) │ │

└──────┬───────┘ │

│ │

▼ │

┌──────────────┐─────────┘

│ Ride │

│ Matching │──── SET NX EX (locks)

│ Service │ │

└──────┬───────┘ ▼

│ ┌──────────────┐

│ │ Redis │

│ │ (Locks) │

│ └──────────────┘

│ Push notification

▼

┌──────────────┐

│ Notification │

│ Service │

└──────┬───────┘

│ APNs / FCM

▼

DRIVER CLIENT
```

---

### Requirement 4: Drivers accept/decline and navigate

**New Component:**

1. **Notification Service** — Sends real-time push notifications to drivers via APNs (Apple) and FCM (Google). Also responsible for notifying riders of ride status changes.

**Accept Flow:**

1. Ride Matching Service sends push notification to the top-ranked driver via Notification Service

2. Driver receives notification with ride details (pickup location, destination, estimated fare, distance to pickup)

3. Driver taps "Accept" in the app → `PATCH /api/v1/rides/{rideId}` with `action: ACCEPT`

4. API Gateway routes to Ride Service

5. Ride Service:

- a. Validates the driver is the one who was offered this ride

- b. Validates the ride is still in `DRIVER_ASSIGNED` status

- c. Updates ride status to `DRIVER_EN_ROUTE` and sets `driverId`

- d. Updates driver status to `ON_TRIP`

- e. Releases the distributed lock on the driver

- f. Sends push notification to rider: "Your driver John is on the way! Silver Toyota Camry, ABC1234"

6. Driver uses the app's built-in navigation (powered by the same mapping API) to navigate to the pickup location

7. Upon arrival, driver marks "Arrived" → ride status changes to `ARRIVED`

8. Upon pickup, driver starts trip → status changes to `IN_PROGRESS`

9. Upon reaching destination, driver ends trip → status changes to `COMPLETED`

**Decline / Timeout Flow:**

1. If driver taps "Decline" → `PATCH /api/v1/rides/{rideId}` with `action: DECLINE`

2. Ride Matching Service is notified of the decline

3. The distributed lock on the driver expires or is released

4. Ride Matching Service moves to the next driver in the ranked list and repeats the process

5. If no drivers accept within the matching window (60 seconds total), the ride is cancelled and the rider is notified

**Push Notifications vs WebSockets for Driver Communication:**

| Dimension | Push Notifications (APNs/FCM) | WebSockets |
| --- | --- | --- |
| Battery impact | Low — OS manages delivery efficiently | High — persistent connection drains battery |
| Reliability when app is backgrounded | ✅ Delivered by OS even when app is closed | ❌ Connection drops when app is backgrounded |
| Latency | 100-500ms (through Apple/Google servers) | <100ms (direct connection) |
| Complexity | Lower — just send to token | Higher — manage connection lifecycle |
| Best for | Infrequent, important notifications (ride offers) | Continuous updates (live location tracking) |

**Recommendation:** Use **push notifications** for ride offers to drivers (infrequent, critical, must work when app is backgrounded). Use **WebSockets** for real-time location sharing during an active ride (continuous, low-latency, app is in foreground).

> 🧠 **Rider notifications during matching:** While waiting for a match, the rider app can either poll `GET /api/v1/rides/{rideId}` every few seconds, or receive push notifications for status changes (driver found, driver en route, driver arrived). Push is preferred for better battery life and lower server load. WebSockets are overkill for infrequent status updates.

---

## 🔬 Deep Dives

### Deep Dive 1: Handling Frequent Driver Location Updates and Efficient Proximity Searches

#### The Problem

This is the most challenging engineering problem in the entire system. Let's quantify it:

- 2 million online drivers

- Location update every 5 seconds

- That's **400,000 writes per second** of location data

- Each proximity search (during matching) must return nearby drivers within milliseconds

#### Why Traditional Databases Fail

**PostgreSQL:**

- 400K writes/sec would require many shards

- Each write involves disk I/O, WAL logging, index updates

- Proximity searches require PostGIS extension with R-tree or GiST indexes

- Even with PostGIS, at this write volume, index maintenance would cause significant lag

- Read-after-write consistency means every query hits the primary, not replicas

**DynamoDB:**

- 400K writes/sec at ~100 bytes each = 400K WCU

- At on-demand pricing (\$1.25 per million WCU): **\$43K/day** just for location writes

- DynamoDB has no native geospatial query support — you'd need to implement geohashing yourself and still do scatter-gather queries

- Possible but expensive and complex

#### The Right Solution: Redis Geospatial

Redis provides native geospatial commands built on sorted sets with geohash encoding. This is the ideal solution because:

1. **In-memory = fast writes:** 400K GEOADD/sec is trivial for Redis (it can handle millions of ops/sec)

2. **Native proximity queries:** `GEOSEARCH` returns members within a radius, using geohash for efficient spatial indexing

3. **Automatic overwrite:** Each `GEOADD` for the same member (driverId) overwrites the previous position — no need to delete old entries

4. **Low cost:** No per-write charges, just the cost of the Redis instances

5. **Ephemeral by nature:** Location data IS ephemeral — we only care about current position, not history. If Redis restarts, drivers re-send their location in 5 seconds.

**How Redis geospatial works under the hood:**

Redis `GEOADD` encodes the latitude/longitude into a **52-bit geohash** and stores it as the score of a sorted set member. A geohash is a hierarchical spatial encoding that interleaves the bits of latitude and longitude into a single integer. Points that are geographically close tend to have similar geohash values (with some edge cases at geohash boundaries).

`GEOSEARCH` exploits this property: it computes the geohash range that covers the search area, then does a range scan on the sorted set to find all members within that range, and finally filters by exact distance.

**Redis Commands Used:**

```bash
# Driver sends location update

GEOADD drivers:locations -74.0060 40.7128 "driver_abc123"

# Also update timestamp in a companion sorted set (for staleness detection)

ZADD drivers:timestamps <current_epoch_ms> "driver_abc123"

# Find all drivers within 5km of the rider's pickup location

GEOSEARCH drivers:locations FROMLONLAT -74.0060 40.7128 BYRADIUS 5 km ASC COUNT 20

# Result: list of driverIds sorted by distance

# 1) "driver_xyz789" (0.3 km)

# 2) "driver_abc123" (0.7 km)

# 3) "driver_def456" (1.2 km)
```

**Handling stale drivers (drivers who go offline without explicitly logging out):**

Since Redis geospatial sets don't support TTL per member, we maintain a companion sorted set `drivers:timestamps` where the score is the last update timestamp. A periodic cleanup job (running every 30 seconds) removes drivers whose last update was > 30 seconds ago:

```python
def cleanup_stale_drivers():

threshold = now() - 30_000 # 30 seconds ago

stale_drivers = redis.zrangebyscore("drivers:timestamps", "-inf", threshold)

if stale_drivers:

redis.zrem("drivers:locations", *stale_drivers)

redis.zrem("drivers:timestamps", *stale_drivers)
```

**Filtering available drivers:**

The `GEOSEARCH` returns all drivers near a location, but not all are available. We need to filter out drivers who are already on a trip, already being offered another ride (locked), or have gone offline.

Options:

1. **Maintain a separate Redis Set of available driverIds.** Before returning GEOSEARCH results, intersect with this set.

2. **Filter in the application layer.** GEOSEARCH returns 20 nearby drivers, the matching service checks each one's availability status.

Option 2 is simpler and works well when we're only checking a small number of candidates (20-50). We'll go with this.

#### Sharding Redis for Location Data

A single Redis node can handle the write throughput (400K/sec is within Redis's capability), but for operational safety and to reduce blast radius of failures, we should shard.

**Sharding strategy: by geographic region (city/zone)**

```
Redis shard 1: drivers:locations:nyc

Redis shard 2: drivers:locations:sf

Redis shard 3: drivers:locations:london
```

- Each city/zone gets its own Redis shard (or set of shards for large cities)

- The Location Service determines which shard to write to based on the driver's coordinates

- The Ride Matching Service queries only the relevant shard for a given ride request

- No cross-shard queries needed (matching is always local to a city)

> 🧠 **Why geographic sharding, not hash-based?** All matching is local — a rider in NYC never matches with a driver in San Francisco. Geographic sharding means we never need scatter-gather queries. Hash-based sharding would spread NYC drivers across all shards, requiring us to query every shard for every match attempt.

**Redis HA:** Each shard has 1 primary + 2 replicas with Redis Sentinel for automatic failover. If a primary fails, a replica is promoted within ~10-30 seconds. During failover, location data for that shard is briefly stale, but drivers re-send within 5 seconds of recovery.

> 💡 **Alternative: Quad-tree vs Geohash?** Both work for spatial indexing. Redis uses geohashing internally. If building a custom solution, quad-trees (used by Uber's H3 library) offer more uniform cell sizes across latitudes. For this design, Redis's built-in geohash-based GEOSEARCH is sufficient and battle-tested.

---

### Deep Dive 2: Adaptive Location Update Frequency

#### The Problem

Even with Redis handling 400K writes/sec efficiently, there's still unnecessary load. A driver parked and waiting doesn't need to send updates every 5 seconds. A driver on a highway at 120 km/h changes position significantly every second.

#### Solution: Client-Side Adaptive Updates

The driver's app uses on-device sensors and algorithms to dynamically adjust update frequency:

| Driver State | Update Interval | Rationale |
| --- | --- | --- |
| Stationary (speed < 2 km/h) | Every 30 seconds | Position isn't changing |
| Slow movement (2-20 km/h) | Every 10 seconds | City traffic, moderate change |
| Normal driving (20-60 km/h) | Every 5 seconds | Typical driving, good balance |
| Highway (>60 km/h) | Every 3 seconds | Fast position change |
| Significant direction change (>30°) | Immediate | Send update on turns |
| Assigned to a ride | Every 3 seconds | Rider is tracking, need accurate ETA |

**Implementation on the driver client:**

```python
class AdaptiveLocationUpdater:

def __init__(self):

self.last_sent_location = None

self.last_sent_time = 0

self.base_interval = 5

def should_send_update(self, current_location, current_speed, current_heading):

elapsed = now() - self.last_sent_time

# Maximum interval: never go more than 30 seconds without an update

if elapsed >= 30:

return True

# Speed-based interval adjustment

if current_speed < 2:

interval = 30

elif current_speed < 20:

interval = 10

elif current_speed < 60:

interval = 5

else:

interval = 3

if elapsed < interval:

return False

# Direction change: always send on significant turns

if self.last_sent_location:

heading_diff = abs(current_heading - self.last_sent_location.heading)

if heading_diff > 30:

return True

# Distance threshold: send if moved more than 50 meters

if self.last_sent_location:

distance = haversine(self.last_sent_location, current_location)

if distance > 50:

return True

return elapsed >= interval
```

**Impact:** This can reduce location updates by 40-60% during typical driving patterns, especially in cities where drivers spend significant time stationary (at red lights, waiting for passengers, etc.).

> 🧠 **Don't neglect the client in your design.** Many candidates draw a small client box and move on. Client-side logic (adaptive intervals, compression, batching) is often the most impactful optimization for reducing server load.

---

### Deep Dive 3: Preventing Double-Booking Drivers (Distributed Locking)

#### The Problem

We need **strong consistency** in ride matching. Specifically:

1. A driver must only receive ONE ride offer at a time

2. A driver must NOT be simultaneously offered rides from two different matching workflows

3. If a driver doesn't respond, the lock must automatically expire

This is similar to the Ticketmaster problem of ensuring a ticket is sold only once while being reserved for a checkout window.

#### Why Application-Level Locking Fails

```
❌ WRONG: In-memory locks in the Ride Matching Service

Problem: Multiple instances of the Matching Service run concurrently.

Instance A locks driver_123 in its own memory.

Instance B doesn't know about this lock.

Instance B also tries to offer a ride to driver_123.

→ Double-booking!
```

Application-level locks only work within a single process. With horizontal scaling, there's no shared state between instances.

#### Why Database Locking Is Insufficient

```sql
-- ⚠️ PARTIAL: Use PostgreSQL to track driver lock status

UPDATE drivers SET status = 'LOCKED'

WHERE driver_id = 'driver_123' AND status = 'AVAILABLE'

-- Returns rows_affected = 1 if lock acquired, 0 if already locked.
```

This solves the coordination problem (PostgreSQL ensures atomicity), but has a critical flaw: **if the matching service crashes after locking a driver but before releasing the lock, the driver is locked forever.** We need a timeout/TTL mechanism that the database doesn't natively provide.

We could add a `locked_until` timestamp column and check it on every query, but this requires either a cron job to clean up expired locks (adds delay) or every query to check `locked_until > NOW()` (adds complexity). This works but is clunky.

#### The Right Solution: Redis Distributed Locks with TTL

Redis provides the exact primitive we need: `SET key value NX EX ttl`

- `NX` — only set if the key does NOT exist (atomic test-and-set)

- `EX 10` — auto-expire after 10 seconds (built-in TTL)

```python
def try_lock_driver(driver_id: str, ride_id: str, ttl_seconds: int = 10) -> bool:

"""

Attempt to acquire a lock on a driver for a specific ride.

Returns True if lock acquired, False if driver is already locked.

"""

lock_key = f"driver_lock:{driver_id}"

lock_value = ride_id

result = redis.set(lock_key, lock_value, nx=True, ex=ttl_seconds)

return result is not None

def release_driver_lock(driver_id: str, ride_id: str) -> bool:

"""

Release the lock, but ONLY if we're the one who holds it.

Uses a Lua script for atomicity.

"""

lua_script = """

if redis.call("GET", KEYS[1]) == ARGV[1] then

return redis.call("DEL", KEYS[1])

else

return 0

end

"""

lock_key = f"driver_lock:{driver_id}"

result = redis.eval(lua_script, 1, lock_key, ride_id)

return result == 1
```

**Why we use a Lua script for release:**

Without it, there's a race condition:

```
Thread A: GET driver_lock:123 → returns "ride_456" (my ride)

Thread A: -- context switch --

Thread B: Lock expires naturally

Thread B: SET driver_lock:123 "ride_789" NX EX 10 → success (new lock!)

Thread A: -- resumes -- DEL driver_lock:123 → deletes Thread B's lock!
```

The Lua script makes the GET + compare + DEL atomic, preventing this race.

**The matching flow with locking:**

```python
def match_ride(ride_request):

nearby_drivers = redis.geosearch(

f"drivers:locations:{ride_request.city}",

longitude=ride_request.pickup_long,

latitude=ride_request.pickup_lat,

radius=5, unit="km",

count=20, sort="ASC"

)

available_drivers = [d for d in nearby_drivers if is_available(d)]

ranked_drivers = rank_drivers(available_drivers, ride_request)

for driver in ranked_drivers:

if try_lock_driver(driver.driver_id, ride_request.ride_id, ttl_seconds=10):

notification_service.send_ride_offer(driver.driver_id, ride_request)

ride_service.update_ride(

ride_request.ride_id,

status="DRIVER_ASSIGNED",

driver_id=driver.driver_id

)

return

ride_service.update_ride(ride_request.ride_id, status="NO_DRIVERS_AVAILABLE")

notification_service.notify_rider(ride_request.rider_id, "No drivers available")
```

**What happens on driver response:**

```python
def on_driver_accept(ride_id, driver_id):

lock_key = f"driver_lock:{driver_id}"

if redis.get(lock_key) != ride_id:

return Error("Lock expired or ride reassigned")

ride_service.update_ride(ride_id, status="DRIVER_EN_ROUTE", driver_id=driver_id)

driver_service.update_status(driver_id, "ON_TRIP")

release_driver_lock(driver_id, ride_id)

notification_service.notify_rider(ride.rider_id, "Driver found!")

def on_driver_decline(ride_id, driver_id):

release_driver_lock(driver_id, ride_id)

matching_service.try_next_driver(ride_id)
```

> ⚠️ **What about Redis failures?** If the Redis node holding locks fails, all locks are lost. For a brief window (~10-30 seconds during failover), double-booking is theoretically possible. In practice, the matching service detects Redis unavailability and pauses matching until Redis recovers. For stronger guarantees, Redis Redlock across multiple independent instances can be used at the cost of higher latency.

---

### Deep Dive 4: Ensuring No Ride Requests Are Dropped (Queue-Based Architecture)

#### The Problem

In our initial design, the Ride Service directly calls the Ride Matching Service. This has critical failure modes:

1. **Ride Service crashes after creating the ride but before calling Matching Service** → ride stuck in `MATCHING` forever

2. **Matching Service is overloaded during peak demand** → requests time out or drop

3. **Matching Service crashes while processing a request** → ride is lost

4. **Sudden surge (New Year's Eve)** → more requests than Matching Service can handle

#### Solution: Kafka as a Ride Matching Queue

We decouple the Ride Service from the Matching Service using Kafka:

```
Ride Service → publishes ride request to Kafka → Matching Service consumes from Kafka
```

**Why Kafka?**

| Requirement | Kafka Capability |
| --- | --- |
| Durability (don't lose ride requests) | ✅ Persistent log, replicated across brokers |
| At-least-once delivery | ✅ Consumer commits offset only after successful processing |
| High throughput during surges | ✅ Can buffer millions of messages |
| Consumer scaling | ✅ Add more Matching Service consumers as needed |
| Ordering (FIFO within partition) | ✅ Ordered within partition |
| Replay (reprocess failed requests) | ✅ Reset consumer offset |

**Kafka Topic Design:**

```
Topic: ride-matching-requests

Partitions: 50 (can scale as needed)

Replication Factor: 3

Partition Key: city_zone (geographic partitioning)

Retention: 24 hours
```

**Why partition by city_zone?**

- All matching is local to a geographic area

- Partitioning by zone ensures one Matching Service consumer handles all requests for a given area

- That consumer has a warm cache of driver locations and availability

- No cross-partition coordination needed

**Message

format:**

```json
{

"rideId": "ride_def456",

"riderId": "rider_xyz",

"fareId": "fare_abc123",

"pickupLocation": { "latitude": 40.7128, "longitude": -74.0060 },

"destination": { "latitude": 40.7580, "longitude": -73.9855 },

"requestedAt": 1679900010000,

"cityZone": "nyc_manhattan_south"

}
```

**Consumer behavior:**

```python
def consume_ride_requests():

for message in kafka_consumer:

ride_request = deserialize(message)

try:

result = match_ride(ride_request)

if result.matched:

kafka_consumer.commit()

elif result.no_drivers:

ride_service.update_ride(

ride_request.ride_id,

status="CANCELLED",

cancellation_reason="NO_DRIVERS"

)

kafka_consumer.commit()

else:

# Temporary failure, will retry

# Don't commit → message will be redelivered

pass

except Exception as e:

log.error(f"Failed to process ride {ride_request.ride_id}: {e}")

# Don't commit → message will be redelivered
```

**Key insight: commit offset ONLY after successful processing.** If the Matching Service crashes mid-processing, the message remains in Kafka. When the service restarts (or another consumer picks it up), the ride request is reprocessed. No ride requests are lost.

**Idempotency:** Since messages can be redelivered (at-least-once), the matching logic must be idempotent. Before processing a ride request, check if the ride is still in `MATCHING` status. If it's already been matched or cancelled, skip it.

**Scaling during surges:**

1. Auto-scaling detects Kafka consumer lag (number of unconsumed messages)

2. New Matching Service instances are spun up and join the consumer group

3. Kafka rebalances partitions across all consumers

4. Each consumer handles fewer partitions → higher throughput

5. When demand subsides, instances are scaled down

**Consumer lag monitoring** is critical. If lag exceeds a threshold, it triggers:

- Auto-scaling of Matching Service consumers

- Alerts to the on-call team

- Potentially, a notification to riders: "High demand — match times may be longer than usual"

#### Handling Priority

A FIFO queue treats all ride requests equally. But some should have higher priority:

- Riders who have been waiting longer

- Riders in underserved areas

- Rides with surge pricing (paying more)

- Accessibility-required rides

**Solution:** Use multiple Kafka topics with priority handling:

```
Topic: ride-matching-requests-high (surge pricing, accessibility)

Topic: ride-matching-requests-normal (standard rides)
```

The Matching Service consumers process high-priority topics first, falling back to normal when the high-priority topic is empty.

> 🧠 **Alternative: SQS vs Kafka?** Amazon SQS is simpler operationally (fully managed), but lacks ordering guarantees within standard queues (SQS FIFO queues have throughput limits). Kafka provides stronger ordering, higher throughput, and replay capability. For Uber's scale, Kafka (or managed MSK/Confluent Cloud) is the better choice.

---

### Deep Dive 5: Handling Driver Timeout (Durable Execution)

#### The Problem

After sending a ride offer to a driver, we must handle three outcomes:

1. **Driver accepts** → update ride status

2. **Driver declines** → move to next driver

3. **Driver doesn't respond** → after 10 seconds, automatically move to next driver

The timeout case is tricky. If we rely on an in-memory timer in the Matching Service and the instance crashes, the timer is lost. The ride stays in `DRIVER_ASSIGNED` forever. The rider waits indefinitely.

We need a timeout mechanism that **survives service crashes.**

#### Approach 1: Delay Queue

Use a delay queue (e.g., SQS delay queue) to schedule a check after the timeout period.

```
1. Send ride offer to driver

2. Publish delayed message: "Check ride_def456 in 10 seconds"

3. After 10 seconds, delayed message becomes visible

4. Consumer checks: Is ride_def456 still in DRIVER_ASSIGNED?

- Yes → driver timed out, try next driver

- No (accepted/declined) → discard message
```

**Implementation:**

```python
def offer_ride_to_driver(ride_id, driver_id, driver_rank):

if not try_lock_driver(driver_id, ride_id, ttl_seconds=15):

return False

ride_service.update_ride(ride_id, status="DRIVER_ASSIGNED", driver_id=driver_id)

notification_service.send_ride_offer(driver_id, ride_id)

# Schedule timeout check

timeout_message = {

"rideId": ride_id,

"driverId": driver_id,

"driverRank": driver_rank,

"action": "CHECK_TIMEOUT"

}

sqs.send_message(

QueueUrl=TIMEOUT_QUEUE_URL,

MessageBody=json.dumps(timeout_message),

DelaySeconds=10

)

return True

def process_timeout_message(message):

ride = ride_service.get_ride(message["rideId"])

if ride.status == "DRIVER_ASSIGNED" and ride.driver_id == message["driverId"]:

release_driver_lock(message["driverId"], message["rideId"])

ride_service.update_ride(message["rideId"], status="MATCHING", driver_id=None)

publish_to_matching_queue(message["rideId"], skip_drivers=[message["driverId"]])

else:

pass # Driver already accepted/declined
```

**Why this works:** The delayed message is persisted in the queue. Even if the Matching Service crashes, the message survives. When a new consumer starts, it picks up the delayed message.

**Challenges:**

- The delay is not perfectly precise — SQS guarantees "at least" the specified delay

- Need to handle the case where the driver responds AND the timeout fires (idempotency check handles this)

- Managing the relationship between the main matching queue and the timeout queue adds complexity

#### Approach 2: Durable Execution Framework (Temporal)

A more robust solution models the entire matching workflow as a **durable workflow** using **Temporal** (originally created at Uber as "Cadence") or AWS Step Functions.

**What is durable execution?** A durable execution framework persists the state of a workflow at each step. If the process crashes, the workflow resumes from the last persisted state — not from the beginning.

**The matching workflow modeled in Temporal:**

```python
@workflow.defn

class RideMatchingWorkflow:

@workflow.run

async def run(self, ride_request: RideRequest) -> MatchResult:

# Step 1: Find nearby available drivers

nearby_drivers = await workflow.execute_activity(

find_nearby_drivers,

ride_request,

start_to_close_timeout=timedelta(seconds=5)

)

if not nearby_drivers:

await workflow.execute_activity(

cancel_ride,

ride_request.ride_id,

reason="NO_DRIVERS_AVAILABLE"

)

return MatchResult(status="NO_DRIVERS")

# Step 2: Rank drivers

ranked_drivers = await workflow.execute_activity(

rank_drivers,

nearby_drivers,

ride_request,

start_to_close_timeout=timedelta(seconds=2)

)

# Step 3: Iterate through ranked drivers

for i, driver in enumerate(ranked_drivers):

locked = await workflow.execute_activity(

lock_driver,

driver.driver_id,

ride_request.ride_id,

start_to_close_timeout=timedelta(seconds=2)

)

if not locked:

continue

await workflow.execute_activity(

send_ride_offer,

driver.driver_id,

ride_request,

start_to_close_timeout=timedelta(seconds=5)

)

await workflow.execute_activity(

update_ride_status,

ride_request.ride_id,

"DRIVER_ASSIGNED",

driver.driver_id,

start_to_close_timeout=timedelta(seconds=2)

)

# Wait for driver response WITH TIMEOUT

try:

response = await workflow.wait_condition(

lambda: self.driver_response is not None,

timeout=timedelta(seconds=10)

)

if self.driver_response == "ACCEPT":

await workflow.execute_activity(

confirm_match,

ride_request.ride_id,

driver.driver_id,

start_to_close_timeout=timedelta(seconds=5)

)

return MatchResult(status="MATCHED", driver_id=driver.driver_id)

else:

await workflow.execute_activity(

release_driver_lock,

driver.driver_id,

ride_request.ride_id,

start_to_close_timeout=timedelta(seconds=2)

)

continue

except asyncio.TimeoutError:

await workflow.execute_activity(

release_driver_lock,

driver.driver_id,

ride_request.ride_id,

start_to_close_timeout=timedelta(seconds=2)

)

continue

# All drivers exhausted

await workflow.execute_activity(

cancel_ride,

ride_request.ride_id,

reason="ALL_DRIVERS_DECLINED"

)

return MatchResult(status="NO_MATCH")

@workflow.signal

def driver_responded(self, response: str):

"""Called when driver accepts or declines via API"""

self.driver_response = response
```

**How driver response reaches the workflow:**

When a driver accepts/declines via `PATCH /api/v1/rides/{rideId}`, the Ride Service sends a **signal** to the Temporal workflow:

```python
def handle_driver_response(ride_id, driver_id, action):

temporal_client.get_workflow_handle(f"ride-matching-{ride_id}").signal(

"driver_responded",

action # "ACCEPT" or "DECLINE"

)
```

**Why Temporal is ideal for this:**

| Capability | How It Helps |
| --- | --- |
| Durable state | If matching service crashes, workflow resumes from last checkpoint |
| Built-in timeouts | `wait_condition` with timeout handles driver non-response natively |
| Signals | Driver accept/decline directly signals the running workflow |
| Retry policies | Activities auto-retry on transient failures |
| Visibility | Dashboard shows all running workflows, their state, and history |
| Audit trail | Complete history of every step in the matching process |

**Trade-offs:**

| Dimension | Delay Queue | Temporal |
| --- | --- | --- |
| Complexity to implement | Lower | Higher — need to learn Temporal concepts |
| Operational overhead | Lower — SQS is fully managed | Higher — Temporal server needs deployment |
| Debuggability | Lower — trace across queues | Higher — full workflow history in dashboard |
| Fault tolerance | Good | Excellent — entire workflow state survives crashes |
| Flexibility | Lower — hard to add complex logic | Higher — arbitrary business logic |
| Cost | Lower | Higher (additional infrastructure) |

> 💡 **Interview recommendation:** Mention both approaches. Start with the delay queue for simplicity, then explain how Temporal provides a more robust solution. Mentioning that Uber actually created this framework (Cadence → Temporal) shows strong domain knowledge.

---

### Deep Dive 6: Geographic Sharding for Scale and Latency

#### The Problem

With users in 500+ cities worldwide, a centralized architecture has two issues:

1. **Latency:** A rider in Tokyo sending requests to a server in Virginia adds 150-200ms of network round-trip

2. **Scale:** All traffic through one region creates a bottleneck

#### Solution: Geographic Sharding

Every component can be sharded by geographic region:

```
Region: US-East

├── Services: Ride Service, Matching Service, Location Service, Notification Service

├── Databases: PostgreSQL (rides, fares for US-East cities)

├── Redis: Driver locations for NYC, Boston, Philadelphia, Miami, etc.

├── Kafka: Ride matching queue (US-East partitions)

└── Cities: New York, Boston, Philadelphia, Miami, Atlanta, ...

Region: US-West

├── Services: (same stack)

├── Databases: PostgreSQL (rides, fares for US-West cities)

├── Redis: Driver locations for SF, LA, Seattle, etc.

└── Cities: San Francisco, Los Angeles, Seattle, Portland, ...

Region: EU-West

├── Services: (same stack)

├── Databases: PostgreSQL (rides, fares for EU cities)

└── Cities: London, Paris, Berlin, Amsterdam, ...

Region: AP-Southeast

└── Singapore, Mumbai, Tokyo, Sydney...
```

**How routing works:**

1. **DNS-based routing:** When a rider opens the app, DNS (e.g., Route 53 latency-based routing) resolves `api.uber.com` to the closest regional API Gateway

2. **All operations are region-local:** A ride in NYC is created, matched, and completed entirely within US-East

3. **User accounts are global** (replicated across regions), but rides are regional

**Intra-region sharding (for large cities):**

Within a region, large cities can be subdivided into zones:

```
NYC → Manhattan-South, Manhattan-North, Brooklyn, Queens, Bronx, Staten Island
```

Each zone gets its own Kafka partition, Redis key namespace, and Matching Service consumer.

**Edge case: cross-zone rides:**

A rider in Manhattan requesting a ride to Brooklyn crosses zone boundaries.

- The **pickup location** determines the zone for matching

- The ride is processed by Manhattan's matching service

- When a driver crosses zones during a ride, location updates go to the new zone's Redis

- This is seamless — the rider doesn't care about zone boundaries

**Edge case: drivers near zone boundaries:**

A driver near the border of two zones might not be found by an adjacent zone's proximity search.

**Solution:** When the search radius intersects a zone boundary, query both zones' Redis instances and merge results:

```python
def find_nearby_drivers(pickup_location, radius_km):

primary_zone = get_zone(pickup_location)

neighboring_zones = get_neighboring_zones_within_radius(pickup_location, radius_km)

all_drivers = []

all_drivers.extend(

redis_clients[primary_zone].geosearch(

f"drivers:locations:{primary_zone}",

longitude=pickup_location.longitude,

latitude=pickup_location.latitude,

radius=radius_km, unit="km",

count=20, sort="ASC"

)

)

for zone in neighboring_zones:

all_drivers.extend(

redis_clients[zone].geosearch(

f"drivers:locations:{zone}",

longitude=pickup_location.longitude,

latitude=pickup_location.latitude,

radius=radius_km, unit="km",

count=20, sort="ASC"

)

)

return sorted(set(all_drivers), key=lambda d: d.distance)
```

> 🧠 **Consistent hashing for zone assignment:** Rather than hard-coding zone boundaries, use **H3** (Uber's open-source hexagonal spatial index) to map coordinates to hexagonal cells. Each cell maps to a zone via consistent hashing. This gives uniform cell sizes and easy rebalancing.

---

### Deep Dive 7: Real-Time Ride Tracking

#### The Problem

Once a driver is matched and en route, the rider wants to see the driver's real-time location on a map. This requires continuous, low-latency location updates.

#### Solution: WebSockets for Active Ride Tracking

During an active ride, we switch from push notifications to **WebSockets** for continuous location streaming:

```
Driver Client → POST /drivers/location (every 3 sec) → Location Service → Redis

↓

Location Service

↓

WebSocket push to Rider

↓

Rider Client

(map updates in real-time)
```

**Why WebSockets here (but not for ride offers)?**

| Dimension | This Use Case |
| --- | --- |
| Frequency | Every 3 seconds (continuous) |
| Duration | 5-30 minutes (entire ride) |
| Direction | Server → Client (primarily) |
| App state | Foreground (rider actively watching map) |
| Latency requirement | < 1 second (map feels "live") |

This is a high-frequency, continuous, foreground use case — exactly when WebSockets shine.

**Implementation:**

When a ride transitions to `DRIVER_EN_ROUTE`:

1. Rider client opens a WebSocket connection to a Tracking Service

2. Tracking Service subscribes to driver location updates for this ride

3. Every time the driver's location is updated in Redis, the Tracking Service pushes it to the rider's WebSocket

4. Rider client renders the driver's position on the map

5. When ride completes or is cancelled, WebSocket is closed

```python
# When rider opens WebSocket for ride tracking

def on_rider_websocket_connect(rider_id, ride_id, ws_connection):

ride = ride_service.get_ride(ride_id)

driver_id = ride.driver_id

redis.subscribe(f"driver:location:{driver_id}")

def on_location_update(message):

location = deserialize(message)

ws_connection.send({

"type": "DRIVER_LOCATION",

"latitude": location.latitude,

"longitude": location.longitude,

"heading": location.heading,

"estimatedArrival": calculate_eta(location, ride.pickup_location)

})

redis_subscriber.on_message(on_location_update)
```

**The Location Service** publishes to Redis Pub/Sub in addition to GEOADD:

```python
def handle_location_update(driver_id, latitude, longitude, heading, speed):

zone = get_zone(latitude, longitude)

redis.geoadd(f"drivers:locations:{zone}", longitude, latitude, driver_id)

redis.zadd(f"drivers:timestamps:{zone}", {driver_id: now()})

# Publish for real-time tracking (if driver is on active ride)

redis.publish(f"driver:location:{driver_id}", serialize({

"latitude": latitude,

"longitude": longitude,

"heading": heading,

"speed": speed,

"timestamp": now()

}))
```

> 🧠 **ETA calculation:** The Tracking Service computes ETA by:

> 1. Calling the mapping API once when the ride starts to get the full route

> 2. As the driver progresses, calculating how far along the route they are

> 3. Using remaining distance and current speed to estimate arrival

> 4. Periodically recalculating if the driver deviates from the planned route

---

### Deep Dive 8: Monitoring, Observability, and Operational Concerns

#### Key Metrics

**Ride Service:**

- `rides.requested.rate` — ride requests/sec (total and per city)

- `rides.completed.rate` — completed rides/sec

- `rides.cancelled.rate` — cancelled rides/sec (and reasons)

- `rides.cancelled.no_drivers.rate` — cancelled due to no drivers

- `fare.estimation.latency.p99` — fare estimate latency

**Matching Service:**

- `matching.latency.p99` — time from ride request to driver match

- `matching.success_rate` — percentage successfully matched

- `matching.attempts_per_ride` — avg drivers tried before match

- `matching.queue_lag` — Kafka consumer lag

- `driver.offer.timeout_rate` — percentage of offers that time out

**Location Service:**

- `location.updates.rate` — updates/sec (total and per zone)

- `location.update.latency.p99` — processing time per update

- `drivers.online.count` — online drivers (total and per zone)

**Redis:**

- `redis.memory.used` — per shard

- `redis.geosearch.latency.p99` — proximity query latency

- `redis.lock.acquisition.rate` — lock attempts/sec

- `redis.lock.contention.rate` — percentage of failed lock attempts

**End-to-End:**

- `e2e.ride_request_to_match.p50` — median match time (target: < 15 seconds)

- `e2e.ride_request_to_match.p99` — 99th percentile match time (target: < 45 seconds)

- `e2e.ride_request_to_pickup.p50` — median time from request to pickup

- `e2e.rider_cancellation_rate` — riders who cancel while waiting

#### Alerting

| Alert | Condition | Action |
| --- | --- | --- |
| High matching latency | p99 > 30 seconds for 5 min | Page on-call. Check Kafka lag, matching health, Redis latency. |
| Low match success rate | < 80% for 10 min | Investigate. Low supply, Redis failure, or matching bug. |
| High driver timeout rate | > 50% offers timing out | Investigate. Driver app issues? Notification problems? |
| Kafka consumer lag spike | Lag > 1000 for 5 min | Auto-scale consumers. Alert if auto-scale fails. |
| Redis location shard down | Unreachable for 30 sec | Failover to replica. Page on-call if failover fails. |
| High lock contention | > 30% lock failures | Too many rides competing for few drivers. |
| Driver supply shortage | Below threshold per zone | Trigger surge pricing to incentivize more drivers. |
| Ride cancellation spike | > 2x normal rate | Investigate. Matching too slow? Wait times too long? |

#### Health Checks and Circuit Breakers

Each service implements:

1. **Health checks:** `/health` endpoint returning service status, dependency status, and load metrics

2. **Circuit breakers:** If the Third-Party Mapping API is down, fare estimation circuit breaker opens and returns cached/estimated fares

3. **Graceful degradation:** If Redis location shard is unavailable, matching falls back to a wider geographic query on adjacent shards

---

## 🏗️ Complete Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────────┐

│ CLIENTS │

│ │

│ ┌──────────────┐ ┌──────────────┐ │

│ │ Rider Client │ │ Driver Client │ │

│ │ (iOS/Android)│ │ (iOS/Android) │ │

│ └──────┬───────┘ └──────┬────────┘ │

└─────────┼──────────────────────────────────────────────┼───────────────┘

│ │

│ REST + WebSocket │ REST (location)

│ │ Push (ride offers)

▼ ▼

┌─────────────────────────────────────────────────────────┐

│ API Gateway │

│ (TLS, Auth, Rate Limiting, Geographic Routing) │

└────┬──────────────┬──────────────┬───────────────────────┘

│ │ │

▼ ▼ ▼

┌──────────┐ ┌──────────────┐ ┌──────────────┐

│ Ride │ │ Location │ │ Tracking │

│ Service │ │ Service │ │ Service │

│ │ │ │ │ (WebSocket) │

└──┬───┬──┘ └──────┬───────┘ └──────┬───────┘

│ │ │ │

│ │ │ GEOADD │ Subscribe

│ │ │ ZADD │ driver:location:{id}

│ │ │ PUBLISH │

│ │ ▼ ▼

│ │ ┌────────────────────────────────┐

│ │ │ Redis Cluster │

│ │ │ (Geographically Sharded) │

│ │ │ │

│ │ │ Geospatial: │

│ │ │ drivers:locations:{zone} │

│ │ │ Timestamps: │

│ │ │ drivers:timestamps:{zone} │

│ │ │ Locks: │

│ │ │ driver_lock:{driverId} │

│ │ │ Pub/Sub: │

│ │ │ driver:location:{driverId} │

│ │ └────────────────────────────────┘

│ │ ▲

│ │ │ GEOSEARCH

│ │ │ SET NX EX (locks)

│ │ │

│ │ Publish ┌─────┴──────────┐

│ └────────────►│ Kafka │

│ │ (Ride Match │

│ │ Queue) │

│ └─────┬──────────┘

│ │

│ │ Consume

│ ▼

│ ┌───────────────┐

│ │ Ride Matching │

│ │ Service │

│ │ (or Temporal │

│ │ Workflow) │

│ └───────┬───────┘

│ │

│ │ Push notification

│ ▼

│ ┌───────────────┐

│ │ Notification │

│ │ Service │

│ └───────┬───────┘

│ │

│ │ APNs / FCM

│ ▼

│ DRIVER CLIENT

│

│ Read/Write

▼

┌──────────────┐

│ PostgreSQL │

│ (Regional) │

│ │

│ Tables: │

│ riders │

│ drivers │

│ fares │

│ rides │

└──────────────┘

┌──────────────────────────────────────────────────┐

│ EXTERNAL SERVICES │

│ │

│ Third-Party Mapping API (Google Maps / Mapbox) │

│ - Route calculation │

│ - Distance and duration estimation │

│ - ETA calculation │

│ │

│ APNs / FCM │

│ - Push notifications to drivers and riders │

└──────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────┐

│ GEOGRAPHIC DEPLOYMENT │

│ │

│ US-East: NYC, Boston, Miami, Atlanta... │

│ US-West: SF, LA, Seattle, Portland... │

│ EU-West: London, Paris, Berlin, Amsterdam... │

│ AP-Southeast: Singapore, Mumbai, Tokyo... │

│ │

│ Each region has a complete, independent stack: │

│ Services + PostgreSQL + Redis + Kafka │

│ │

│ User accounts replicated globally. │

│ Rides are strictly regional. │

└──────────────────────────────────────────────────┘
```

---

## 🔄 End-to-End Flow Summary

### Happy Path: Complete Ride Lifecycle

```
t=0s Rider opens app, enters destination

t=0.1s Client sends POST /fares with pickup + destination

t=0.2s API Gateway validates JWT, forwards to Ride Service

t=0.3s Ride Service calls Google Maps API for route/distance/duration

t=0.8s Google Maps returns route (500ms typical)

t=0.9s Ride Service calculates price, creates Fare in PostgreSQL

t=1.0s Returns fare estimate to rider: "\$24.50, 16 min"

t=5.0s Rider reviews estimate and taps "Request Ride"

t=5.1s Client sends POST /rides with fareId

t=5.2s Ride Service validates fare not expired, creates Ride in PostgreSQL

t=5.3s Ride Service publishes ride request to Kafka

t=5.4s Returns ride with status "MATCHING" to rider

Rider sees "Finding your driver..." screen

t=5.5s Matching Service consumes ride request from Kafka

t=5.6s Queries Redis GEOSEARCH: "Find 20 drivers within 5km of pickup"

t=5.7s Redis returns 15 nearby drivers sorted by distance

t=5.8s Filters available drivers, ranks them

t=5.9s Tries driver #1: SET driver_lock:driver_abc NX EX 10 → SUCCESS

t=6.0s Notification Service sends push notification to driver

t=6.5s Driver receives notification on their phone

t=9.0s Driver taps "Accept"

t=9.1s Client sends PATCH /rides/ride_def456 with action: ACCEPT

t=9.2s Ride Service validates driver is the assigned one

t=9.3s Updates ride: status=DRIVER_EN_ROUTE, driverId=driver_abc

t=9.4s Releases driver lock in Redis

t=9.5s Sends push notification to rider: "Driver found!"

t=9.6s Rider client opens WebSocket to Tracking Service

t=9.7s Tracking Service subscribes to driver:location:driver_abc

t=10-300s Driver navigates to pickup location

Location updates every 3 sec → Redis → Tracking Service → WebSocket

Rider sees driver moving on map with live ETA

t=300s Driver arrives, marks "Arrived"

t=300.1s Ride status → ARRIVED, rider notified

t=330s Rider gets in, driver starts trip

t=330.1s Ride status → IN_PROGRESS

t=330- Driver navigates to destination

1200s Location tracking continues

t=1200s Driver arrives at destination, ends trip

t=1200.1s Ride status → COMPLETED

t=1200.2s Actual fare calculated

t=1200.3s Payment processed (out of scope)

t=1200.4s Rider and driver notified

t=1200.5s WebSocket closed, driver status → AVAILABLE
```

### Timeout Flow: Driver Doesn't Respond

```
t=0s Ride request published to Kafka

t=0.5s Lock acquired on driver #1 (TTL=10s), notification sent

t=0.7s Timeout check scheduled (delay queue: 10s)

... driver #1 doesn't respond ...

t=10.5s Lock on driver #1 expires automatically

t=10.6s Timeout check fires, detects ride still in DRIVER_ASSIGNED

t=10.7s Tries driver #2: SET driver_lock:driver_def NX EX 10 → SUCCESS

t=10.8s Notification sent to driver #2

t=14.0s Driver #2 taps "Accept"

... normal accept flow continues ...
```

### Decline Flow: Driver Explicitly Declines

```
t=0s Ride request published to Kafka

t=0.5s Lock acquired on driver #1, notification sent

t=3.0s Driver #1 taps "Decline"

t=3.1s Client sends PATCH /rides/{rideId} with action: DECLINE

t=3.2s Lock released immediately (don't wait for TTL)

t=3.3s Tries driver #2 immediately

... process continues ...
```

### No Drivers Available Flow

```
t=0s Ride request published to Kafka

t=0.5s GEOSEARCH finds 3 nearby drivers

t=0.6s Try driver #1 → lock → notification

t=10.6s Driver #1 timeout → try driver #2

t=10.7s Try driver #2 → lock → notification

t=15.0s Driver #2 declines → try driver #3

t=15.1s Try driver #3 → lock → notification

t=25.1s Driver #3 timeout → no more drivers

t=25.2s Ride status → CANCELLED (NO_DRIVERS_AVAILABLE)

t=25.3s Rider notified: "Sorry, no drivers available"

t=25.4s Rider offered option to retry or schedule for later
```

---

## ❓ Potential Interview Questions and Answers

### Q: Why PostgreSQL instead of DynamoDB for rides and fares?

Ride data requires ACID transactions (critical for matching consistency — we need to atomically update ride status and driver assignment), complex queries (join rider, driver, fare data for trip receipts), and strong consistency (double-booking prevention). The write volume is moderate (~555 rides/sec globally), well within PostgreSQL's capability. DynamoDB's strengths (massive write throughput, automatic sharding) are unnecessary here, and its limitations (no joins, limited transactions, eventually consistent reads by default) would make our application logic more complex.

---

### Q: Why Redis for location data instead of PostgreSQL with PostGIS?

Scale. 400K location writes/sec would overwhelm PostgreSQL even with PostGIS. Each write involves disk I/O, WAL logging, and index maintenance. Redis handles these writes trivially since it's in-memory. Location data is inherently ephemeral — we only care about current position — so Redis's lack of durability is actually a feature. If Redis restarts, drivers re-send their location within 5 seconds. PostGIS would be right for historical location data, but that's a different use case handled by a separate analytics pipeline.

---

### Q: What happens if Redis goes down?

Two Redis use cases:

**Location data:** If a Redis shard goes down, matching in that zone is temporarily degraded. Redis Sentinel promotes a replica within 10-30 seconds. During failover, the matching service can wait (rides queue in Kafka) or query adjacent zones. Once Redis recovers, drivers re-send locations within 5 seconds.

**Driver locks:** If locks Redis goes down, there's a brief window where double-booking is theoretically possible. In practice, the matching service detects Redis unavailability and pauses matching. Since locks are only 10 seconds long, recovery is fast. For stronger guarantees, Redlock across multiple instances can be used.

---

### Q: How do you prevent the same rider from requesting multiple simultaneous rides?

Before creating a new ride, the Ride Service checks:

```sql
SELECT COUNT(*) FROM rides

WHERE rider_id = :riderId

AND status NOT IN ('COMPLETED', 'CANCELLED')
```

If count > 0, return `409 Conflict`. This check is part of the same transaction that creates the new ride, so there's no race condition.

---

### Q: How do you handle surge pricing?

Out of scope, but briefly: A separate **Pricing Service** monitors supply (online drivers) and demand (ride requests) per zone in real-time. When demand exceeds supply, it increases the surge multiplier. The Ride Service queries this when calculating fares. The surge multiplier is stored on the Fare entity so the price is locked in when the rider accepts.

---

### Q: How do you handle driver fraud (GPS spoofing)?

Multiple approaches:

- **Server-side validation:** Reject location updates implying impossible speeds

- **Consistency checks:** Compare reported location against cell tower data

- **Trip validation:** Verify actual route matches expected route

- **Behavioral analysis:** Flag statistically anomalous location patterns

This is primarily a Trust & Safety concern beyond this design's scope.

---

### Q: What about ride cancellation?

Yes, with caveats:

- **Before matching:** Free cancellation. Ride status → CANCELLED.

- **During matching:** Free cancellation. Matching workflow aborted, locks released.

- **After driver assigned but before pickup:** May incur a fee. Driver released and becomes available.

- **During ride:** Typically handled by customer support.

The Ride Service coordinates with the Matching Service (abort workflow), Redis (release locks), and Notification Service (notify driver).

---

### Q: How would you test this system?

- **Unit tests:** Matching algorithm, fare calculation, state machine transitions, lock acquire/release

- **Integration tests:** End-to-end ride lifecycle with local PostgreSQL, Redis, Kafka

- **Load tests:** Millions of driver location updates, thousands of concurrent ride requests

- **Chaos engineering:** Kill Redis shards during peak, crash matching service mid-workflow

- **Simulation testing:** Replay production traffic patterns against staging

- **Synthetic monitoring:** Bot rider + bot driver completing test rides 24/7

---

### Q: What is the single most important metric?

**Time from ride request to driver arrival at pickup.** This encompasses matching speed, driver proximity, navigation accuracy, and traffic conditions. Every other metric feeds into this one.

Secondary: **Ride completion rate** — captures cancellations, no-driver scenarios, and system failures.

---

## 🔑 Key Design Decisions Summary

| Decision | Choice | Why |
| --- | --- | --- |
| Database for rides/fares | PostgreSQL | ACID transactions, strong consistency, relational joins |
| Location storage | Redis Geospatial | 400K writes/sec, native proximity queries, ephemeral data |
| Ride request queue | Kafka | Durability, at-least-once delivery, consumer scaling |
| Matching timeout | Temporal / Delay Queue | Durable execution, survives service crashes |
| Driver locking | Redis SET NX EX | Distributed locks with automatic TTL expiration |
| Driver notifications | APNs / FCM Push | Works when app backgrounded, battery efficient |
| Ride tracking | WebSockets | Continuous low-latency updates during active ride |
| Scaling strategy | Geographic sharding | All matching is local, no cross-region queries |
| ID generation | UUID v4 | Globally unique, no coordination needed |
| Price storage | Integer (cents) | Avoid floating point rounding errors |

---

*This design handles the full lifecycle of a ride — from fare estimation through matching, driver acceptance, real-time tracking, and completion — while scaling to millions of concurrent users across hundreds of cities. The key architectural insight is the separation of concerns: ephemeral location data in Redis, durable ride state in PostgreSQL, asynchronous matching via Kafka, and fault-tolerant workflow orchestration via Temporal.*
