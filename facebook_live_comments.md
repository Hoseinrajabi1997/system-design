# Facebook Live Comments — Complete System Design

## 📹 What are Facebook Live Comments?

Facebook Live Comments is a feature that enables viewers to post comments on a live video feed. Viewers see a continuous stream of comments in near-real-time, creating a shared, communal viewing experience. Think of it as a one-to-many broadcast chat layered on top of a live video stream.

---

## Functional Requirements

**Core Requirements**

1. Viewers can post comments on a live video feed.
2. Viewers can see new comments being posted while they are watching the live video (real-time).
3. Viewers can see comments made before they joined the live feed (historical).

**Below the line (out of scope):**
- Replies, threading, reactions (likes, emojis)
- Comment moderation / spam filtering / rate limiting
- Rich media in comments (images, GIFs, stickers)
- Comment editing or deletion
- @mentions and notifications
- Analytics (comment counts, sentiment analysis)

> **Interview tip:** Explicitly stating what's out of scope shows the interviewer you can manage scope. If they want you to cover something you've excluded, they'll tell you.

---

## Non-Functional Requirements

**Core Requirements**

1. **Scale:** The system should support millions of concurrent live videos, each with up to millions of concurrent viewers, and up to thousands of comments per second on a single viral video.
2. **Availability over Consistency:** We prioritize availability (AP in CAP terms). Eventual consistency is acceptable — it's okay if two viewers see a comment a few hundred milliseconds apart, but it's NOT okay if the system is down.
3. **Low Latency:** Comments should be delivered to viewers in near-real-time — target < 200ms end-to-end under typical network conditions (from the moment a commenter hits "send" to the moment other viewers see it).
4. **Fault Tolerance:** The system must gracefully handle client disconnections, server failures, and network partitions. No single point of failure.
5. **Ordered Delivery:** Comments should appear in roughly chronological order. Perfect global ordering is not required (causal ordering is acceptable), but gross reordering (comment from 5 minutes ago suddenly appearing) is not.

**Below the line (out of scope):**
- Authorization and authentication mechanisms (assume an auth service exists)
- Content integrity (spam, hate speech filtering — assume a moderation pipeline exists)
- Internationalization / localization
- GDPR compliance and data deletion workflows
- Cost optimization

> **Why availability over consistency?** For a live video, the experience is ephemeral. A viewer who misses a comment or sees it 500ms late suffers a minor inconvenience. A viewer who gets a 503 error and can't see any comments has their experience ruined. This is classic AP territory.

> **On the 200ms target:** Humans perceive interactions as "real-time" if they occur within ~200ms. This 200ms budget must cover the ENTIRE pipeline: client network upload → server processing → pub/sub propagation → SSE delivery → client-side rendering. In practice, we control maybe 50-80ms of this; the rest is network latency outside our control. Our server-side target should be more like 30-50ms.

---

## Capacity Estimation (Back-of-the-Envelope)

It's important to do rough math to validate that our design can actually meet the requirements. These numbers inform technology choices and scaling strategies.

**Assumptions:**
- 1 million concurrent live videos at peak
- Average live video: 100 concurrent viewers, 2 comments/second
- Viral video: 10 million concurrent viewers, 5,000 comments/second
- Average comment size: ~200 bytes (message + metadata JSON)
- Average live video duration: 30 minutes

**Write throughput (comments created):**
- Average across all videos: 1M videos × 2 comments/sec = 2M comments/sec globally
- Single viral video: 5,000 comments/sec

**Read throughput (comments delivered):**
- This is the fanout. Each comment must be delivered to every viewer of that video.
- Average video: 2 comments/sec × 100 viewers = 200 deliveries/sec per video
- Viral video: 5,000 comments/sec × 10M viewers = 50 BILLION deliveries/sec (this is why mega-streams need special handling)
- Total across all videos: very roughly 2M comments/sec × 100 avg viewers = 200M deliveries/sec

**SSE connections:**
- Total concurrent viewers across all videos: 1M × 100 + a few viral ones = ~100M-200M concurrent SSE connections
- At ~100K connections per server (with proper OS tuning): ~1,000-2,000 Realtime Delivery Servers

**Storage:**
- 2M comments/sec × 200 bytes = 400 MB/sec = ~34 TB/day
- Comments for ended videos can be archived/TTL'd. Active storage for live + recent videos is much smaller.

**Network bandwidth:**
- 200M deliveries/sec × 200 bytes = 40 GB/sec outbound from Realtime Delivery Servers
- This is significant but distributable across 2,000 servers = ~20 MB/sec per server, which is very manageable.

> **Interview tip:** You don't need to compute all of these. Pick the ones that illuminate design decisions. The key insight here is that the **fanout on reads** is the dominant cost, not writes. This justifies our architectural split between write (Comment Service) and read (Realtime Delivery Service) paths.

---

## Core Entities

1. **User** — A viewer or broadcaster. Identified by `userId`. Owned by the identity/auth platform; we only reference it. We don't store user data — we just use the `userId` from the JWT.

2. **LiveVideo** — The video being broadcast. Identified by `liveVideoId`. Owned by the Live Video team; we integrate with it.
   - We care about: `status` (LIVE, ENDED), `startedAt`, `endedAt`
   - We need an API or event to know when a video goes live or ends (to manage pub/sub channel lifecycle and reject comments on ended videos)
   - We may receive this via a webhook, an internal event bus, or a direct API call

3. **Comment** — A message posted by a user on a live video.
   - `commentId` (string, ULID)
   - `liveVideoId` (string)
   - `userId` (string)
   - `message` (string, max 500 characters)
   - `createdAt` (number, epoch milliseconds)

**Why ULID for commentId?**

We need an ID that is:
- **Globally unique** without coordination (no single-point-of-failure ID generator)
- **Lexicographically sortable by time** (so we can use it as a DynamoDB sort key AND as a cursor for pagination AND as a catch-up marker for reconnection)
- **URL-safe** (for use in API paths and query params)

Options considered:
| ID Type | Globally Unique | Time-Sortable | Coordination-Free | Notes |
|---|---|---|---|---|
| Auto-increment | ❌ (needs single source) | ✅ | ❌ | Single point of failure |
| UUIDv4 | ✅ | ❌ | ✅ | Random, not sortable |
| UUIDv7 | ✅ | ✅ | ✅ | Newer standard, good option |
| ULID | ✅ | ✅ | ✅ | Widely supported, 128-bit, Crockford Base32 |
| Snowflake | ✅ | ✅ | ⚠️ (needs worker ID) | Twitter's approach, needs worker ID coordination |

ULID or UUIDv7 are both excellent choices. ULID has the advantage of being more compact in string form (26 chars vs 36 for UUID). Either works. The key point is: **the ID encodes time, which is what makes cursor pagination and catch-up replay efficient.**

> **Important detail:** ULID has millisecond precision. Two comments created in the same millisecond will still be unique (the random component ensures that) and will have a consistent sort order within that millisecond (the random portion provides a tiebreaker). For our use case, millisecond precision is more than sufficient.

---

## API Design

### 1. Post a Comment

```
POST /api/v1/live-videos/{liveVideoId}/comments
Authorization: Bearer <JWT>
Content-Type: application/json
Idempotency-Key: <client-generated UUID>  (optional but recommended)

Request Body:
{
  "message": "Cool video!"
}

Response: 201 Created
{
  "commentId": "01ARZ3NDEKTSV4RRFFQ69G5FAV",
  "liveVideoId": "vid_abc123",
  "userId": "user_xyz",
  "message": "Cool video!",
  "createdAt": 1679900000000
}

Error Responses:
- 400 Bad Request: message empty, too long, or contains invalid characters
- 401 Unauthorized: invalid or expired JWT
- 404 Not Found: liveVideoId doesn't exist
- 409 Conflict: duplicate Idempotency-Key (comment already created)
- 422 Unprocessable Entity: video is not currently live
- 429 Too Many Requests: rate limit exceeded
```

