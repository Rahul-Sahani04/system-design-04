# system-design-04
Learning system design fundamentals



Here's the full breakdown as a working checklist, ordered by phase.

| # | Phase | Guide | Summary | Importance | Difficulty | Time |
|---|-------|-------|---------|------------|------------|------|
| 1 | APIs & networking | [How does REST API work?](https://bytebytego.com/guides/how-does-rest-api-work) | HTTP verbs, statelessness, resource modeling | High | Easy | 15 min |
| 2 | APIs & networking | [8 Tips for Efficient API Design](https://bytebytego.com/guides/8-tips-for-efficient-api-design) | Pagination, versioning, rate limiting, idempotency | High | Easy | 15 min |
| 3 | APIs & networking | [What is a Load Balancer?](https://bytebytego.com/guides/what-is-a-load-balancer) | How traffic gets distributed across servers | High | Easy | 10 min |
| 4 | APIs & networking | [Load Balancer vs API Gateway](https://bytebytego.com/guides/what-are-the-differences-between-a-load-balancer-and-an-api-gateway) | Where each sits in the request path | High | Medium | 15 min |
| 5 | APIs & networking | [Reverse Proxy vs API Gateway vs LB](https://bytebytego.com/guides/reverse-proxy-vs-api-gateway-vs-load-balancer) | Disambiguates three commonly confused layers | Medium | Medium | 15 min |
| 6 | APIs & networking | [Polling vs Webhooks, SSE, WebSocket](https://bytebytego.com/guides/shortlong-polling-sse-websocket) | Real-time communication patterns and tradeoffs | High | Medium | 20 min |
| 7 | Databases & storage | [CAP Theorem](https://bytebytego.com/guides/cap-theorem-one-of-the-most-misunderstood-terms) | Consistency/availability/partition-tolerance tradeoffs | High | Medium | 15 min |
| 8 | Databases & storage | [What does ACID mean?](https://bytebytego.com/guides/what-does-acid-mean) | Transaction guarantees in relational DBs | High | Easy | 10 min |
| 9 | Databases & storage | [Types of Databases](https://bytebytego.com/guides/types-of-databases) | SQL vs NoSQL vs other models, when to use each | High | Easy | 15 min |
| 10 | Databases & storage | [A Crash Course on Database Sharding](https://bytebytego.com/guides/a-crash-course-in-database-sharding) | Splitting data across nodes to scale writes | High | Hard | 25 min |
| 11 | Databases & storage | [Read Replica Pattern](https://bytebytego.com/guides/read-replica-pattern) | Scaling reads via secondary replicas | Medium | Medium | 15 min |
| 12 | Databases & storage | [Consistent Hashing Explained](https://bytebytego.com/guides/consistent-hashing) | Distributing keys with minimal reshuffling on scale changes | High | Hard | 25 min |
| 13 | Caching & performance | [The Ultimate Redis 101](https://bytebytego.com/guides/the-ultimate-redis-101) | Core Redis data structures and use cases | High | Easy | 20 min |
| 14 | Caching & performance | [Top 5 Caching Strategies](https://bytebytego.com/guides/top-5-caching-strategies) | Cache-aside, write-through, write-behind, etc. | High | Medium | 15 min |
| 15 | Caching & performance | [Cache Eviction Policies](https://bytebytego.com/guides/most-popular-cache-eviction) | LRU, LFU, FIFO and when each fits | Medium | Easy | 10 min |
| 16 | Caching & performance | [A Beginner's Guide to CDN](https://bytebytego.com/guides/a-beginner's-guide-to-cdn-content-delivery-network) | Caching content close to users | Medium | Easy | 15 min |
| 17 | Distributed systems | [Explaining 5 Unique ID Generators](https://bytebytego.com/guides/explaining-5-unique-id-generators-in-distributed-systems) | UUID, Snowflake, and other ID schemes at scale | High | Medium | 20 min |
| 18 | Distributed systems | [Types of Message Queues](https://bytebytego.com/guides/types-of-message-queue) | Queue models and delivery guarantees | High | Medium | 15 min |
| 19 | Distributed systems | [8 Must-Know Scalability Strategies](https://bytebytego.com/guides/8-must-know-scalability-strategies) | Horizontal/vertical scaling, caching, LB combined | High | Medium | 20 min |
| 20 | Distributed systems | [Top 6 Cases to Apply Idempotency](https://bytebytego.com/guides/top-6-cases-to-apply-idempotency) | Why retries need idempotent operations | High | Medium | 15 min |
| 21 | Distributed systems | [Why Do We Need a Distributed Lock?](https://bytebytego.com/guides/why-do-we-need-to-use-a-distributed-lock) | Coordinating access to shared resources across nodes | Medium | Hard | 20 min |
| 22 | Security | [Sessions, Tokens, JWT, SSO, OAuth Explained](https://bytebytego.com/guides/explaining-sessions-tokens-jwt-sso-and-oauth-in-one-diagram) | Overview of the main auth mechanisms | High | Medium | 20 min |
| 23 | Security | [JWT 101: Key to Stateless Auth](https://bytebytego.com/guides/jwt-101-key-to-stateless-authentication) | JWT structure, signing, and verification | High | Medium | 15 min |
| 24 | Security | [OAuth 2.0 Flows](https://bytebytego.com/guides/oauth-20-flows) | Authorization code, client credentials, and other flows | Medium | Hard | 20 min |
| 25 | Security | [Storing Passwords Safely](https://bytebytego.com/guides/how-to-store-passwords-in-the-database) | Hashing, salting, safe credential storage | High | Easy | 15 min |
| 26 | Case studies & interviews | [How to Ace System Design Interviews](https://bytebytego.com/guides/how-to-ace-system-design-interviews-like-a-boss) | Framework for approaching design interview questions | High | Easy | 15 min |
| 27 | Case studies & interviews | [Designing a Chat Application](https://bytebytego.com/guides/how-do-we-design-a-chat-application-like-whatsapp-facebook-messenger-or-discord) | Applies queues, WebSockets, storage to a real system | High | Hard | 30 min |
| 28 | Case studies & interviews | [Design Gmail](https://bytebytego.com/guides/design-gmail) | Applies storage, search, scaling to an email system | Medium | Hard | 25 min |
| 29 | Case studies & interviews | [Design Stack Overflow](https://bytebytego.com/guides/how-will-you-design-the-stack-overflow-website) | Applies caching, DB design, read-heavy scaling | Medium | Hard | 25 min |

**Total: ~8.5 hours of reading**, spread across the 6 phases. Realistic pace: 2 phases/week alongside your Spring Boot curriculum, finishing in about 3 weeks.

Two notes on using this table:
- **Items 10, 12, 17** (sharding, consistent hashing, unique ID generators) are the highest-leverage reads for your URL Shortener — do those before you write a line of that project's code.
- After each phase, close the tab and sketch the relevant piece of your own capstone from memory before checking your work against the guide. That's what actually moves this from "read about" to "can design."




I'd sequence it, mapped to what you're already building.

**1. APIs & networking** — you're frontend-heavy in practice, so this phase is mostly filling backend-facing gaps.
- *How does REST API work*, *Load Balancer vs API Gateway*, *Reverse Proxy vs API Gateway vs Load Balancer*, *8 Tips for Efficient API Design*, *Polling vs Webhooks* (SSE/WebSocket)

**2. Databases & storage** — this directly feeds your Task Management API and URL Shortener + Analytics Engine capstones.
- *CAP Theorem*, *What does ACID mean*, *Types of Databases* (SQL vs NoSQL), *A Crash Course on Database Sharding*, *Read Replica Pattern*, *Consistent Hashing Explained* — consistent hashing especially, it's the backbone of any URL shortener's key distribution.

**3. Caching & performance** — again ties straight into the Analytics Engine.
- *The Ultimate Redis 101*, *Top 5 Caching Strategies*, *Cache Eviction Policies*, *A Beginner's Guide to CDN*

**4. Distributed systems** — this is where your Job Pipeline API and Stream Event Pipeline (RabbitMQ) live.
- *Explaining 5 Unique ID Generators* (exactly the problem a URL shortener needs solved), *Types of Message Queues*, *8 Must-Know Scalability Strategies*, *Top 6 Cases to Apply Idempotency*, *Why Do We Need a Distributed Lock*

**5. Security** — overlaps with the "security fundamentals" module in your cloud learning path.
- *Sessions, Tokens, JWT, SSO, and OAuth Explained*, *JWT 101*, *OAuth 2.0 Flows*, *Storing Passwords Safely*

**6. Case studies & interview prep** — apply everything above.
- *How to Ace System Design Interviews*, *Designing a Chat Application*, *Design Gmail*, *How Will You Design the Stack Overflow Website*
