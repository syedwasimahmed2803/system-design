# Exercise 01 — Scale a food-delivery menu API

Write your answers under each question, in your own words. Short is fine. There's no single right answer: what matters is the **reason** you give.

**The app:** a food-delivery app (think Swiggy). Today it's one server running a Node API and Postgres. The main endpoint is `GET /restaurants/:id/menu`, which returns a restaurant's menu. Menus change a few times a day. Users also place orders with `POST /orders`.

---

### Q1. Estimate the traffic

The app grows to **5 million daily users**. Each opens about **10 menus** a day, and **1 in 10 users** places an order.

- a) Menu requests per second, on average and at peak?
- b) Order requests per second, on average?
- c) Is this system read-heavy or write-heavy? By roughly how much?

**Answer:**
Menus: 5M users × 10 menus = 50M a day. ÷ 100,000 seconds = 500 a second, not 50, and roughly 1,000–1,500 at peak. You were off by 10×, probably from dividing by 10 one time too many.
Orders: 5M × 1/10 = 500,000 a day, so 5 a second. Correct.
Ratio: compare requests, not users. 500 reads to 5 writes per second is 100:1 read-heavy, not 10:1. "1 in 10 users orders" is about users, not requests.


### Q2. The single server is struggling. What do you change first, and why?

**Answer:**
Recognize bottle neck-> check CPU, memory and database load., handle caching, since this is a read heavy operation with menu's not changing often


### Q3. You now run 4 app servers behind a load balancer. Users report being randomly logged out. What's the likely cause and the fix?

**Answer:**
sessions stored in each server's memory.
Store sessions in a shared store like Redis, which every server can read, or
Use stateless tokens (JWT), so there's no server-side session at all.

### Q4. The database CPU is at 90%, almost all from menu reads. Name two ways to reduce it, and the catch of each.

**Answer:**
Handle caching, stale data: you need to invalidate or update the cache when a menu changes. Since menus change only a few times a day, that's cheap here.
read replicas. The catch is replication lag: a replica can be slightly behind the primary.
A bigger database server (vertical scaling) would help, with the catch being cost and a hard ceiling.


### Q5. A restaurant updates its menu, but some users still see the old prices for a few minutes. Why, and what could you do?

**Answer:**
Why: the old menu is still in the cache (or the CDN) until its TTL expires.
ix: when a restaurant updates its menu, delete or update that menu's cache key immediately. You can also use a shorter TTL as a safety net.
"Read your own writes from the primary" is a real technique, but it's for replication lag, so the restaurant owner sees their own change. It doesn't help all the other users who are hitting the cache.


### Q6. After an order is placed, the app sends an SMS, an email and a push notification. This makes `POST /orders` take 2 seconds. How do you make it fast? What new problem must you handle?

**Answer:**
Fix: Save the order, put "send SMS/email/push" messages on a queue, reply immediately, and let workers send the notifications.
The new problem a queue creates: queues usually deliver at least once, so if a worker crashes halfway, the message is retried and the user might get two SMS. Workers must be idempotent, for example by recording "notification for order 123 sent" and skipping it if it's already recorded. Also mention retries and a dead-letter queue for messages that keep failing.


### Q7. Draw the final architecture

Using boxes and arrows in text (like the diagrams in NOTES.md), draw your design for 5 million daily users. Label each box with what it's for.

**Answer:**
                 users
                   |
                  DNS
                   |
           CDN (menu images, JS)
                   |
             load balancer
            /      |      \
         app      app      app          stateless; sessions in Redis or JWT
          |        |        |
   +------+--------+--------+-------+
   |              |                 |
 Redis          primary DB        queue (order notifications)
 (menu cache,   (writes: orders)    |
  sessions)       |  copies          workers -> SMS / email / push
                read replicas
                (menu reads on cache miss)