**Design decisions:**
- `userId` is extracted server-side from the JWT. Never accept it from the client — prevents impersonation.
- The server validates the video is currently live before accepting the comment. This requires integration with the Live Video service (a synchronous API call, cached aggressively since video status doesn't change frequently).
- **Idempotency-Key**: Mobile clients may retry on timeout. Without idempotency, a retry creates a duplicate comment. The server stores `Idempotency-Key → commentId` in Redis with a short TTL (e.g., 5 minutes). If it sees the same key again, it returns the original response without creating a new comment.
- **Rate limiting**: Per-user rate limiting (e.g., max 5 comments/second per user) prevents spam. Implemented at the API Gateway level using a token bucket or sliding window algorithm, backed by Redis.

### 2. Fetch Historical Comments

```
GET /api/v1/live-videos/{liveVideoId}/comments?cursor={commentId}&pageSize=20&direction=older
Authorization: Bearer <JWT>

Response: 200 OK
{
  "comments": [
    {
      "commentId": "01ARZ3NDEKTSV4RRFFQ69G5FAV",
      "userId": "user_xyz",
      "message": "Cool video!",
      "createdAt": 1679900000000
    },
    ...
  ],
  "nextCursor": "01ARZ3NDEKTSV4RRFFQ69G5AAA",
  "hasMore": true
}
```

**Parameter details:**
- `cursor` (optional): The `commentId` to paginate from. Omit on first request to get the most recent comments.
- `pageSize` (optional, default 20, max 50): Number of comments to return.
- `direction` (optional, default "older"): `older` fetches comments before the cursor (scrolling up through history), `newer` fetches comments after the cursor (used for catch-up after reconnection).

**Why cursor pagination over offset pagination?**

| Dimension | Offset Pagination | Cursor Pagination |
|---|---|---|
| Mechanism | `OFFSET 40 LIMIT 20` | `WHERE commentId < :cursor LIMIT 20` |
| Stability | **Unstable** — new inserts shift offsets. If 3 new comments arrive between page 2 and page 3, page 3 shows duplicates or gaps. | **Stable** — the cursor is an immutable pointer to a specific comment. New inserts don't affect it. |
| Performance | **Degrades** — DB must physically scan and discard N rows for OFFSET N. At offset 10,000, it's scanning 10K rows to discard them. | **Constant** — DB seeks directly to the cursor via B-tree index (or DynamoDB's key-based seek). Performance is independent of position. |
| DynamoDB compatibility | DynamoDB doesn't support OFFSET natively. | DynamoDB's `ExclusiveStartKey` IS cursor pagination. Perfect fit. |
| Complexity | Simpler API | Slightly more complex (client must track cursor) |

Cursor pagination is strictly better for our use case.

### 3. SSE Stream for Real-Time Comments

```
GET /api/v1/live-videos/{liveVideoId}/comments/stream
Accept: text/event-stream
Authorization: Bearer <JWT>
Last-Event-ID: <commentId>   (optional, sent automatically by browser on reconnect)

Response: 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive
X-Accel-Buffering: no       (tells NGINX not to buffer the response)

id: 01ARZ3NDEKTSV4RRFFQ69G5FAV
event: comment
data: {"commentId":"01ARZ3NDEKTSV4RRFFQ69G5FAV","userId":"user_xyz","message":"Cool video!","createdAt":1679900000000}

id: 01ARZ3NDEKTSV4RRFFQ69G5FBB
event: comment
data: {"commentId":"01ARZ3NDEKTSV4RRFFQ69G5FBB","userId":"user_abc","message":"Wow!","createdAt":1679900000500}

:keepalive

id: 01ARZ3NDEKTSV4RRFFQ69G5FCC
event: comment
data: {"commentId":"01ARZ3NDEKTSV4RRFFQ69G5FCC","userId":"user_def","message":"Amazing!","createdAt":1679900001000}
```

**Important SSE details:**
- The `id` field enables automatic reconnection with `Last-Event-ID`.
- The `event: comment` field allows the client to register specific event handlers.
- The `:keepalive` line (comment line in SSE) is sent every 15-30 seconds to prevent proxies, load balancers, and firewalls from killing idle connections. Many intermediate proxies have idle timeouts of 60-120 seconds.
- `X-Accel-Buffering: no` is critical — without it, NGINX will buffer the response and deliver comments in batches, destroying our latency guarantees.
- `Cache-Control: no-cache` prevents any caching layer from holding onto the response.

**Heartbeats are essential.** Without them:
- Proxies kill "idle" connections (they don't know data is coming later)
- The client can't distinguish between "no new comments" and "my connection silently died"
- TCP keepalive alone isn't sufficient because it operates at a different layer and may not be detected by application-level timeouts

If the client doesn't receive a heartbeat OR a comment within the expected interval (say, 45 seconds), it should proactively close and reconnect.

---

## High-Level Design

### Requirement 1: Viewers can post comments

**Components:**

1. **Client (Web/Mobile)** — The application where users watch the video and post/view comments.
2. **API Gateway / Load Balancer** — Entry point for all HTTP traffic. Handles TLS termination, rate limiting, authentication token validation, and routes to the appropriate backend service.
3. **Comment Service** — Stateless service that handles comment creation and historical comment retrieval. Horizontally scalable.
4. **Comments Database (DynamoDB)** — Durable storage for all comments.

**Flow:**

```
1. User types "Cool video!" and taps Send
2. Client → POST /api/v1/live-videos/vid_abc/comments → API Gateway
3. API Gateway validates JWT, checks rate limits, forwards to Comment Service
4. Comment Service:
   a. Validates request (message length, video is live)
   b. Generates commentId (ULID)
   c. Writes comment to DynamoDB
   d. Publishes comment to Pub/Sub (for real-time delivery — Requirement 2)
   e. Adds comment to Redis catch-up buffer (for reconnection — Deep Dive 3)
   f. Returns 201 to client
```

**DynamoDB Table Design:**

```
Table: Comments
  Partition Key: liveVideoId (String)
  Sort Key: commentId (String, ULID)

Attributes:
  - userId (String)
  - message (String)
  - createdAt (Number)

Settings:
  - On-demand capacity mode (handles spiky live traffic without pre-provisioning)
  - TTL attribute: expiresAt (auto-delete comments N days after video ends)
  - Point-in-time recovery enabled
```

**Why DynamoDB?**

| Requirement | DynamoDB Capability |
|---|---|
| Simple access patterns (write, query by video+time) | ✅ Key-value + range queries on sort key |
| Millions of writes/sec globally | ✅ On-demand mode scales automatically |
| Single-digit ms latency | ✅ Consistently fast reads and writes |
| No complex joins or transactions needed | ✅ (Would be a weakness if we needed them) |
| Automatic sharding | ✅ Partition key = liveVideoId distributes data |
| TTL for automatic cleanup | ✅ Built-in TTL deletes expired items for free |

**Potential concern — hot partitions:** A viral video with millions of comments could create a hot partition (all writes hitting the same partition since they share a `liveVideoId`). DynamoDB handles this reasonably well with adaptive capacity and burst capacity, but at extreme scale (>1000 WCU/sec sustained to a single partition), we might need to:
- Use write sharding: append a random suffix to the partition key (e.g., `vid_abc#3`) and scatter writes across multiple partitions. Reads must then query all shards and merge. This adds complexity.
- Alternatively, buffer writes through an SQS queue to smooth out spikes, though this adds latency.

For most live videos (even popular ones), DynamoDB's built-in adaptive capacity should suffice. Write sharding is an optimization to mention in the interview if asked about extreme write throughput to a single video.

> **Alternative: PostgreSQL/MySQL.** Would work for moderate scale. You'd create a composite index on `(live_video_id, comment_id)` for efficient queries. But you take on the operational burden of sharding, replication, connection pooling, and capacity planning. At Facebook scale, you'd inevitably build something that looks like a key-value store on top of a relational database. DynamoDB saves you that effort.

**Should the Comment Service write to the DB synchronously or asynchronously?**

**Synchronous (chosen approach):**
- Write to DynamoDB → publish to Pub/Sub → return 201
- Pros: Commenter gets immediate confirmation their comment was saved. Simple. If the write fails, the client knows immediately and can retry.
- Cons: Slightly higher latency for the commenter (~5-15ms for DynamoDB write). If DynamoDB is slow, the commenter waits.

**Asynchronous alternative:**
- Publish to message queue → return 202 Accepted → async worker writes to DynamoDB
- Pros: Lower latency for the commenter.
- Cons: No guarantee the comment was actually saved. If the worker fails, the comment is lost. Commenter thinks they posted but it disappeared. Bad UX.

We choose synchronous. The extra ~10ms for a DynamoDB write is negligible, and the simplicity and reliability are worth it. The commenter's latency is not on the critical path for our 200ms target (that's the *delivery* latency to *other viewers*).

---

### Requirement 2: Viewers see new comments in real-time

#### Why Not Polling?

Let's quantify why polling fails:

- To achieve <200ms latency, you'd need to poll every ~100ms.
- For a video with 100K viewers, that's 100K × 10 polls/sec = 1M requests/sec to your backend — for a SINGLE video.
- 95%+ of these polls return empty (no new comments since last poll). Pure waste.
- Across 1M concurrent videos: potentially billions of useless requests/sec.
- Each poll requires a database query (or cache lookup), consuming resources even when empty.

Polling is O(viewers × poll_frequency). Push-based (SSE) is O(comments × viewers). Since comments << polls, push wins dramatically.

> **Interview tip:** Don't just say "polling doesn't scale." Quantify it. Showing you can do napkin math to justify a decision is a strong signal.

#### Why SSE Over WebSockets?

