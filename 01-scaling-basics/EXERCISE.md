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



### Q2. The single server is struggling. What do you change first, and why?

**Answer:**



### Q3. You now run 4 app servers behind a load balancer. Users report being randomly logged out. What's the likely cause and the fix?

**Answer:**



### Q4. The database CPU is at 90%, almost all from menu reads. Name two ways to reduce it, and the catch of each.

**Answer:**



### Q5. A restaurant updates its menu, but some users still see the old prices for a few minutes. Why, and what could you do?

**Answer:**



### Q6. After an order is placed, the app sends an SMS, an email and a push notification. This makes `POST /orders` take 2 seconds. How do you make it fast? What new problem must you handle?

**Answer:**



### Q7. Draw the final architecture

Using boxes and arrows in text (like the diagrams in NOTES.md), draw your design for 5 million daily users. Label each box with what it's for.

**Answer:**

```



```
