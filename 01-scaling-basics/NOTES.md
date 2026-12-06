# 01 — Scaling basics: from 1 user to 1 million

**Goal (60–75 min):** learn the 7 building blocks almost every design uses, by watching one app grow. By the end you should be able to draw this from memory and explain why each box is there:

```
            users
              |
             DNS
              |
            CDN  (images, JS, CSS)
              |
        load balancer
        /     |      \
     app     app     app        <- stateless, identical, add more when busy
        \     |      /
     cache (Redis)   queue  ->  workers
          |
   primary DB  ->  read replicas
```

You already know most of these from your job. The new part is knowing **when and why** to add each one.

## The story: a restaurant that keeps getting busier

Think of your app as a restaurant. Each stage below is a problem that appears as you grow, and the box you add to fix it.

### Stage 1 — One server does everything (1 – 1,000 users)

```
users -> [ one server: Node app + Postgres ]
```

One restaurant, one cook, the pantry in the kitchen. Perfectly fine to start. Problems: if the server dies, you're down; when it's full, you can't grow.

### Stage 2 — Separate the database (1,000 – 10,000)

```
users -> [ app server ] -> [ database server ]
```

Move the pantry to its own building. App and DB can now be sized separately, and the DB doesn't fight the app for memory and CPU.

### Stage 3 — Many app servers + a load balancer (10,000 – 100,000)

```
users -> [ load balancer ] -> [ app ] [ app ] [ app ] -> [ database ]
```

Open more identical counters, with a host at the door sending each customer to a free one.

- **Vertical scaling** = a bigger server (more CPU/RAM). Easy, but has a ceiling and is a single point of failure.
- **Horizontal scaling** = more servers. No ceiling, survives one dying. This is the default answer in interviews.
- Requires **stateless** app servers: no user sessions kept in a server's memory, because the next request may hit a different server. Sessions go in a shared store (Redis) or a token (JWT).

### Stage 4 — Add a cache (when the database becomes the bottleneck)

```
app -> [ cache: Redis ] --miss--> [ database ]
```

Keep the most-ordered dishes ready on a warm shelf. Reading from memory takes about 1 ms; a database query often 10–100 ms.

- **Cache-aside** (most common): check the cache; on a miss, read the DB and store the result in the cache with a TTL (expiry time).
- Hard part: **stale data**. When the data changes, delete or update the cache entry, or accept a short TTL.
- Rule of thumb: cache data that is **read often and changes rarely** (product pages, user profiles, config).

### Stage 5 — Database replicas (reads still too heavy)

```
writes -> [ primary DB ] --copies--> [ replica ] [ replica ]  <- reads
```

Most apps read far more than they write (often 10:1 or more). Send writes to the **primary** and spread reads across **replicas**.

- Catch: **replication lag**. A replica can be a few milliseconds to seconds behind. A user who just updated their profile might read the old version from a replica. Fix: read your own recent writes from the primary.
- Bonus: if the primary dies, a replica can be promoted.

### Stage 6 — CDN for static files

```
users -> [ CDN edge server near the user ] -> (only on a miss) your servers
```

Images, videos, JS and CSS are served from servers close to the user (a Bangalore user hits a Mumbai or Chennai edge, not your server in the US). Faster for users, and huge load off your app.

### Stage 7 — A message queue for slow work

```
app -> [ queue: SQS / Kafka / BullMQ ] -> [ worker ] [ worker ]
```

Some work doesn't need to finish before you reply: sending emails, resizing images, generating reports. The app drops a message in a queue and replies immediately; **workers** process the queue in the background.

- Smooths out spikes (the queue absorbs the burst; workers catch up).
- If a worker crashes, the message stays in the queue and is retried. This means a job can run **twice**, so handlers must be **idempotent** (running twice = same result as once).

### Stage 8 — Sharding (one primary DB can't handle the writes)

Split the data across several databases by a key, e.g., users A–M on DB 1, N–Z on DB 2 (in practice, by a hash of the user ID). Each database handles part of the writes. This is powerful but painful (queries across shards, rebalancing), so it's the **last** step, not the first. In interviews, mention it only when the numbers demand it.

## Back-of-the-envelope estimation

Interviewers want rough numbers to justify your boxes. You need only a few facts:

| Fact | Value |
| --- | --- |
| Seconds in a day | ~86,400, round to **100,000** (10⁵) |
| 1 million requests a day | ≈ **10 per second** on average |
| Peak traffic | ≈ **2–3×** the average |
| One app server (simple API) | roughly **1,000** requests a second |
| One Postgres server | a few **thousand** simple queries a second |
| Redis | **100,000+** operations a second |

Example: 10 million daily users, each making 20 requests a day.
- 10M × 20 = 200M requests a day
- 200M ÷ 100,000 s = **2,000 requests a second** on average, ~**5,000** at peak
- At ~1,000 per server, that's about **5 app servers**, plus a couple of spares

The answer doesn't need to be exact. It needs to be **reasonable and explained**.

## Words to use in interviews

| Term | Meaning in one line |
| --- | --- |
| Latency | How long one request takes |
| Throughput | How many requests per second the system handles |
| Single point of failure (SPOF) | One box whose failure takes everything down |
| Stateless | The server keeps no user data between requests, so any server can handle any request |
| Availability | % of time the system works (99.9% ≈ 8.8 hours down a year) |
| Read-heavy / write-heavy | Which kind of traffic dominates; decides cache vs replicas vs sharding |

## Next

Do `EXERCISE.md` in this folder: write your answers in that file, then send them to me for review.