| Dimension | WebSockets | SSE |
|---|---|---|
| Direction | Full-duplex (bidirectional) | Unidirectional (server → client only) |
| Protocol | Starts as HTTP, upgrades to WS protocol | Pure HTTP. No protocol upgrade needed. |
| Load balancer support | Requires L7 LB that understands WS upgrade (most modern LBs do, but some corporate proxies don't) | Works with ANY HTTP infrastructure. No special support needed. |
| Reconnection | Manual — you must implement reconnect logic yourself | **Built-in** — browser auto-reconnects with `Last-Event-ID` |
| Connection overhead | ~2KB per connection for both read and write buffers | ~1KB per connection (read buffer only, since server-to-client only) |
| Scalability at our ratio | Wastes resources maintaining write capability for 99.95% of connections that never write | Perfect fit — the 0.05% who comment use HTTP POST; everyone else is read-only |
| Binary data | ✅ | ❌ (text only, but our comments are text/JSON) |
| Multiplexing (HTTP/2) | ❌ (WS doesn't benefit from HTTP/2) | ✅ Multiple SSE streams can share a single TCP connection via HTTP/2 multiplexing |

**The decisive factor is the read/write ratio.** In a live video with 100K viewers, maybe 50-100 are actively commenting at any time. That's a 99.9%+ read ratio. Opening a full-duplex WebSocket connection for each of these 100K viewers — maintaining send buffers, handling bidirectional frames — is wasteful when 99.9% of them will never send data over that connection.

With SSE:
- **Reading comments (99.9% of traffic):** Efficient server-push over SSE
- **Writing comments (0.1% of traffic):** Standard HTTP POST, which is simpler, more reliable, and benefits from standard HTTP retry/idempotency patterns

> **HTTP/2 multiplexing is a significant advantage.** Browsers limit concurrent HTTP/1.1 connections to ~6 per domain. If a user is watching 3 live videos simultaneously, they'd consume 3 SSE connections out of 6, leaving only 3 for regular HTTP requests. With HTTP/2, all SSE streams and HTTP requests multiplex over a single TCP connection. This eliminates the connection limit issue entirely.

#### Updated Architecture with SSE

We now split into two independently scalable layers:

```
┌──────────────────────────────────────────────────────────────┐
│                        CLIENT                                 │
│                                                               │
│  POST /comments ──→ [API Gateway] ──→ [Comment Service]      │
│                                           │                   │
│                                           │ 1. Write DynamoDB │
│                                           │ 2. Publish Redis  │
│                                           │    Pub/Sub        │
│                                           │ 3. Write Redis    │
│                                           │    Sorted Set     │
│                                           ↓                   │
│                                      [DynamoDB]               │
│                                      [Redis Cluster]          │
│                                           │                   │
│                                           │ Pub/Sub message   │
│                                           ↓                   │
│  SSE stream ←── [L7 LB] ←── [Realtime Delivery Servers] ←──┘│
│                (consistent                                    │
│                 hashing on                                    │
│                 liveVideoId)                                  │
└──────────────────────────────────────────────────────────────┘
```

**Why separate Comment Service and Realtime Delivery Service?**

They have fundamentally different scaling characteristics:

| | Comment Service | Realtime Delivery Service |
|---|---|---|
| Connection type | Short-lived HTTP request-response | Long-lived SSE connections |
| State | Stateless | Stateful (holds SSE connections in memory) |
| Scale bottleneck | CPU (request processing) | Memory + file descriptors (connection count) |
| Scaling trigger | Writes/sec (comment volume) | Viewers connected (viewer count) |
| Deployment | Can deploy/restart freely | Must drain connections gracefully before restart |
| Ratio | Much fewer instances needed | Many more instances (1 per ~100K connections) |

Mixing these in one service means you can't scale them independently, and deploying new code to the Comment Service would kill all SSE connections.

---

### Requirement 3: Viewers see comments made before they joined

#### The Join Flow (Critical to Get Right)

When a viewer joins a live video, they need two things simultaneously:
1. Start receiving new comments in real-time
2. See recent historical comments

**The naive approach has a race condition:**

```
Naive (WRONG):
1. Fetch historical comments via GET /comments
2. Open SSE connection

Problem: Comments posted BETWEEN step 1 and step 2 are lost.
If 3 comments arrive in that 200ms gap, the viewer never sees them.
```

**The correct approach: connect first, then backfill.**

```
Correct:
1. Open SSE connection → start buffering incoming comments in memory
2. Fetch recent history via GET /comments?pageSize=20&direction=older
3. Merge: display historical comments, then append SSE buffer
4. Deduplicate by commentId (some comments may appear in both)
5. Continue displaying new SSE comments as they arrive
```

**Why this works:** By opening the SSE connection first, we guarantee we don't miss any comments. The historical fetch gives us context. The overlap between the two may produce duplicates, but we handle that easily with a client-side set of seen `commentId`s.

**Client-side pseudocode:**

```javascript
const seenIds = new Set();
const commentFeed = []; // sorted by commentId (time-ordered)

// Step 1: Open SSE connection immediately
const sse = new EventSource(`/api/v1/live-videos/${videoId}/comments/stream`);
const sseBuffer = [];

sse.addEventListener('comment', (event) => {
  const comment = JSON.parse(event.data);
  if (!seenIds.has(comment.commentId)) {
    seenIds.add(comment.commentId);
    if (historyLoaded) {
      appendToFeed(comment); // render immediately
    } else {
      sseBuffer.push(comment); // buffer until history loads
    }
  }
});

// Step 2: Fetch history
let historyLoaded = false;
const history = await fetch(`/api/v1/live-videos/${videoId}/comments?pageSize=20`);
const { comments } = await history.json();

// Step 3: Merge
comments.forEach(c => {
  seenIds.add(c.commentId);
  commentFeed.push(c);
});

// Flush SSE buffer (comments that arrived while fetching history)
sseBuffer.forEach(c => {
  if (!seenIds.has(c.commentId)) {
    seenIds.add(c.commentId);
    commentFeed.push(c);
  }
});

historyLoaded = true;
renderFeed(commentFeed);

// Step 4: From now on, SSE events are rendered directly (handled in event listener above)
```

#### Cursor Pagination for Infinite Scroll

As the user scrolls up to see older comments, the client fetches more pages:

```
GET /api/v1/live-videos/{liveVideoId}/comments?cursor={oldestCommentIdOnScreen}&pageSize=20&direction=older
```

**DynamoDB query:**

```json
{
  "TableName": "Comments",
  "KeyConditionExpression": "liveVideoId = :vid AND commentId < :cursor",
  "ExpressionAttributeValues": {
    ":vid": {"S": "vid_abc123"},
    ":cursor": {"S": "01ARZ3NDEKTSV4RRFFQ69G5FAV"}
  },
  "ScanIndexForward": false,
  "Limit": 20
}
```

This is O(1) seek + O(pageSize) scan, regardless of total comment count. A video with 10 comments and a video with 10 million comments both perform identically for pagination.

---

## Deep Dives

### Deep Dive 1: Scaling Pub/Sub and Server Coordination

#### The Core Problem

When we scale horizontally, viewers of the same video end up on different Realtime Delivery Servers:

```
UserA (watching vid_abc) → connected to RDS-1
UserB (watching vid_abc) → connected to RDS-2
UserC (watching vid_abc) → connected to RDS-3
```

A new comment is posted on vid_abc. The Comment Service publishes it... but to where? How do RDS-1, RDS-2, and RDS-3 all receive it?

This is the **distributed fanout problem**, and it's the heart of the design challenge.

#### Approach 1: Single Pub/Sub Channel (Naive)

All Realtime Delivery Servers subscribe to a single "all-comments" channel.

```
Comment Service → PUBLISH "all-comments" → Redis
                                            ↓
                              ALL servers receive ALL comments
```

**Why this fails catastrophically:**
- With 1M concurrent videos and 2M comments/sec, every server processes 2M messages/sec
- Each server then checks "do I have viewers for this video?" and discards 99.99%+ of messages
- 2,000 servers × 2M messages/sec = 4B message deliveries/sec through Redis — Redis melts
- Total wasted CPU across the fleet is enormous

This is an O(servers × total_comments) solution. We need O(servers_with_viewers × comments_for_that_video).

#### Approach 2: Per-Video Pub/Sub Channels with Viewer Co-location

This is the recommended approach. It has two synergistic parts:

##### Part A: Per-Video Channels in Redis Pub/Sub

Instead of one channel, we create one Redis Pub/Sub channel per live video:

```
Channel: comments:vid_abc123
Channel: comments:vid_def456
Channel: comments:vid_ghi789
...
```

- When Comment Service processes a new comment for `vid_abc123`, it publishes to `comments:vid_abc123`.
- Each Realtime Delivery Server subscribes ONLY to channels for videos its connected viewers are watching.

**Why Redis Pub/Sub (not Kafka) for this?**

| Dimension | Redis Pub/Sub | Kafka |
|---|---|---|
| Channel/topic creation | O(1), effectively free. Channels exist only as entries in a hash map while they have subscribers. | Topics are heavyweight. Creating one involves controller coordination, partition allocation, ISR management. Creating 1M topics is infeasible. |
| Dynamic subscribe/unsubscribe | O(1) per operation. Viewers constantly join/leave videos. | Consumer group rebalancing is slow and disruptive (stop-the-world). |
| Message persistence | Fire-and-forget. No persistence. | Durable log. Messages stored until TTL. |
| Throughput | ~1M messages/sec per node | ~1M messages/sec per partition, but much higher aggregate |
| Latency | Sub-millisecond | Low milliseconds |
| Fan-out model | Each subscriber gets a copy of each message on their subscribed channels | Consumer groups share partitions (only one consumer per partition reads each message) |

**The critical insight:** We don't NEED persistence in the pub/sub layer. Comments are already persisted in DynamoDB. If a Redis Pub/Sub message is lost (Redis node crash, network blip), the catch-up mechanism (Deep Dive 3) handles recovery. Fire-and-forget is perfectly acceptable here, and it buys us massive simplicity and performance.

Kafka's durability and ordering guarantees are unnecessary overhead. Its topics are too heavyweight for our dynamic, ephemeral channel pattern (1M concurrent videos, each needing its own channel that exists only while the video is live).

> **What about Redis Streams?** Redis Streams provides persistence and consumer groups, making it a middle ground. But we don't need persistence (DynamoDB handles that), and consumer groups don't match our fanout model (we want every server to receive every message for subscribed channels, not divide work). Redis Pub/Sub's broadcast model is exactly what we want.

##### Part B: Viewer Co-location via Consistent Hashing

If viewers are randomly distributed across servers (e.g., via round-robin load balancing), a single server might have viewers watching 10,000 different videos, requiring 10,000 Redis subscriptions. This is inefficient:
- 10,000 subscriptions per server × 2,000 servers = 20M subscriptions total
- Each server processes messages for 10,000 channels but most channels have only 1-2 local viewers
- Redis must send each message to many servers even though most have very few viewers

**Solution: Route viewers of the same video to the same servers.**

We use a **Layer 7 (application-layer) load balancer** that inspects the `liveVideoId` in the SSE request URL and applies **consistent hashing** to determine which backend server(s) to route to.

```
SSE Request: GET /api/v1/live-videos/vid_abc123/comments/stream
                                         ↓
L7 LB: hash("vid_abc123") % virtual_nodes → maps to server pool {RDS-7, RDS-12}
                                         ↓
Route viewer to RDS-7 (or RDS-12 if RDS-7 is overloaded)
```

**Why consistent hashing specifically (not just modular hashing)?**

Regular modular hashing (`hash(videoId) % N`) has a catastrophic problem: when you add or remove a server (which happens during scaling events, deployments, or failures), the modular hash remaps almost ALL videos to different servers. This causes:
- Mass disconnection of SSE connections
- Every server simultaneously loses its viewers AND gets new ones
- Thundering herd of reconnections and re-subscriptions

Consistent hashing remaps only ~1/N of videos when a server is added/removed. With virtual nodes (typically 100-200 per physical server), the redistribution is even and predictable.

**Implementation:** NGINX and Envoy both support consistent hashing on arbitrary request attributes. Example NGINX config:

```nginx
upstream realtime_delivery {
    hash $uri consistent;  # hash based on the request URI
    server rds-1:8080;
    server rds-2:8080;
    server rds-3:8080;
    # ...
}
```

Or Envoy with ring hash load balancing:

```yaml
clusters:
  - name: realtime_delivery
    lb_policy: RING_HASH
    ring_hash_lb_config:
      minimum_ring_size: 1024
    load_assignment:
      endpoints:
        - lb_endpoints:
            - endpoint:
                address:
                  socket_address: { address: rds-1, port_value: 8080 }
```

##### Realtime Delivery Server Lifecycle

Each server maintains an in-memory data structure:

```python
# Map from liveVideoId to set of SSE connections
subscriptions: Dict[str, Set[SSEConnection]] = {}

# When a viewer connects:
def on_viewer_connect(live_video_id: str, connection: SSEConnection):
    if live_video_id not in subscriptions:
        subscriptions[live_video_id] = set()
        redis.subscribe(f"comments:{live_video_id}")  # Subscribe to Redis channel
    subscriptions[live_video_id].add(connection)

# When a viewer disconnects:
def on_viewer_disconnect(live_video_id: str, connection: SSEConnection):
    subscriptions[live_video_id].discard(connection)
    if len(subscriptions[live_video_id]) == 0:
        redis.unsubscribe(f"comments:{live_video_id}")  # Unsubscribe when no viewers left
        del subscriptions[live_video_id]

# When a message arrives from Redis Pub/Sub:
def on_redis_message(channel: str, message: bytes):
    live_video_id = channel.split(":")[1]  # "comments:vid_abc" → "vid_abc"
    comment = deserialize(message)
    for connection in subscriptions.get(live_video_id, []):
        connection.send_sse_event(comment)
```

**Connection tracking and health:**
- The server maintains a **connection registry** that tracks metadata per SSE connection: userId, liveVideoId, connectedAt, lastEventId.
- The server sends SSE heartbeats (`:keepalive\n\n`) every 15-30 seconds. If a `write()` call on the connection fails (broken pipe), the server removes the connection from the subscription map.
- The server exposes metrics: connections per video, total connections, messages delivered/sec, subscription count.

##### Sharding Redis

A single Redis node can handle ~100K-200K pub/sub subscriptions and ~500K-1M messages/sec. For 1M concurrent videos with 2M comments/sec total, we need to shard Redis.

**Sharding strategy:** Shard by `hash(liveVideoId) % numRedisShards`.

```
liveVideoId = "vid_abc123"
redisShard = hash("vid_abc123") % 16  →  shard 7
Comment Service publishes to shard 7
RDS servers subscribe to shard 7 for this video
```

Both the Comment Service and the Realtime Delivery Servers use the same hash function to determine which Redis shard to interact with. This is a form of client-side sharding.

**How many shards?** With 2M comments/sec and ~500K messages/sec per Redis node, we need ~4-8 Redis nodes for pub/sub throughput alone. Add headroom for the catch-up sorted sets (Deep Dive 3), and 16-32 shards gives us comfortable capacity with room to grow.

**Redis Cluster vs. client-side sharding:**
- Redis Cluster provides automatic failover and resharding, but Pub/Sub in Redis Cluster has nuances (messages are broadcast to all nodes, then filtered). This partially defeats our per-channel efficiency.
- Client-side sharding with Sentinel for failover gives us more control and avoids the Cluster Pub/Sub broadcast overhead.
- Either works. In an interview, mention the tradeoff and pick one.

##### Why Not a Dispatcher Service?

An alternative to Pub/Sub is a Dispatcher Service that directly routes comments to the right servers:

```
Comment Service → Dispatcher → "Which servers have viewers for vid_abc?" → RDS-7, RDS-12
                              → Send comment directly to RDS-7, RDS-12 via gRPC
```

The Dispatcher consults a registry (ZooKeeper, etcd) that tracks which servers have viewers for which videos.

**Trade-offs vs Pub/Sub:**

| | Pub/Sub + Co-location | Dispatcher |
|---|---|---|
| Routing logic | Decentralized (each server manages own subscriptions) | Centralized (Dispatcher knows the full map) |
| Failure modes | Redis down → missed messages (caught up via HTTP) | Dispatcher down → ALL delivery stops (need HA) |
| Consistency | Servers subscribe/unsubscribe autonomously. Slight delay when a new subscription starts. | Registry can lag behind reality. Stale mappings → missed or wasted deliveries. |
| Operational complexity | Lower — Redis is well-understood | Higher — need registry, cache invalidation, Dispatcher HA |
| Additional hop | Comment → Redis → Server (1 hop) | Comment → Dispatcher → Server (2 hops if Dispatcher queries registry) |
| Flexibility | Limited routing rules (subscribe/unsubscribe) | Can add sophisticated routing: load-based, priority-based, A/B testing |

**Recommendation:** Pub/Sub + co-location is simpler, has fewer failure modes, and naturally handles the dynamism of viewers joining/leaving. Use the Dispatcher approach if you need more control (e.g., routing based on server load, geographic affinity). In an interview, present Pub/Sub as your primary approach and mention the Dispatcher as an alternative.

---

### Deep Dive 2: Handling Mega-Streams (Viral Videos)

#### When the World Cup Final Goes Live

Our well-designed system handles typical live videos beautifully. But what happens when a single video has:
- 200 million concurrent viewers
- 50,000 comments per second
- 2,000+ Realtime Delivery Servers with viewers for this one video

Even with per-video channels, publishing one comment means Redis delivers it to 2,000+ servers. At 50K comments/sec, that's 100M message deliveries/sec through Redis for a SINGLE channel. Redis cannot handle this.

And even if it could, at 50K comments/sec, each comment is visible on screen for ~0.4ms before being pushed off. No human can read that. **The problem itself has changed.**

#### Insight: Requirements Change at Extreme Scale

At mega-stream scale, the system is no longer serving a "conversation." It's serving a **crowd participation experience** — like being in a stadium. You don't read every chant; you feel the energy. This insight is critical because it tells us we can relax some constraints:

- **We don't need to deliver every comment.** Users can't read them anyway.
- **We can tolerate higher latency.** 1-2 seconds is fine when comments are flying by.
- **Comments are fungible.** Missing any particular comment doesn't matter.

#### Solution 1: Server-Side Sampling

Instead of delivering all 50K comments/sec to viewers, we sample a representative subset.

**Implementation:**

A **Sampling Service** sits between the Comment Service and the Pub/Sub layer:

```
Comment Service → writes ALL comments to DynamoDB (for completeness/analytics)
               → publishes ALL comments to Sampling Service
                                    ↓
                 Sampling Service selects ~50-100 comments/sec
                                    ↓
                 Publishes sampled comments to Redis Pub/Sub
                                    ↓
                 Realtime Delivery Servers deliver sampled comments to viewers
```

**Sampling strategies:**
- **Random sampling:** Select each comment with probability `target_rate / current_rate`. Simple and fair.
- **Diversity sampling:** Ensure different users are represented (don't show 10 comments from the same user). Track recent commenters in a small LRU cache.
- **Quality-weighted sampling:** Prefer longer comments (more likely to be substantive) over very short ones ("lol", "wow").

**When to activate sampling:** The Sampling Service monitors the comment rate per video. Below a threshold (e.g., 100 comments/sec), all comments pass through. Above it, sampling kicks in.

**Important:** Different viewers may see slightly different subsets of comments. This is fine — they can't read all of them anyway, and the "vibe" is preserved.

#### Solution 2: CDN-Based Snapshot Delivery

For truly planetary-scale events (Super Bowl, World Cup Final, major celebrity livestream), even sampled pub/sub struggles because the fanout to 2,000+ servers per message is still enormous.

**The key insight:** CDNs are literally designed to serve the same content to billions of users simultaneously. Let's leverage that.

**Implementation:**

```
Comment Service → writes all comments to DynamoDB
               → publishes to Sampling Service
                              ↓
              Sampling Service (every 1-2 seconds):
                1. Collects sampled comments for this interval
                2. Packages them as a JSON file
                3. Uploads to CDN (CloudFront, Akamai, etc.)
                              ↓
              CDN replicates to edge locations worldwide
                              ↓
              Clients poll CDN every 1-2 seconds for latest snapshot
```

**Snapshot format:**

```json
{
  "liveVideoId": "vid_worldcup_final",
  "snapshotId": "snap_001234",
  "nextPollAfter": 1679900002000,
  "comments": [
    {"commentId": "...", "userId": "...", "message": "GOOOAL!", "createdAt": ...},
    {"commentId": "...", "userId": "...", "message": "What a game!", "createdAt": ...},
    ...
  ]
}
```

**Trade-offs:**
- ✅ Near-infinite scalability (CDN handles billions of requests/sec)
- ✅ Eliminates the Realtime Delivery Server bottleneck for mega-streams
- ✅ Extremely cost-effective (CDN edge cache hit ratio is near 100% since all users request the same file)
- ❌ Latency increases to 1-2 seconds (unacceptable for normal streams, fine for mega-streams)
- ❌ All viewers see exactly the same comments (can't personalize)
- ❌ Transition between SSE and CDN mode needs to be smooth on the client

**Client behavior:** The client SDK abstracts the delivery mechanism. It receives comments and renders them regardless of whether they came via SSE or CDN polling. The server can signal the switch via an SSE event:

```
event: mode_change
data: {"mode": "cdn", "snapshotUrl": "https://cdn.example.com/comments/vid_worldcup_final/latest.json", "pollInterval": 1500}
```

#### Hybrid Approach (Recommended)

```
```
Viewer Count for a Video     Delivery Mechanism
─────────────────────────    ──────────────────────────────────────
< 100K viewers               Direct SSE via Redis Pub/Sub (full fidelity)
100K - 10M viewers           SSE via Pub/Sub with server-side sampling
> 10M viewers                CDN snapshot polling (1-2s intervals)
```

**How to detect and transition between modes:**

A **Stream Monitor Service** tracks viewer counts and comment rates per video. It can do this by:
- Each Realtime Delivery Server periodically reports (every 5-10 seconds) its local viewer counts per video to the Stream Monitor (via lightweight UDP or a shared Redis counter: `INCRBY viewer_count:vid_abc 1` on connect, `DECRBY` on disconnect).
- The Stream Monitor aggregates and makes mode decisions.
- When a threshold is crossed, the Stream Monitor updates a shared config store (Redis key, ZooKeeper znode) with the current mode for that video.
- The Comment Service checks this mode before deciding where to publish (Redis Pub/Sub directly, via Sampling Service, or to CDN).
- The Realtime Delivery Servers check this mode and can signal clients to switch via SSE event.

**Smooth transition is critical.** When switching from SSE to CDN mode:
1. Server sends `mode_change` SSE event with CDN URL and poll interval.
2. Client starts polling CDN.
3. Client keeps SSE connection open for a brief overlap (e.g., 5 seconds) to avoid gaps.
4. Client deduplicates comments from both sources by commentId.
5. Client closes SSE connection after confirming CDN is delivering comments.

When switching from CDN back to SSE (viewers drop below threshold):
1. Client receives a CDN snapshot with a `mode_change` flag indicating SSE is available again.
2. Client opens SSE connection and starts buffering.
3. Client continues CDN polling for one more interval.
4. Client switches to SSE-only after confirming SSE is delivering.

> **Interview tip:** Discussing the CDN-based approach demonstrates staff-level thinking — it shows you recognize that at extreme scale, the problem fundamentally changes and the solution needs to change with it. Most candidates never get past the sampling approach.

---

### Deep Dive 3: Client Disconnections and Catch-Up

#### The Problem

Mobile networks are inherently unreliable:
- WiFi → cellular handoffs
- Tunnels, elevators, dead zones
- App backgrounded by OS (iOS aggressively suspends background network)
- Phone screen locked
- Browser tab becomes inactive (browsers throttle background tabs)

When an SSE connection drops, comments continue flowing. When the viewer reconnects, there's a gap. We need to fill that gap gracefully.

#### Layer 1: SSE Built-In Reconnection with Last-Event-ID

The SSE specification includes automatic reconnection:

1. Server sends each event with an `id` field (we use `commentId`).
2. Browser detects connection drop.
3. Browser waits a configurable `retry` interval (server sends `retry: 3000\n` to set it to 3 seconds).
4. Browser automatically reconnects and includes `Last-Event-ID: <last_received_commentId>` header.
5. Server sees this header and replays missed comments before resuming live stream.

**This is great but has a critical gap:** The Realtime Delivery Server the viewer reconnects to may be a DIFFERENT server than before (consistent hashing routes by videoId, so likely the same pool, but within that pool, any server could be chosen — or the original server may have restarted). That new server has no memory of what this specific viewer has already received.

**Solution: The server needs access to recent comment history.** This is where the Redis catch-up buffer comes in.

#### Layer 2: Redis Sorted Set as Catch-Up Buffer

For each live video, we maintain a **Redis Sorted Set** containing recent comments:

```
Key:    catchup:{liveVideoId}
Member: serialized comment JSON
Score:  commentId (ULID string, used as score for lexicographic ordering)
TTL:    10 minutes after video ends (auto-cleanup)
```

> **Technical note on Redis Sorted Set scores:** Redis sorted set scores are 64-bit doubles. ULIDs are 128-bit strings and can't be used directly as numeric scores. Instead, we can use the timestamp portion of the ULID (first 48 bits, millisecond precision) as the score, and store the full ULID in the member. For comments within the same millisecond, the sorted set will order them by the member string (lexicographic), which for ULIDs preserves the intended order. Alternatively, we can use `createdAt` (epoch millis) as the score and accept that same-millisecond comments may be slightly reordered — acceptable for our use case.

**Write path (Comment Service, on every new comment):**

```python
def publish_comment(comment):
    # 1. Persist durably
    dynamodb.put_item(comment)
    
    # 2. Real-time delivery
    redis.publish(f"comments:{comment.live_video_id}", serialize(comment))
    
    # 3. Catch-up buffer
    redis.zadd(
        f"catchup:{comment.live_video_id}",
        {serialize(comment): comment.created_at}  # score = timestamp
    )
    
    # 4. Trim buffer to last 5 minutes (prevent unbounded growth)
    five_minutes_ago = now() - 300_000
    redis.zremrangebyscore(f"catchup:{comment.live_video_id}", "-inf", five_minutes_ago)
```

**Read path (Realtime Delivery Server, on reconnection):**

```python
def handle_reconnection(live_video_id: str, last_event_id: str, connection: SSEConnection):
    # Fetch missed comments from Redis catch-up buffer
    # Find the score (timestamp) of the last event the client saw
    last_seen_timestamp = extract_timestamp(last_event_id)  # ULID → timestamp
    
    missed_comments = redis.zrangebyscore(
        f"catchup:{live_video_id}",
        f"({last_seen_timestamp}",  # exclusive lower bound
        "+inf",
        start=0,
        num=500  # cap to prevent overwhelming the client
    )
    
    # Replay missed comments
    for comment_data in missed_comments:
        comment = deserialize(comment_data)
        connection.send_sse_event(comment)
    
    # Resume normal streaming
    subscribe_to_live_stream(live_video_id, connection)
```

**Why Redis and not DynamoDB for catch-up?**

| | Redis Sorted Set | DynamoDB |
|---|---|---|
| Latency | Sub-millisecond | 5-10ms |
| Throughput | Extremely high for range queries | High, but has partition throughput limits |
| Data lifetime | Last 5 minutes only (TTL/trim) | All comments ever (much larger dataset) |
| Cost per query | ~Free (in-memory, no I/O) | Read capacity units consumed |

Redis is the right tool for short-term, high-frequency lookups. DynamoDB is the right tool for durable, long-term storage. We use both.

**Memory estimation for Redis catch-up buffer:**
- 1M concurrent videos × average 2 comments/sec × 300 seconds (5 min) × 200 bytes/comment
= 1M × 600 × 200B = 120 GB across all Redis shards
- With 16 Redis shards: ~7.5 GB per shard — very comfortable.
- Viral videos will have more comments but there are fewer of them. The math works.

#### Layer 3: Client-Side Resilience

Relying solely on SSE's built-in reconnection has limitations:
- Mobile apps backgrounded: SSE connection is killed by the OS. The `EventSource` API only works in the browser; mobile apps use custom SSE implementations that may not auto-reconnect.
- Long disconnections: 5+ minutes means the Redis catch-up buffer may not have all missed comments.
- Browser tabs: Inactive tabs in some browsers have throttled timers, delaying reconnection detection.

**Robust client-side implementation:**

```javascript
class LiveCommentClient {
  constructor(videoId) {
    this.videoId = videoId;
    this.lastCommentId = null; // persisted to localStorage
    this.seenIds = new Set();
    this.sse = null;
    this.reconnectAttempts = 0;
    this.maxReconnectAttempts = 10;
  }

  connect() {
    const url = `/api/v1/live-videos/${this.videoId}/comments/stream`;
    this.sse = new EventSource(url);
    
    this.sse.addEventListener('comment', (event) => {
      this.reconnectAttempts = 0; // reset on successful data
      const comment = JSON.parse(event.data);
      this.handleComment(comment);
    });

    this.sse.addEventListener('error', () => {
      this.handleDisconnect();
    });

    // Heartbeat watchdog: if no data in 45s, assume dead connection
    this.resetHeartbeatTimer();
  }

  handleComment(comment) {
    if (this.seenIds.has(comment.commentId)) return; // deduplicate
    this.seenIds.add(comment.commentId);
    this.lastCommentId = comment.commentId;
    
    // Persist position for recovery after app kill
    localStorage.setItem(`lastComment:${this.videoId}`, comment.commentId);
    
    // Trim seenIds set to prevent memory leak (keep last 5000)
    if (this.seenIds.size > 5000) {
      const idsArray = Array.from(this.seenIds);
      this.seenIds = new Set(idsArray.slice(-5000));
    }
    
    this.renderComment(comment);
    this.resetHeartbeatTimer();
  }

  async handleDisconnect() {
    if (this.sse) {
      this.sse.close();
      this.sse = null;
    }

    // Exponential backoff with jitter
    const baseDelay = Math.min(1000 * Math.pow(2, this.reconnectAttempts), 30000);
    const jitter = Math.random() * baseDelay * 0.5;
    const delay = baseDelay + jitter;
    this.reconnectAttempts++;

    if (this.reconnectAttempts > this.maxReconnectAttempts) {
      this.showReconnectButton(); // let user manually retry
      return;
    }

    await sleep(delay);

    // Catch up via HTTP first
    await this.catchUp();
    
    // Then reconnect SSE
    this.connect();
  }

  async catchUp() {
    if (!this.lastCommentId) return;

    try {
      const response = await fetch(
        `/api/v1/live-videos/${this.videoId}/comments` +
        `?cursor=${this.lastCommentId}&direction=newer&pageSize=200`
      );
      const { comments, hasMore } = await response.json();
      
      if (comments.length === 0) return;
      
      // Calculate gap duration
      const gapDuration = Date.now() - extractTimestamp(this.lastCommentId);
      
      if (gapDuration > 5 * 60 * 1000) {
        // Gap > 5 minutes: don't replay everything, just show recent
        this.showGapIndicator(`You missed comments while away`);
        // Fetch just the most recent 20 comments instead
        const recentResponse = await fetch(
          `/api/v1/live-videos/${this.videoId}/comments?pageSize=20`
        );
        const { comments: recentComments } = await recentResponse.json();
        recentComments.forEach(c => this.handleComment(c));
      } else {
        // Short gap: replay all missed comments
        if (comments.length > 50) {
          // Animate at 2-3x speed to catch up quickly
          this.showCatchUpIndicator(`Catching up on ${comments.length} comments...`);
        }
        comments.forEach(c => this.handleComment(c));
      }
    } catch (error) {
      console.error('Catch-up failed:', error);
      // Continue anyway — SSE will pick up from current moment
    }
  }

  resetHeartbeatTimer() {
    clearTimeout(this.heartbeatTimer);
    this.heartbeatTimer = setTimeout(() => {
      console.warn('Heartbeat timeout — assuming connection dead');
      this.handleDisconnect();
    }, 45000); // 45 seconds (heartbeat every 30s, 15s grace)
  }
  
  // Called when app is about to be backgrounded (mobile)
  onAppBackground() {
    if (this.sse) {
      this.sse.close();
      this.sse = null;
    }
    // Position is already persisted to localStorage
  }

  // Called when app returns to foreground
  onAppForeground() {
    this.lastCommentId = localStorage.getItem(`lastComment:${this.videoId}`);
    this.reconnectAttempts = 0;
    this.catchUp().then(() => this.connect());
  }
}
```

**Key details in this implementation:**

1. **Exponential backoff with jitter:** Prevents thundering herd when many clients disconnect simultaneously (e.g., Redis Pub/Sub shard goes down, all viewers on affected videos disconnect, all try to reconnect at once). Without jitter, they'd all retry at the same intervals, creating periodic spikes.

2. **Heartbeat watchdog:** SSE connections can die silently (half-open TCP connections). The server sends heartbeats every 30 seconds; if the client doesn't receive ANYTHING in 45 seconds, it proactively disconnects and reconnects. This catches dead connections faster than TCP keepalive (which typically has a 2-hour default timeout).

3. **Bounded seenIds set:** Without trimming, the deduplication set grows unboundedly. Keeping the last 5,000 IDs is enough to catch duplicates from the overlap between HTTP catch-up and SSE buffer, while preventing a memory leak.

4. **Graceful degradation for long gaps:** If you were disconnected for 30 minutes, replaying 30 minutes of comments would be overwhelming and irrelevant. Better to show a gap indicator and jump to the present.

5. **Mobile lifecycle awareness:** Mobile apps get killed by the OS. The position is persisted to localStorage so recovery works even after a full app restart.

#### Catch-Up Flow Summary

```
Disconnection Duration    Strategy
──────────────────────    ─────────────────────────────────────────────
< 30 seconds              SSE auto-reconnect with Last-Event-ID
                          Server replays from Redis Sorted Set
                          
30s - 5 minutes           Client-side catch-up via HTTP GET with
                          cursor=lastCommentId&direction=newer
                          Server queries Redis Sorted Set (fast)
                          
5 min - 1 hour            Client shows "You missed N comments"
                          Fetches only the most recent 20 comments
                          Server queries DynamoDB (Redis buffer expired)
                          
> 1 hour                  No replay. Start fresh from current position.
                          Video may have ended anyway.
```

#### Deduplication Deep Dive

Duplicates can arise from multiple sources:
1. **SSE + HTTP overlap:** Comments arriving via SSE while HTTP catch-up is in flight.
2. **SSE reconnection overlap:** The server may replay a few comments the client already received (if the Last-Event-ID processing has slight imprecision).
3. **Multiple SSE connections:** Edge case where old and new SSE connections briefly coexist during reconnection.

**Client-side deduplication** via a set of recent commentIds handles all of these cases. It's simple, O(1) per lookup, and foolproof.

**Why not server-side deduplication?** The server doesn't track what each individual client has seen (that would require per-client state, which doesn't scale to hundreds of millions of viewers). The server sends all relevant comments, and the client filters duplicates. This is the correct division of responsibility.

---

### Deep Dive 4: Graceful Server Shutdown and Deployments

This is often overlooked but critical for a production system with millions of long-lived connections.

#### The Problem

When we deploy a new version of the Realtime Delivery Service, we need to restart servers. Each server has ~100K active SSE connections. If we just kill the process:
- 100K viewers instantly disconnect
- All 100K try to reconnect simultaneously → thundering herd
- Catch-up buffer is hit with 100K queries at once
- User experience degrades significantly

#### Solution: Connection Draining

1. **Signal intent:** The deployment system marks the server as "draining" in the load balancer (remove from the pool of servers accepting NEW connections).
2. **Stop accepting new connections:** The server stops accepting new SSE connections but keeps existing ones alive.
3. **Gradual migration:** The server sends a special SSE event to connected clients telling them to reconnect:

```
event: reconnect
data: {"reason": "server_maintenance", "delay_max_ms": 30000}
```

4. **Staggered reconnection:** Each client picks a random delay between 0 and `delay_max_ms` before reconnecting. This spreads the reconnection wave over 30 seconds instead of all at once.
5. **Force close:** After a grace period (e.g., 60 seconds), the server force-closes any remaining connections and shuts down.

```python
async def graceful_shutdown(server):
    # Step 1: Stop accepting new connections
    server.stop_accepting()
    load_balancer.deregister(server)
    
    # Step 2: Signal all clients to reconnect elsewhere
    for connection in server.all_connections():
        connection.send_sse_event({
            "event": "reconnect",
            "data": {"reason": "server_maintenance", "delay_max_ms": 30000}
        })
    
    # Step 3: Wait for clients to drain (up to 60 seconds)
    deadline = now() + 60_000
    while server.connection_count() > 0 and now() < deadline:
        await sleep(1000)
    
    # Step 4: Force close remaining connections
    for connection in server.all_connections():
        connection.close()
    
    # Step 5: Unsubscribe from all Redis channels
    redis.unsubscribe_all()
    
    server.shutdown()
```

**Rolling deployments:** Deploy to a small percentage of servers at a time (canary → 5% → 25% → 50% → 100%). At each stage, verify error rates, reconnection success, and latency metrics before proceeding. This limits the blast radius of a bad deployment.

---

### Deep Dive 5: Monitoring, Observability, and Operational Concerns

A senior engineer should know what to monitor and how to detect problems before users notice.

#### Key Metrics

**Comment Service:**
- `comments.created.rate` — comments/sec (total and per-video)
- `comments.created.latency.p99` — write latency
- `comments.created.errors` — error rate by type (validation, DB, pub/sub)
- `redis.publish.latency.p99` — pub/sub publish latency
- `dynamodb.write.latency.p99` — database write latency
- `dynamodb.throttled.count` — indicates hot partition issues

**Realtime Delivery Service:**
- `sse.connections.active` — total active connections (per server and global)
- `sse.connections.per_video` — distribution of connections per video (detect mega-streams)
- `sse.messages.delivered.rate` — messages delivered/sec
- `sse.delivery.latency.p99` — time from Redis message receipt to SSE write (should be < 5ms)
- `redis.subscription.count` — number of active Redis subscriptions per server
- `reconnection.rate` — spikes indicate network issues or server problems
- `catchup.requests.rate` — catch-up query rate
- `catchup.latency.p99` — catch-up query latency

**End-to-End:**
- `e2e.comment.delivery.latency.p99` — time from comment creation to viewer receipt
  - Measured by synthetic monitoring: a bot posts a comment and another bot (connected via SSE) measures receipt time
  - Target: < 200ms at p99 under normal conditions
- `e2e.comment.delivery.success_rate` — percentage of comments successfully delivered to at least 99% of viewers within 5 seconds

**Redis:**
- `redis.memory.used` — per shard
- `redis.pubsub.channels` — number of active channels
- `redis.pubsub.patterns` — should be 0 (we don't use pattern subscriptions)
- `redis.connected_clients` — per shard
- `redis.cpu_utilization` — per shard

#### Alerting

| Alert | Condition | Action |
|---|---|---|
| High E2E latency | p99 > 500ms for 5 min | Page on-call. Check Redis latency, server CPU, network. |
| Comment write failures | Error rate > 1% for 2 min | Page on-call. Check DynamoDB, network. |
| SSE connection spike/drop | > 20% change in 1 min | Investigate. Could be deployment, network issue, or load balancer problem. |
| Redis shard overloaded | CPU > 80% for 5 min | Auto-scale or redistribute shards. |
| Mega-stream detected | Single video > 1M viewers | Alert team. Verify sampling/CDN mode activated. |
| Catch-up buffer miss rate | > 5% of catch-up queries return empty (when they shouldn't) | Check Redis sorted set TTLs, verify write path. |

#### Distributed Tracing

Each comment should carry a trace ID through the entire pipeline:

```
Client POST → API Gateway → Comment Service → DynamoDB write
                                            → Redis PUBLISH
                                            → Redis ZADD
                                                    ↓
                                            Redis Pub/Sub delivery
                                                    ↓
                                            Realtime Delivery Server
                                                    ↓
                                            SSE write to client
```

Using OpenTelemetry or a similar framework, we can trace a single comment's journey and identify bottlenecks. The trace ID can be included in the SSE event as metadata (not shown to the user) for end-to-end correlation.

---

### Deep Dive 6: What Happens When a Video Ends?

This is a lifecycle concern that interviewers sometimes ask about.

#### When a video transitions from LIVE to ENDED:

1. **The Live Video Service publishes a `video.ended` event** (via an internal event bus like Kafka, or a direct webhook/API call).
2. **Comment Service:**
   - Stops accepting new comments for this video (returns 422 to POST requests).
   - Can optionally keep the GET endpoint active for historical viewing.
3. **Realtime Delivery Service:**
   - Sends a final SSE event to all viewers:
     ```
     event: stream_ended
     data: {"liveVideoId": "vid_abc123", "message": "This live video has ended."}
     ```
   - Closes all SSE connections for this video.
   - Unsubscribes from the Redis Pub/Sub channel.
4. **Redis cleanup:**
   - The Pub/Sub channel `comments:vid_abc123` is automatically removed when the last subscriber unsubscribes.
   - The catch-up sorted set `catchup:vid_abc123` has a TTL and will auto-expire in 10 minutes.
5. **DynamoDB:**
   - Comments remain for historical viewing.
   - A TTL attribute `expiresAt` can be set (e.g., 90 days after video ends) to automatically clean up old comments and save storage costs.
   - Alternatively, comments can be archived to S3 (via DynamoDB Streams → Lambda → S3) before TTL expiration.

---

### Deep Dive 7: Data Consistency and Ordering

#### Can comments arrive out of order?

Yes, and this is expected. Multiple Comment Service instances process POST requests concurrently. Two comments posted at nearly the same time might:
- Hit different Comment Service instances
- Be written to DynamoDB in a different order than they were submitted
- Be published to Redis Pub/Sub in a different order
- Arrive at the Realtime Delivery Server in a different order

**Is this a problem?** For a live comment feed, slight reordering (within a few hundred milliseconds) is imperceptible and acceptable. Comments don't have causal dependencies (we excluded threading/replies). A viewer seeing Comment B (posted at t=100ms) before Comment A (posted at t=50ms) doesn't break the experience.

**Mitigation (if needed):**
- The client can maintain a small buffer (e.g., 200ms) and sort comments by `createdAt` before rendering. This smooths out minor reordering at the cost of 200ms added latency.
- For our use case, this is probably not worth the complexity. Mention it as an option if the interviewer pushes.

#### What about duplicate comments in the database?

If the Comment Service crashes after writing to DynamoDB but before returning 201 to the client, the client may retry with the same Idempotency-Key. The server checks Redis for the Idempotency-Key and returns the original response. If the Redis key expired (unlikely for a retry within seconds, but possible), the worst case is a duplicate comment in the database. This is a minor issue and can be handled by periodic deduplication jobs or simply accepted.

---

## Complete Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                           CLIENTS                                    │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐              │
│  │  Commenter   │    │   Viewer    │    │   Viewer    │              │
│  │  (POST)      │    │   (SSE)     │    │   (SSE)     │              │
│  └──────┬───────┘    └──────┬──────┘    └──────┬──────┘              │
│         │                   │                   │                     │
└─────────┼───────────────────┼───────────────────┼────────────────────┘
          │                   │                   │
          │ HTTP POST         │ SSE               │ SSE
          │                   │                   │
    ┌─────▼─────┐      ┌─────▼─────────────▼─────┐
    │  L4 Load  │      │   L7 Load Balancer      │
    │  Balancer │      │   (consistent hash on    │
    │  (round   │      │    liveVideoId)          │
    │   robin)  │      └─────┬─────────────┬──────┘
    └─────┬─────┘            │             │
          │                  │             │
    ┌─────▼──────────┐  ┌───▼────┐   ┌───▼────┐
    │   Comment      │  │ RDS-1  │   │ RDS-2  │   ...  (Realtime Delivery Servers)
    │   Service      │  │        │   │        │
    │   (stateless,  │  │ In-mem │   │ In-mem │
    │   multiple     │  │ map:   │   │ map:   │
    │   instances)   │  │ vid→   │   │ vid→   │
    │                │  │ [conns]│   │ [conns]│
    └──┬──┬──┬───────┘  └───▲────┘   └───▲────┘
       │  │  │              │             │
       │  │  │   subscribe  │  subscribe  │
       │  │  │   ┌──────────┴─────────────┘
       │  │  │   │
       │  │  │   │         ┌──────────────────────────┐
       │  │  └───┼────────►│                          │
       │  │      │         │    Redis Cluster          │
       │  │ ZADD │ PUBLISH │    (sharded by            │
       │  └──────┼────────►│     hash(liveVideoId))    │
       │         │         │                          │
       │         │         │  Pub/Sub channels:       │
       │         │         │    comments:{videoId}    │
       │         │         │                          │
       │         │         │  Sorted Sets:            │
       │         │         │    catchup:{videoId}     │
       │         │         │    (5 min TTL)           │
       │         │         │                          │
       │         │         │  Keys:                   │
       │         │         │    idempotency:{key}     │
       │         │         │    viewer_count:{videoId} │
       │         │         └──────────────────────────┘
       │         │
       │         │ (subscribe to  
       │         │  Redis channels
       │         │  for videos with
       │         │  local viewers)
       │
       │ Write
       ▼
  ┌──────────────┐
  │   DynamoDB   │
  │              │
  │  PK: videoId │
  │  SK: ULID    │
  │  TTL: 90 days│
  └──────────────┘
  
  
  ┌──────────────────────────────────────────────────┐
  │  MEGA-STREAM PATH (activated when viewers > 10M) │
  │                                                   │
  │  Comment Service → Sampling Service               │
  │                      │                            │
  │                      ▼                            │
  │                  CDN (CloudFront)                  │
  │                      │                            │
  │                      ▼                            │
  │              Clients poll CDN every 1-2s          │
  └──────────────────────────────────────────────────┘

  ┌──────────────────────────────────────────────────┐
  │  SUPPORTING SERVICES                              │
  │                                                   │
  │  Stream Monitor Service                           │
  │    - Tracks viewer counts and comment rates       │
  │    - Triggers mode transitions                    │
  │    - Alerts on anomalies                          │
  │                                                   │
  │  Live Video Service (external)                    │
  │    - Provides video status (LIVE/ENDED)           │
  │    - Publishes lifecycle events                   │
  └──────────────────────────────────────────────────┘
```

---

## End-to-End Flow Summary

### Happy Path: Posting and Viewing a Comment

```
Timeline:
t=0ms    Commenter taps "Send" on "GOOOAL!"
t=5ms    Client sends POST to API Gateway
t=10ms   API Gateway validates JWT, forwards to Comment Service
t=12ms   Comment Service generates ULID, validates video is live
t=15ms   Comment Service writes to DynamoDB (5ms write)
t=20ms   Comment Service publishes to Redis Pub/Sub
t=20ms   Comment Service adds to Redis catch-up sorted set
t=21ms   Comment Service returns 201 to commenter
t=22ms   Redis delivers message to subscribed Realtime Delivery Servers
t=23ms   RDS looks up local connections for this videoId
t=24ms   RDS writes SSE event to each connection's TCP buffer
t=25ms   OS sends TCP packets to viewers
t=50-150ms  Viewers receive SSE event (network latency varies)
t=55-155ms  Client JavaScript parses event, deduplicates, renders

Total server-side: ~15ms
Total end-to-end: ~50-200ms depending on network
```

### Viewer Joins a Live Video

```
t=0ms    Viewer opens live video page
t=1ms    Client opens SSE connection to /comments/stream
t=50ms   L7 LB routes to RDS-7 via consistent hash
t=51ms   RDS-7 adds connection to subscription map
t=52ms   RDS-7 subscribes to Redis channel (if first viewer for this video on RDS-7)
t=53ms   SSE connection established — client starts buffering incoming comments
t=55ms   Client simultaneously sends GET /comments?pageSize=20
t=60ms   Comment Service queries DynamoDB for 20 most recent comments
t=70ms   Client receives historical comments
t=71ms   Client merges history + SSE buffer, deduplicates, renders
         User sees recent comments and new ones start appearing in real-time
```

### Viewer Disconnects and Reconnects

```
t=0      WiFi drops. SSE connection broken.
t=0-30s  Comments continue flowing. Viewer misses them.
t=30s    WiFi restored. Browser auto-reconnects SSE with Last-Event-ID.
t=30.05s RDS-7 receives reconnection request.
t=30.06s RDS-7 queries Redis catch-up sorted set: ZRANGEBYSCORE catchup:vid_abc (lastTimestamp +inf
t=30.07s Redis returns 45 missed comments.
t=30.08s RDS-7 replays 45 comments as SSE events.
t=30.5s  Client receives and renders missed comments.
t=30.5s+ Normal SSE streaming resumes. Viewer is caught up.
```

---

## Potential Interview Questions and Answers

**Q: Why not use Kafka instead of Redis Pub/Sub?**
A: Kafka topics are heavyweight (partition allocation, ISR management, controller coordination). We'd need ~1M topics for 1M concurrent videos, and topics constantly being created/destroyed as videos start/end. Kafka isn't designed for this pattern. Redis Pub/Sub channels are ephemeral hash map entries — O(1) to create/destroy. We don't need Kafka's durability (DynamoDB handles that) or ordering guarantees (comments don't need strict ordering). Redis Pub/Sub's fire-and-forget model is a perfect match.

**Q: What if Redis goes down?**
A: Redis is used for two purposes: Pub/Sub (real-time delivery) and Sorted Sets (catch-up buffer). If a Redis shard goes down:
- Real-time delivery for videos on that shard stops. Viewers don't see new comments until Redis recovers.
- The catch-up buffer for those videos is lost.
- DynamoDB still has all comments. The system is degraded but not broken.
- Recovery: Redis Sentinel or Cluster provides automatic failover to a replica (typically < 30 seconds). During the gap, comments are still persisted to DynamoDB. Viewers who reconnect after Redis recovers can catch up via the HTTP endpoint (which queries DynamoDB as a fallback if Redis is empty).
- We should have Redis replicas for HA. With Redis Sentinel: 1 primary + 2 replicas per shard, automatic failover in ~10-30 seconds.

**Q: What if DynamoDB goes down?**
A: DynamoDB is highly available by design (multi-AZ replication). If it's truly unavailable:
- Comment creation fails (returns 503 to the commenter).
- Historical comment retrieval fails.
- Real-time delivery still works (Redis Pub/Sub is independent of DynamoDB).
- We could add a write-aside queue (SQS) to buffer comments during DynamoDB outages and drain them when it recovers. This adds complexity but improves availability for writes.

**Q: How do you handle a single video with millions of comments (storage)?**
A: DynamoDB handles this well because:
- All comments for a video share a partition key, but DynamoDB automatically splits hot partitions across storage nodes (adaptive capacity).
- We use on-demand capacity mode to handle spikes.
- For very old comments on ended videos, TTL auto-deletes them (or we archive to S3 first via DynamoDB Streams).
- Cursor pagination ensures we never scan the full partition — we always seek to a specific sort key position.

**Q: How do you prevent comment spam?**
A: (Out of scope, but worth a brief answer): Rate limiting at the API Gateway (token bucket per user, e.g., 5 comments/sec). Content moderation pipeline (async — publish comment to a moderation queue, flag and remove if inappropriate). Account-level restrictions (new accounts can't comment on large streams).

**Q: Why not use a message queue (SQS/RabbitMQ) between Comment Service and Realtime Delivery?**
A: Message queues provide exactly-once or at-least-once delivery to a single consumer (or consumer group). We need fan-out: one comment delivered to MANY servers. That's the pub/sub pattern, not the queue pattern. You could use SNS (pub/sub) → SQS (per-server queue), but that adds latency and operational complexity compared to Redis Pub/Sub. And at 2M messages/sec, the cost of SNS+SQS would be significant.

**Q: What about geographic distribution?**
A: For a global service like Facebook:
- Deploy the full stack in multiple regions (US-East, EU-West, AP-Southeast, etc.)
- Route viewers to the nearest region via DNS-based load balancing (e.g., Route 53 latency-based routing).
- Comments are written to the local region's DynamoDB (using DynamoDB Global Tables for cross-region replication).
- Redis Pub/Sub is region-local. Cross-region comment delivery happens via DynamoDB Global Tables replication (which feeds into the local region's Pub/Sub). This adds ~100-500ms latency for cross-region viewers but avoids the complexity of cross-region Pub/Sub.
- For mega-streams, the CDN-based approach naturally handles global distribution.

**Q: How do you test this system?**
A: 
- **Unit tests:** Comment Service business logic, pagination, cursor handling.
- **Integration tests:** End-to-end flow with local DynamoDB and Redis instances.
- **Load tests:** Simulate millions of SSE connections using tools like `k6`, `Gatling`, or custom SSE load generators. Measure latency, throughput, memory, and CPU under load.
- **Chaos engineering:** Kill Redis shards, DynamoDB throttling simulation, network partition between services. Verify graceful degradation.
- **Synthetic monitoring in production:** Bots that post comments and measure delivery latency 24/7.