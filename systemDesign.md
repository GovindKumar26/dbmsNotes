# System Design Notes

## Table of Contents
1. [Introduction to System Design](#introduction-to-system-design)
2. [Key Concepts and Principles](#key-concepts-and-principles)
3. [Scalability](#scalability)
4. [Load Balancing](#load-balancing)
5. [Caching](#caching)
6. [Database Design](#database-design)
7. [Content Delivery Network (CDN)](#content-delivery-network-cdn)
8. [Message Queues](#message-queues)
9. [Microservices Architecture](#microservices-architecture)
10. [API Design](#api-design)
11. [System Design Examples](#system-design-examples)
12. [Design Patterns](#design-patterns)

---

## Introduction to System Design

### What is System Design?

**System Design** is the process of defining the architecture, components, modules, interfaces, and data for a system to satisfy specified requirements.

**Key Aspects:**
- Designing scalable, reliable, and maintainable systems
- Making trade-offs between different approaches
- Understanding how different components interact
- Planning for growth and changing requirements

### Why is System Design Important?

1. **Scalability**: Handle growing user base and data
2. **Performance**: Ensure fast response times
3. **Reliability**: System works consistently without failures
4. **Maintainability**: Easy to update and debug
5. **Cost-Efficiency**: Optimize resource usage
6. **Interview Preparation**: Common in tech interviews

### System Design Process

```
1. Understand Requirements
   ├── Functional Requirements (What should the system do?)
   └── Non-Functional Requirements (Performance, Scalability, etc.)
   
2. Capacity Estimation
   ├── Traffic estimates
   ├── Storage requirements
   └── Bandwidth needs
   
3. System Interface Definition
   └── Define APIs
   
4. Data Model Design
   ├── Database schema
   └── Data flow
   
5. High-Level Design
   └── Draw architecture diagram
   
6. Detailed Design
   ├── Deep dive into components
   └── Address bottlenecks
   
7. Identifying and Resolving Bottlenecks
   └── Optimize weak points
```

---

## Key Concepts and Principles

### 1. CAP Theorem

**CAP Theorem** states that a distributed system can satisfy only 2 out of 3 guarantees simultaneously:

#### C - Consistency
- Every read receives the most recent write
- All nodes see the same data at the same time
- **Example**: Banking systems (account balance must be consistent)

#### A - Availability
- Every request receives a response (success or failure)
- System remains operational even if some nodes fail
- **Example**: Social media feeds (better to show slightly old data than no data)

#### P - Partition Tolerance
- System continues to operate despite network failures
- Can handle communication breakdowns between nodes
- **Essential** for distributed systems

```
┌─────────────────────────────────────┐
│         CAP Theorem Triangle        │
├─────────────────────────────────────┤
│                                     │
│            Consistency              │
│               /  \                  │
│              /    \                 │
│             /      \                │
│            /   CA   \               │
│           /  (RDBMS) \              │
│          /            \             │
│         /              \            │
│        /       CP       \           │
│       /    (MongoDB,     \          │
│      /     HBase)         \         │
│     /                      \        │
│    /           AP           \       │
│   /        (Cassandra,       \      │
│  /          DynamoDB)         \     │
│ /                              \    │
│/________________________________\   │
│                                     │
│  Availability    Partition          │
│                  Tolerance          │
└─────────────────────────────────────┘
```

**Trade-offs:**

| Combination | Description | Use Case | Examples |
|-------------|-------------|----------|----------|
| **CA** | Consistency + Availability<br>(No Partition Tolerance) | Single-server databases | MySQL, PostgreSQL (single instance) |
| **CP** | Consistency + Partition Tolerance<br>(May sacrifice Availability) | Systems requiring strong consistency | MongoDB, HBase, Redis, Banking systems |
| **AP** | Availability + Partition Tolerance<br>(May sacrifice Consistency) | Systems prioritizing uptime | Cassandra, DynamoDB, DNS, Social media |

**Real-World Examples:**

**CP System - Banking:**
```
Scenario: Money transfer between accounts
- Must ensure consistency (no lost money)
- Can temporarily be unavailable during network issues
- Better to reject transaction than allow inconsistency
```

**AP System - Social Media:**
```
Scenario: Facebook news feed
- Must remain available (users can always browse)
- Can show slightly outdated posts
- Eventual consistency is acceptable
```

---

### 2. ACID vs BASE

#### ACID (Traditional Databases)

**A - Atomicity**
- Transaction is all-or-nothing
- Either all operations succeed or all fail
- **Example**: Transfer $100: Debit from A AND Credit to B (both or neither)

**C - Consistency**
- Database moves from one valid state to another
- All constraints are satisfied
- **Example**: Account balance cannot be negative

**I - Isolation**
- Concurrent transactions don't interfere
- Each transaction executes as if it's alone
- **Example**: Two users booking the same seat should see different results

**D - Durability**
- Once committed, data persists even after crashes
- Written to permanent storage
- **Example**: After confirmation, booking survives system crash

**Use Cases:** Banking, E-commerce checkout, Inventory management

---

#### BASE (NoSQL/Distributed Systems)

**BA - Basically Available**
- System guarantees availability
- May not be the latest data
- **Example**: Cached product catalog

**S - Soft State**
- State may change over time without input
- Data may be in intermediate state
- **Example**: Shopping cart items syncing across devices

**E - Eventual Consistency**
- System will become consistent over time
- All replicas will eventually have same data
- **Example**: Tweet appearing on all followers' feeds after some delay

**Comparison:**

| Aspect | ACID | BASE |
|--------|------|------|
| **Focus** | Consistency | Availability |
| **Transactions** | Strong | Weak |
| **Data State** | Always consistent | Eventually consistent |
| **Performance** | Slower (locks, coordination) | Faster (optimistic) |
| **Use Case** | Financial systems | Social media, analytics |
| **Examples** | MySQL, PostgreSQL | Cassandra, MongoDB |
| **Complexity** | Simpler (developer perspective) | More complex |

---

### 3. Consistency Models

#### Strong Consistency
- Read always returns latest write
- All replicas synchronized immediately
- **Trade-off**: Higher latency, lower availability
- **Example**: Banking transactions

#### Eventual Consistency
- Replicas will sync eventually
- May return stale data temporarily
- **Trade-off**: Lower latency, higher availability
- **Example**: DNS, social media feeds

#### Causal Consistency
- Operations that are causally related are seen in order
- Others can be seen in any order
- **Example**: Comment thread (reply after original post)

#### Read-Your-Writes Consistency
- User always sees their own writes
- May not see others' writes immediately
- **Example**: Editing your own profile

---

### 4. Latency vs Throughput

#### Latency
- **Definition**: Time to complete a single request (response time)
- **Measurement**: Milliseconds, seconds
- **Goal**: Minimize
- **Example**: Page load time, API response time

#### Throughput
- **Definition**: Number of requests handled per unit time
- **Measurement**: Requests per second (RPS), transactions per second (TPS)
- **Goal**: Maximize
- **Example**: 10,000 requests/second

**Trade-off:**
```
Low Latency + High Throughput = Ideal (expensive)
Low Latency + Low Throughput = Good user experience, limited scale
High Latency + High Throughput = Poor user experience, good scale
High Latency + Low Throughput = Worst case
```

**Optimization Strategies:**

| Metric | Optimization Techniques |
|--------|------------------------|
| **Latency** | Caching, CDN, Database indexing, Code optimization, Reduce network hops |
| **Throughput** | Load balancing, Horizontal scaling, Async processing, Connection pooling |

---

### 5. Availability

**Definition**: Percentage of time system is operational and accessible

**Calculation:**
```
Availability = (Uptime / Total Time) × 100%
```

**Service Level Agreement (SLA) Tiers:**

| Availability | Downtime per Year | Downtime per Month | Downtime per Week | Level |
|--------------|-------------------|-------------------|-------------------|-------|
| 90% | 36.53 days | 3.0 days | 16.8 hours | One 9 |
| 99% | 3.65 days | 7.3 hours | 1.68 hours | Two 9s |
| 99.9% | 8.77 hours | 43.8 minutes | 10.1 minutes | Three 9s |
| 99.99% | 52.6 minutes | 4.38 minutes | 1.01 minutes | Four 9s |
| 99.999% | 5.26 minutes | 26.3 seconds | 6.05 seconds | Five 9s |
| 99.9999% | 31.56 seconds | 2.63 seconds | 0.605 seconds | Six 9s |

**Achieving High Availability:**

1. **Redundancy**: Multiple servers/instances
2. **Failover**: Automatic switch to backup
3. **Load Balancing**: Distribute traffic
4. **Health Checks**: Monitor system health
5. **Geographic Distribution**: Multiple data centers
6. **Graceful Degradation**: Core features work even if some fail

**Example: 99.9% Availability**
```
E-commerce website can be down for max 43.8 minutes per month
- Planned maintenance: 20 minutes
- Unexpected outages: 23.8 minutes allowance
```

---

### 6. Reliability

**Definition**: Probability that system performs correctly over a period

**Key Metrics:**

**MTBF (Mean Time Between Failures)**
- Average time system operates before failing
- **Formula**: `MTBF = Total Uptime / Number of Failures`
- **Example**: MTBF = 1000 hours means fails once every 1000 hours

**MTTR (Mean Time To Repair)**
- Average time to fix a failure
- **Formula**: `MTTR = Total Downtime / Number of Failures`
- **Example**: MTTR = 2 hours means takes 2 hours to fix on average

**Availability Formula:**
```
Availability = MTBF / (MTBF + MTTR)
```

**Improving Reliability:**
1. ✅ Automated testing
2. ✅ Monitoring and alerting
3. ✅ Graceful error handling
4. ✅ Data replication
5. ✅ Chaos engineering (intentional testing of failures)

---

### 7. Fault Tolerance

**Definition**: System's ability to continue operating despite component failures

**Strategies:**

#### Replication
- Multiple copies of data/services
- If one fails, others take over
```
Primary Server ──┐
Replica 1 ───────├─→ Load Balancer ──→ Users
Replica 2 ───────┘
```

#### Failover
- Automatic switch to standby system
- **Active-Passive**: Standby server activates on failure
- **Active-Active**: Both servers handle traffic

#### Checkpointing
- Save system state periodically
- Recover from last checkpoint on failure

#### Circuit Breaker
- Stop calling failing service
- Prevents cascading failures
```
[Service A] ──X──> [Failing Service B]
              ↑
         Circuit Open
         (Fail fast, don't wait)
```

---

### 8. Redundancy

**Definition**: Duplication of critical components to increase reliability

**Types:**

#### Active Redundancy (Hot Standby)
- All replicas actively processing requests
- Instant failover
- **Example**: Load-balanced web servers

#### Passive Redundancy (Cold Standby)
- Backup inactive until primary fails
- Takes time to activate
- **Example**: Database backup server

#### Geographic Redundancy
- Replicas in different locations
- Protects against regional failures
- **Example**: AWS regions (us-east-1, eu-west-1)

**Example: Three-Tier Redundancy**
```
┌─────────────────────────────────┐
│   Load Balancer (Primary)      │
│   Load Balancer (Secondary)    │ ← Redundant LB
└─────────────────────────────────┘
              │
    ┌─────────┼─────────┐
    ▼         ▼         ▼
 [Web 1]  [Web 2]  [Web 3] ← Redundant Web Servers
    │         │         │
    └─────────┼─────────┘
              ▼
┌─────────────────────────────────┐
│   Database (Primary)            │
│   Database (Replica 1)          │ ← Redundant DBs
│   Database (Replica 2)          │
└─────────────────────────────────┘
```

---

### 9. Data Partitioning (Sharding)

**Definition**: Splitting data across multiple databases/servers

**Why Partition?**
- Single database can't handle all data
- Improve performance (parallel queries)
- Increase availability (isolated failures)

#### Horizontal Partitioning (Sharding)
- Split rows across multiple databases
- Each shard has same schema, different data
- **Example**: Users 1-1M in DB1, 1M-2M in DB2

```
┌──────────────────┐
│  Users 1-1M      │ → Shard 1 (US Users)
│  Users 1M-2M     │ → Shard 2 (EU Users)
│  Users 2M-3M     │ → Shard 3 (Asia Users)
└──────────────────┘
```

**Sharding Strategies:**

**1. Hash-Based Sharding**
```python
shard_id = hash(user_id) % num_shards
# user_id = 12345 → hash → 7 → 7 % 3 = 1 → Shard 1
```
- **Pros**: Even distribution
- **Cons**: Hard to add shards (requires rehashing)

**2. Range-Based Sharding**
```
Shard 1: Users A-F
Shard 2: Users G-M
Shard 3: Users N-Z
```
- **Pros**: Easy to add shards
- **Cons**: Uneven distribution (more users with 'S' names)

**3. Geographic Sharding**
```
Shard 1: US users
Shard 2: EU users
Shard 3: Asia users
```
- **Pros**: Low latency (data near users)
- **Cons**: Uneven distribution

**4. Directory-Based Sharding**
```
Lookup Table:
User 1 → Shard 2
User 2 → Shard 1
User 3 → Shard 3
```
- **Pros**: Flexible, dynamic allocation
- **Cons**: Lookup table is single point of failure

---

#### Vertical Partitioning
- Split columns across databases
- Each database has subset of columns
- **Example**: User basic info in DB1, payment info in DB2

```
┌──────────────────────────────────┐
│ DB1: UserID, Name, Email         │
│ DB2: UserID, PaymentInfo, Orders │
└──────────────────────────────────┘
```

**Challenges:**

| Challenge | Solution |
|-----------|----------|
| Cross-shard queries | Use aggregation services, avoid when possible |
| Transactions across shards | Two-phase commit, eventual consistency |
| Re-sharding | Consistent hashing, virtual shards |
| Celebrity/hot shard | Further partition hot data, caching |

---

### 10. Consistent Hashing

**Problem with Simple Hashing:**
```
Server = hash(key) % num_servers

If servers = 3:
- Key A → Server 1
- Key B → Server 2
- Key C → Server 0

Add 1 server (servers = 4):
- Key A → Server 1 (same) ✓
- Key B → Server 2 (same) ✓
- Key C → Server 3 (MOVED) ✗
```
**Problem**: Adding/removing servers redistributes most keys!

**Consistent Hashing Solution:**

```
         0°
         │
    ┌────┴────┐
  270°        90°
    │    ●    │   ● = Hash ring (0-360°)
    │  Tokens │
    └────┬────┘
        180°

Servers placed on ring:
- Server A at 45°
- Server B at 150°
- Server C at 270°

Keys placed on ring:
- Key 1 at 30° → Server A (next clockwise)
- Key 2 at 100° → Server B
- Key 3 at 200° → Server C

Add Server D at 320°:
- Key 1 → Still Server A ✓
- Key 2 → Still Server B ✓
- Key 3 → Still Server C ✓
- Only keys between 270° and 320° move to Server D
```

**Benefits:**
- ✅ Minimal data redistribution on server changes
- ✅ Load distribution
- ✅ Fault tolerance

**Virtual Nodes:**
```
Each physical server gets multiple virtual nodes on ring
- Server A: positions 10°, 100°, 200°
- Server B: positions 50°, 150°, 250°

Better distribution, handles heterogeneous servers
```

**Use Cases:**
- Amazon DynamoDB
- Apache Cassandra
- Content Delivery Networks (CDN)
- Distributed caching (Memcached)

---

## Summary: Key Concepts

| Concept | Definition | Key Point |
|---------|------------|-----------|
| **CAP Theorem** | Choose 2: Consistency, Availability, Partition Tolerance | Can't have all 3 |
| **ACID** | Strong consistency for transactions | Traditional RDBMS |
| **BASE** | Eventual consistency for availability | NoSQL approach |
| **Latency** | Time per request | Lower is better |
| **Throughput** | Requests per time | Higher is better |
| **Availability** | % uptime | Five 9s = 99.999% |
| **Reliability** | Correct operation over time | MTBF / MTTR |
| **Fault Tolerance** | Continue despite failures | Replication, failover |
| **Sharding** | Split data across servers | Horizontal scaling |
| **Consistent Hashing** | Minimal redistribution | Add/remove servers easily |

---

**Next Sections Coming:**
- Scalability (Vertical vs Horizontal)
- Load Balancing (Algorithms, Types)
- Caching (Strategies, Policies)
- Database Design (SQL vs NoSQL, Indexing)
- CDN, Message Queues, Microservices
- Real-world system designs (URL Shortener, Twitter, Netflix)

---