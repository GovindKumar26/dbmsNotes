# DBMS Notes

## Table of Contents
1. [Introduction to DBMS](#introduction-to-dbms)
2. [DBMS vs File System vs Excel](#dbms-vs-file-system-vs-excel)
3. [Database Architecture](#database-architecture)
4. [Data Models](#data-models)
5. [Relational Database Concepts](#relational-database-concepts)
6. [SQL Basics](#sql-basics)
7. [Normalization](#normalization)
8. [Transactions and Concurrency](#transactions-and-concurrency)
9. [Indexing](#indexing)
10. [Query Processing and Optimization](#query-processing-and-optimization)
11. [Backup and Recovery](#backup-and-recovery)

---

## Introduction to DBMS

### What is a Database?
- A database is an organized collection of structured data stored electronically
- Allows efficient storage, retrieval, and management of data

### What is a DBMS?
- **Database Management System** - software that interacts with users, applications, and the database itself
- Provides an interface to perform various operations like creating, reading, updating, and deleting data

### Advantages of DBMS
- **Data Independence**: Applications are independent of data storage structure
- **Efficient Data Access**: Optimized techniques for data retrieval
- **Data Integrity**: Constraints to ensure accuracy and consistency
- **Data Security**: Access controls and authentication
- **Reduced Data Redundancy**: Minimize duplicate data
- **Concurrent Access**: Multiple users can access simultaneously
- **Backup and Recovery**: Mechanisms to recover from failures

### Types of DBMS
1. **Hierarchical DBMS**: Tree-like structure (e.g., IMS)
2. **Network DBMS**: Graph structure with multiple parent-child relationships
3. **Relational DBMS**: Data in tables (e.g., MySQL, PostgreSQL, Oracle)
4. **Object-Oriented DBMS**: Data as objects (e.g., ObjectDB)
5. **NoSQL DBMS**: Non-relational (e.g., MongoDB, Cassandra, Redis)

*For detailed information, see the comprehensive [Types of Databases](#types-of-databases) section below.*

---

## Types of Databases

### Overview

Databases come in various types, each designed for specific use cases, data structures, and performance requirements. Understanding the different types helps in choosing the right database for your application.

```
┌─────────────────────────────────────────┐
│         DATABASE TYPES                  │
└─────────────────────────────────────────┘
                  ↓
    ┌─────────────┴─────────────┐
    ↓                           ↓
[Traditional]              [Modern]
    ↓                           ↓
- Hierarchical             - NoSQL
- Network                  - NewSQL
- Relational              - Cloud
- Object-Oriented         - In-Memory
                          - Graph
                          - Time-Series
                          - Distributed
```

---

## 1. Relational Database (RDBMS)

### What is it?

**Relational Database Management System (RDBMS)** stores data in **tables** (relations) with rows and columns. Data is organized based on the relational model proposed by E.F. Codd in 1970.

### Key Concepts

- **Tables**: Store data in rows and columns
- **Rows (Tuples)**: Individual records
- **Columns (Attributes)**: Data fields
- **Primary Key**: Unique identifier for each row
- **Foreign Key**: Links between tables
- **SQL**: Structured Query Language for data manipulation

### Characteristics

✅ **ACID Compliance**: Atomicity, Consistency, Isolation, Durability
✅ **Schema-based**: Predefined structure
✅ **Relationships**: Tables linked via foreign keys
✅ **Normalization**: Reduces data redundancy
✅ **SQL Queries**: Powerful querying capabilities

### Example Structure

```sql
-- Customers Table
CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY,
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    Email VARCHAR(100) UNIQUE,
    Phone VARCHAR(15)
);

-- Orders Table
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT,
    OrderDate DATE,
    TotalAmount DECIMAL(10,2),
    Status VARCHAR(20),
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
);

-- Order Items Table
CREATE TABLE OrderItems (
    ItemID INT PRIMARY KEY,
    OrderID INT,
    ProductID INT,
    Quantity INT,
    Price DECIMAL(10,2),
    FOREIGN KEY (OrderID) REFERENCES Orders(OrderID),
    FOREIGN KEY (ProductID) REFERENCES Products(ProductID)
);
```

### Popular RDBMS

| Database | Developer | Type | Best For |
|----------|-----------|------|----------|
| **MySQL** | Oracle | Open Source | Web applications, WordPress |
| **PostgreSQL** | Community | Open Source | Complex queries, JSON support |
| **Oracle Database** | Oracle | Commercial | Enterprise applications |
| **SQL Server** | Microsoft | Commercial | Windows environments, .NET |
| **MariaDB** | Community | Open Source | MySQL alternative |
| **SQLite** | Public Domain | Embedded | Mobile apps, small applications |

### Use Cases

✅ **E-commerce**: Product catalogs, orders, customers
✅ **Banking**: Accounts, transactions, loans
✅ **ERP Systems**: Inventory, sales, HR
✅ **CRM**: Customer relationships, sales pipeline
✅ **Healthcare**: Patient records, appointments

### Advantages

1. ✅ **Data Integrity**: Strong consistency guarantees
2. ✅ **ACID Transactions**: Reliable transaction processing
3. ✅ **Mature Technology**: Well-established, stable
4. ✅ **Powerful Queries**: Complex joins and aggregations
5. ✅ **Data Security**: Robust access control
6. ✅ **Standardized**: SQL is universal

### Disadvantages

1. ❌ **Rigid Schema**: Difficult to change structure
2. ❌ **Scalability**: Vertical scaling can be expensive
3. ❌ **Performance**: Can slow with very large datasets
4. ❌ **Complex Setup**: Requires careful design
5. ❌ **Horizontal Scaling**: Challenging to distribute

### Example Query

```sql
-- Complex join query
SELECT 
    c.FirstName,
    c.LastName,
    o.OrderDate,
    SUM(oi.Quantity * oi.Price) AS OrderTotal
FROM Customers c
JOIN Orders o ON c.CustomerID = o.CustomerID
JOIN OrderItems oi ON o.OrderID = oi.OrderID
WHERE o.OrderDate >= '2025-01-01'
GROUP BY c.CustomerID, o.OrderID
HAVING OrderTotal > 1000
ORDER BY OrderTotal DESC;
```

---

## 2. NoSQL Databases

### What is it?

**NoSQL** (Not Only SQL) databases are non-relational databases designed for **scalability**, **flexibility**, and handling **unstructured data**. They sacrifice some ACID properties for better performance and scalability.

### Types of NoSQL Databases

---

### 2.1 Document Database

**Stores data as documents** (JSON, BSON, XML)

#### Characteristics

- Schema-less or flexible schema
- Documents can have different structures
- Nested data supported
- Easy to scale horizontally

#### Example: MongoDB

```javascript
// Customers Collection
{
  "_id": ObjectId("507f1f77bcf86cd799439011"),
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@email.com",
  "address": {
    "street": "123 Main St",
    "city": "New York",
    "zipCode": "10001"
  },
  "orders": [
    {
      "orderId": "ORD001",
      "date": ISODate("2025-11-10"),
      "total": 299.99,
      "items": [
        {"product": "Laptop", "quantity": 1, "price": 299.99}
      ]
    }
  ]
}

// Query
db.customers.find({
  "address.city": "New York",
  "orders.total": { $gt: 200 }
})
```

#### Popular Document Databases

- **MongoDB**: Most popular, rich query language
- **CouchDB**: HTTP/REST API, offline-first
- **Amazon DocumentDB**: MongoDB-compatible, AWS managed
- **Firebase Firestore**: Real-time, mobile/web apps

#### Use Cases

✅ Content management systems (CMS)
✅ E-commerce product catalogs
✅ User profiles and preferences
✅ Real-time analytics
✅ Mobile applications

#### Advantages

✅ Flexible schema
✅ Easy to scale horizontally
✅ Fast reads and writes
✅ Natural data representation (JSON)
✅ Good for rapid development

#### Disadvantages

❌ Limited ACID transactions (older versions)
❌ No complex joins
❌ Data duplication
❌ Eventual consistency

---

### 2.2 Key-Value Store

**Simplest NoSQL type** - stores data as key-value pairs

#### Characteristics

- Extremely fast lookups
- Simple data model
- In-memory or persistent storage
- Great for caching

#### Example: Redis

```bash
# Set key-value pairs
SET user:1001 "John Doe"
SET session:abc123 '{"userId": 1001, "loginTime": "2025-11-10T10:00:00"}'
SET cart:user:1001 '["item1", "item2", "item3"]'

# Get values
GET user:1001
# Returns: "John Doe"

# Set with expiration (TTL)
SETEX session:abc123 3600 '{"userId": 1001}'

# Increment counter
INCR page_views:homepage

# Lists
LPUSH queue:emails "email1@example.com"
LPUSH queue:emails "email2@example.com"
RPOP queue:emails

# Hash (like object)
HSET user:1001 name "John Doe" email "john@example.com" age 30
HGET user:1001 name
```

#### Popular Key-Value Stores

- **Redis**: In-memory, data structures, pub/sub
- **Amazon DynamoDB**: Fully managed, AWS
- **Riak**: Distributed, high availability
- **etcd**: Distributed configuration storage
- **Memcached**: Pure in-memory cache

#### Use Cases

✅ Session management
✅ Caching layer
✅ Shopping carts
✅ Real-time leaderboards
✅ Rate limiting
✅ Pub/sub messaging

#### Advantages

✅ Extremely fast (O(1) lookups)
✅ Simple to use
✅ Highly scalable
✅ Low latency
✅ Perfect for caching

#### Disadvantages

❌ Limited query capabilities
❌ No complex data relationships
❌ Value is opaque (can't query inside)
❌ No built-in indexing

---

### 2.3 Column-Family Store (Wide-Column)

**Stores data in column families** instead of rows

#### Characteristics

- Data stored by columns, not rows
- Optimized for read/write of specific columns
- Handles massive amounts of data
- Distributed architecture

#### Example: Apache Cassandra

```cql
-- Create Keyspace (like database)
CREATE KEYSPACE ecommerce 
WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 3};

-- Create Column Family (like table)
CREATE TABLE ecommerce.products (
    product_id UUID PRIMARY KEY,
    name TEXT,
    category TEXT,
    price DECIMAL,
    inventory INT,
    created_at TIMESTAMP
);

-- Insert data
INSERT INTO ecommerce.products (product_id, name, category, price, inventory)
VALUES (uuid(), 'Laptop', 'Electronics', 999.99, 50);

-- Query
SELECT * FROM ecommerce.products WHERE category = 'Electronics';

-- Time-series data example
CREATE TABLE sensor_data (
    sensor_id UUID,
    timestamp TIMESTAMP,
    temperature FLOAT,
    humidity FLOAT,
    PRIMARY KEY (sensor_id, timestamp)
) WITH CLUSTERING ORDER BY (timestamp DESC);
```

#### Popular Column-Family Databases

- **Apache Cassandra**: Highly scalable, no single point of failure
- **Apache HBase**: Built on Hadoop, big data
- **Google Bigtable**: Google Cloud, managed service
- **ScyllaDB**: Cassandra-compatible, written in C++

#### Use Cases

✅ Time-series data (IoT sensors)
✅ Event logging
✅ Real-time analytics
✅ Recommendation engines
✅ Messaging platforms (e.g., Facebook Messenger)

#### Advantages

✅ Extreme scalability
✅ High write throughput
✅ No single point of failure
✅ Good for time-series data
✅ Column-level operations

#### Disadvantages

❌ Complex data modeling
❌ Limited ad-hoc queries
❌ Eventually consistent (by default)
❌ Steep learning curve

---

### 2.4 Graph Database

**Stores data as nodes and edges** (relationships)

#### Characteristics

- Nodes represent entities
- Edges represent relationships
- Properties on nodes and edges
- Optimized for relationship queries
- Traversal-based queries

#### Example: Neo4j

```cypher
-- Create nodes
CREATE (john:Person {name: 'John Doe', age: 30, email: 'john@email.com'})
CREATE (jane:Person {name: 'Jane Smith', age: 28})
CREATE (acme:Company {name: 'Acme Corp', industry: 'Technology'})
CREATE (product:Product {name: 'CRM Software', price: 999})

-- Create relationships
CREATE (john)-[:WORKS_FOR {since: 2020, role: 'Developer'}]->(acme)
CREATE (jane)-[:WORKS_FOR {since: 2021, role: 'Manager'}]->(acme)
CREATE (john)-[:FRIEND_WITH {since: 2015}]->(jane)
CREATE (acme)-[:SELLS]->(product)

-- Query: Find John's colleagues
MATCH (john:Person {name: 'John Doe'})-[:WORKS_FOR]->(company)<-[:WORKS_FOR]-(colleague)
RETURN colleague.name

-- Query: Friend of friends recommendation
MATCH (john:Person {name: 'John Doe'})-[:FRIEND_WITH]->(friend)-[:FRIEND_WITH]->(foaf)
WHERE NOT (john)-[:FRIEND_WITH]->(foaf) AND john <> foaf
RETURN foaf.name, COUNT(*) as mutual_friends
ORDER BY mutual_friends DESC

-- Query: Shortest path between two people
MATCH path = shortestPath(
  (john:Person {name: 'John Doe'})-[:FRIEND_WITH*]-(target:Person {name: 'Target Person'})
)
RETURN path
```

#### Popular Graph Databases

- **Neo4j**: Most popular, Cypher query language
- **Amazon Neptune**: AWS managed, Gremlin/SPARQL
- **ArangoDB**: Multi-model (document + graph)
- **OrientDB**: Multi-model database
- **JanusGraph**: Distributed graph database

#### Use Cases

✅ Social networks (friends, followers)
✅ Recommendation engines
✅ Fraud detection
✅ Knowledge graphs
✅ Network topology
✅ Supply chain management

#### Advantages

✅ Excellent for relationship queries
✅ Fast traversals
✅ Intuitive data modeling
✅ Flexible schema
✅ Pattern matching

#### Disadvantages

❌ Not ideal for simple CRUD
❌ Complex to scale horizontally
❌ Specialized query language
❌ Less mature than RDBMS

---

## 3. Hierarchical Database

### What is it?

Data organized in a **tree-like structure** with parent-child relationships. Each child has only **one parent**.

### Structure

```
                    [Company]
                        |
        ┌───────────────┼───────────────┐
        ↓               ↓               ↓
   [Department A]  [Department B]  [Department C]
        |               |               |
    ┌───┴───┐       ┌───┴───┐       ┌───┴───┐
    ↓       ↓       ↓       ↓       ↓       ↓
 [Emp1] [Emp2]   [Emp3] [Emp4]   [Emp5] [Emp6]
```

### Characteristics

- One-to-many relationships
- Fast access via parent-child path
- Rigid structure
- Data redundancy if multiple parents needed

### Example: IMS (IBM)

```
// Company Record
COMPANY: ACME Corp
  |
  +-- DEPARTMENT: Engineering
      |
      +-- EMPLOYEE: John Doe (ID: 101)
      +-- EMPLOYEE: Jane Smith (ID: 102)
  |
  +-- DEPARTMENT: Sales
      |
      +-- EMPLOYEE: Bob Johnson (ID: 201)
```

### Use Cases

✅ File systems (directories and files)
✅ XML documents
✅ Organization charts
✅ Bill of materials (BOM)

### Advantages

✅ Fast data retrieval (parent-child)
✅ Simple to understand
✅ Data integrity in tree structure

### Disadvantages

❌ Inflexible (one parent only)
❌ Difficult to handle many-to-many
❌ Data redundancy
❌ Complex to reorganize

### Modern Relevance

- Legacy systems still use it
- XML and JSON are hierarchical
- File systems use hierarchical structure

---

## 4. Network Database

### What is it?

Extension of hierarchical model allowing **multiple parent-child relationships**. Uses **graph structure** with nodes and edges.

### Structure

```
     [Department A]
         ↓     ↓
         ↓     [Employee 1] ← Works on multiple projects
         ↓          ↓  ↓
     [Project X]    ↓  ↓
                    ↓  [Project Y]
         [Department B]
```

### Characteristics

- Many-to-many relationships
- More flexible than hierarchical
- Complex navigation
- Set-based architecture

### Example: CODASYL

```
// Employee can work in multiple departments
// Project can have multiple employees

Employee: John Doe
  ├── Department: Engineering (Member)
  ├── Department: Research (Member)
  └── Projects:
      ├── Project Alpha
      └── Project Beta
```

### Use Cases

✅ Telecommunications networks
✅ Complex manufacturing systems
✅ Legacy airline reservation systems

### Advantages

✅ Handles many-to-many relationships
✅ More flexible than hierarchical
✅ Efficient for complex queries

### Disadvantages

❌ Complex structure
❌ Difficult to design and maintain
❌ Lacks data independence
❌ Programmer needs to know structure

### Modern Relevance

- Mostly replaced by RDBMS
- Concepts used in graph databases
- Some legacy systems still running

---

## 5. Object-Oriented Database (OODB)

### What is it?

Stores data as **objects** (like in OOP), with attributes, methods, and inheritance.

### Characteristics

- Objects with classes and inheritance
- Complex data types supported
- Methods stored with data
- No impedance mismatch with OOP languages

### Example: ObjectDB

```java
// Define entity class
@Entity
public class Employee {
    @Id
    private long id;
    private String name;
    private Department department;
    private Address address;
    
    // Embedded object
    @Embedded
    public static class Address {
        private String street;
        private String city;
        private String zipCode;
    }
    
    // Methods with data
    public double calculateBonus() {
        return salary * 0.1;
    }
}

// Query objects
EntityManager em = emf.createEntityManager();
List<Employee> employees = em.createQuery(
    "SELECT e FROM Employee e WHERE e.department.name = 'Engineering'",
    Employee.class
).getResultList();
```

### Popular OODBMS

- **ObjectDB**: Pure Java OODBMS
- **db4o**: Open source, .NET and Java
- **Versant**: Enterprise OODBMS
- **ObjectStore**: Commercial OODBMS

### Use Cases

✅ CAD/CAM systems
✅ Multimedia applications
✅ Scientific applications
✅ Complex data modeling

### Advantages

✅ No object-relational mapping needed
✅ Handles complex objects easily
✅ Better performance for object-heavy apps
✅ Natural for OOP developers

### Disadvantages

❌ Less mature than RDBMS
❌ Smaller community
❌ Limited tools and support
❌ Vendor lock-in

---

## 6. In-Memory Database

### What is it?

Database that stores data primarily in **RAM** instead of disk for ultra-fast access.

### Characteristics

- Data in RAM (main memory)
- Extremely fast reads/writes
- Optional persistence to disk
- Lower latency

### Example: Redis

```bash
# In-memory operations (microseconds)
SET user:1001 "John Doe"
GET user:1001

# With persistence
SAVE  # Snapshot to disk
BGSAVE  # Background save
```

### Popular In-Memory Databases

- **Redis**: Data structures, pub/sub, cache
- **Memcached**: Pure cache, no persistence
- **SAP HANA**: Enterprise in-memory database
- **VoltDB**: In-memory SQL database
- **Apache Ignite**: Distributed in-memory

### Use Cases

✅ Real-time analytics
✅ Caching layer
✅ Session storage
✅ Gaming leaderboards
✅ Financial trading systems

### Advantages

✅ Extremely fast (microsecond latency)
✅ High throughput
✅ Simple architecture
✅ Real-time processing

### Disadvantages

❌ Limited by RAM size
❌ Expensive (RAM costs more than disk)
❌ Data loss risk if not persisted
❌ Not suitable for large datasets

---

## 7. Time-Series Database

### What is it?

Optimized for **time-stamped data** like sensor readings, metrics, and events.

### Characteristics

- Time as primary key
- Optimized for time-range queries
- Automatic data retention
- Aggregation functions

### Example: InfluxDB

```sql
-- Write data point
INSERT temperature,location=room1,sensor=temp1 value=22.5 1635724800000000000

-- Query time range
SELECT MEAN(value) 
FROM temperature 
WHERE time > now() - 1h 
GROUP BY time(5m)

-- Continuous queries (automatic aggregation)
CREATE CONTINUOUS QUERY cq_avg_temp 
ON mydb 
BEGIN 
  SELECT MEAN(value) 
  INTO average_temperature 
  FROM temperature 
  GROUP BY time(1h) 
END
```

### Popular Time-Series Databases

- **InfluxDB**: Purpose-built for time-series
- **TimescaleDB**: PostgreSQL extension
- **Prometheus**: Monitoring and alerting
- **OpenTSDB**: Built on HBase
- **Graphite**: Metrics and graphing

### Use Cases

✅ IoT sensor data
✅ Application monitoring (APM)
✅ Server metrics
✅ Financial tick data
✅ Weather data

### Advantages

✅ Optimized for time-series
✅ Efficient compression
✅ Fast time-range queries
✅ Built-in retention policies
✅ Downsampling support

### Disadvantages

❌ Not suitable for non-time-series
❌ Limited complex queries
❌ Specialized use case only

---

## 8. NewSQL Database

### What is it?

Modern databases providing **NoSQL scalability** with **ACID guarantees** of traditional SQL.

### Characteristics

- Horizontally scalable like NoSQL
- ACID transactions like RDBMS
- SQL interface
- Distributed architecture

### Example: CockroachDB

```sql
-- Standard SQL with distributed scalability
CREATE TABLE accounts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    balance DECIMAL(10,2)
);

-- Distributed transaction
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 'account-1';
UPDATE accounts SET balance = balance + 100 WHERE id = 'account-2';
COMMIT;

-- Survives node failures automatically!
```

### Popular NewSQL Databases

- **CockroachDB**: Distributed SQL, PostgreSQL compatible
- **Google Spanner**: Globally distributed
- **VoltDB**: In-memory, high-throughput
- **NuoDB**: Cloud-native SQL
- **TiDB**: MySQL compatible, distributed

### Use Cases

✅ Global applications
✅ High-transaction workloads
✅ Need SQL with NoSQL scale
✅ Cloud-native applications

### Advantages

✅ SQL familiarity
✅ ACID compliance
✅ Horizontal scalability
✅ High availability
✅ Geo-replication

### Disadvantages

❌ Relatively new technology
❌ Smaller ecosystem
❌ Complex distributed systems
❌ Potential consistency trade-offs

---

## 9. Cloud Database

### What is it?

Database running on **cloud infrastructure** (AWS, Azure, GCP), fully managed by cloud provider.

### Types

**1. DBaaS (Database as a Service)**
- Fully managed by provider
- No infrastructure management
- Automatic backups, scaling

**2. Serverless Database**
- Pay per request
- Auto-scaling
- No server management

### Examples

#### AWS Services

```bash
# Amazon RDS (Relational)
aws rds create-db-instance \
  --db-instance-identifier mydb \
  --db-instance-class db.t3.micro \
  --engine mysql \
  --allocated-storage 20

# Amazon DynamoDB (NoSQL)
aws dynamodb create-table \
  --table-name Users \
  --attribute-definitions AttributeName=UserId,AttributeType=S \
  --key-schema AttributeName=UserId,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST
```

### Popular Cloud Databases

| Service | Provider | Type | Description |
|---------|----------|------|-------------|
| **Amazon RDS** | AWS | Relational | Managed MySQL, PostgreSQL, Oracle, SQL Server |
| **Amazon DynamoDB** | AWS | NoSQL Key-Value | Serverless, scalable |
| **Amazon Aurora** | AWS | Relational | MySQL/PostgreSQL compatible, faster |
| **Azure SQL Database** | Microsoft | Relational | Managed SQL Server |
| **Azure Cosmos DB** | Microsoft | Multi-Model NoSQL | Globally distributed |
| **Google Cloud SQL** | Google | Relational | Managed MySQL, PostgreSQL |
| **Google Firestore** | Google | Document NoSQL | Real-time, mobile/web |
| **MongoDB Atlas** | MongoDB | Document NoSQL | Fully managed MongoDB |

### Use Cases

✅ Startups (no infrastructure needed)
✅ Global applications
✅ Variable workload
✅ Rapid development
✅ Disaster recovery

### Advantages

✅ No infrastructure management
✅ Automatic backups
✅ Easy scaling
✅ High availability
✅ Pay-as-you-go pricing
✅ Global distribution

### Disadvantages

❌ Vendor lock-in
❌ Ongoing costs
❌ Less control
❌ Data transfer costs
❌ Potential latency

---

## 10. Distributed Database

### What is it?

Database **spread across multiple servers** or locations, appearing as one logical database.

### Characteristics

- Data distributed across nodes
- Location transparency
- Replication for availability
- Partitioning (sharding) for scalability

### Architecture

```
            [Application]
                 ↓
          [Distributed DB]
                 ↓
    ┌────────────┼────────────┐
    ↓            ↓            ↓
[Node 1]     [Node 2]     [Node 3]
Region: US   Region: EU   Region: Asia

Data partitioned and replicated across nodes
```

### Partitioning Strategies

**1. Horizontal Partitioning (Sharding)**
```
Users Table:
Shard 1: user_id 1-1000      (Server 1)
Shard 2: user_id 1001-2000   (Server 2)
Shard 3: user_id 2001-3000   (Server 3)
```

**2. Vertical Partitioning**
```
Users Basic Info → Server 1
Users Detailed Info → Server 2
```

### Example: Distributed Query

```sql
-- Application query
SELECT * FROM users WHERE user_id = 1500;

-- Coordinator routes to correct shard
-- Query executed on Server 2 (Shard 2)

-- Join across shards
SELECT u.name, o.total
FROM users u
JOIN orders o ON u.user_id = o.user_id;
-- Coordinator fetches from multiple shards and joins
```

### Popular Distributed Databases

- **Apache Cassandra**: Wide-column, masterless
- **CockroachDB**: Distributed SQL
- **MongoDB Sharded Cluster**: Document database
- **Google Spanner**: Globally distributed SQL
- **Amazon Aurora**: Multi-region

### Use Cases

✅ Global applications
✅ High availability requirements
✅ Massive scale (petabytes)
✅ Low latency worldwide

### Advantages

✅ Horizontal scalability
✅ High availability
✅ Fault tolerance
✅ Geographic distribution
✅ No single point of failure

### Disadvantages

❌ Complex design
❌ Distributed transactions difficult
❌ Network latency
❌ CAP theorem trade-offs
❌ Higher operational complexity

---

## Database Type Comparison

### Comprehensive Comparison Table

| Database Type | Data Model | Scalability | Consistency | Query Language | Best For |
|---------------|------------|-------------|-------------|----------------|----------|
| **Relational** | Tables | Vertical | Strong | SQL | Structured data, transactions |
| **Document** | JSON/BSON | Horizontal | Eventual | Query API | Flexible schema, web apps |
| **Key-Value** | Key-Value | Horizontal | Eventual | Get/Put | Caching, sessions |
| **Column-Family** | Columns | Horizontal | Tunable | CQL | Time-series, analytics |
| **Graph** | Nodes/Edges | Varies | Strong | Cypher/Gremlin | Relationships, social |
| **Hierarchical** | Tree | Vertical | Strong | Proprietary | Legacy systems |
| **Network** | Graph | Vertical | Strong | Proprietary | Complex relationships |
| **Object-Oriented** | Objects | Vertical | Strong | OQL | Complex objects |
| **In-Memory** | Varies | Horizontal | Strong | Varies | Real-time, caching |
| **Time-Series** | Time-stamped | Horizontal | Eventual | SQL-like | Metrics, IoT |
| **NewSQL** | Tables | Horizontal | Strong | SQL | SQL at NoSQL scale |

---

## Choosing the Right Database

### Decision Tree

```
Start: What type of data?
    ↓
Structured, Relational?
    ↓
YES → Need ACID? → YES → Relational DB (MySQL, PostgreSQL)
    ↓
NO → What's the workload?
    ↓
High read/write, simple lookups? → Key-Value (Redis, DynamoDB)
    ↓
Complex relationships? → Graph DB (Neo4j)
    ↓
Flexible schema, JSON docs? → Document DB (MongoDB)
    ↓
Time-series data? → Time-Series DB (InfluxDB)
    ↓
Need SQL + NoSQL scale? → NewSQL (CockroachDB)
```

### Use Case Matrix

| Use Case | Recommended Database | Why |
|----------|---------------------|-----|
| **E-commerce** | PostgreSQL + Redis | ACID for orders, cache for products |
| **Social Media** | MongoDB + Neo4j | Flexible posts, relationship graphs |
| **Banking** | Oracle + Cassandra | ACID transactions, audit logs |
| **IoT Sensors** | InfluxDB | Optimized for time-series |
| **Content Management** | MongoDB | Flexible schema |
| **Real-time Chat** | Redis + MongoDB | In-memory speed, message history |
| **Analytics** | Cassandra + ClickHouse | High write throughput |
| **Gaming Leaderboard** | Redis | In-memory, sorted sets |
| **Recommendation Engine** | Neo4j | Relationship traversals |
| **Financial Trading** | VoltDB | In-memory, ACID |

---

## Hybrid/Multi-Model Approach

Many modern applications use **multiple databases** for different needs:

```
┌─────────────────────────────────────────┐
│         Web Application                 │
└─────────────────────────────────────────┘
                  ↓
    ┌─────────────┼─────────────┐
    ↓             ↓             ↓
PostgreSQL     Redis         MongoDB
(Orders)       (Cache)       (Product Catalog)
    ↓             ↓             ↓
  ACID         Speed       Flexibility
```

### Example Architecture

```
E-commerce Platform:
├── PostgreSQL → User accounts, orders, payments (ACID)
├── Redis → Session storage, shopping carts (Speed)
├── MongoDB → Product catalog, reviews (Flexibility)
├── Elasticsearch → Search functionality (Full-text search)
└── InfluxDB → Analytics, metrics (Time-series)
```

---

## Key Takeaways

1. 📊 **No One-Size-Fits-All**: Choose based on requirements
2. 🔄 **CAP Theorem**: Can't have Consistency, Availability, Partition Tolerance all at once
3. ⚖️ **Trade-offs**: Every database type has pros and cons
4. 🎯 **Use Case Matters**: Workload determines best choice
5. 🔗 **Hybrid Approach**: Use multiple databases for different needs
6. 📈 **Scalability**: Consider future growth
7. 🛡️ **Consistency vs Availability**: Choose based on business needs

**Remember:**
> "The best database is the one that fits your specific use case, not the most popular or newest one!"

---

## CAP Theorem

### Overview

The **CAP Theorem** (also called **Brewer's Theorem**) is a fundamental principle in distributed database systems, formulated by computer scientist **Eric Brewer** in 2000 and later proven by **Seth Gilbert and Nancy Lynch** in 2002.

**Core Principle:**
> "In a distributed database system, it is **impossible** to simultaneously guarantee all three of the following properties. You can only guarantee **two out of three**."

```
         CAP Theorem
             ↓
    ┌────────┴────────┐
    ↓        ↓        ↓
    C        A        P
    ↓        ↓        ↓
Consistency  Availability  Partition Tolerance

Choose any 2, sacrifice 1
```

---

## The Three Properties

### 1. Consistency (C)

**Definition**: Every read receives the **most recent write** or an error. All nodes see the same data at the same time.

**In Simple Terms:**
- All users see the same data simultaneously
- If you write data to one node, reading from any other node immediately returns that new data
- No stale or outdated data
- Strong consistency guarantee

**Example - Banking System:**
```
Scenario: Transfer $100 from Account A to Account B

✅ WITH CONSISTENCY:
T0: Account A: $1000, Account B: $500
T1: Transfer $100 (A → B)
T2: ALL nodes show: Account A: $900, Account B: $600
     ↓
User reads from ANY node → Gets correct, consistent data

❌ WITHOUT CONSISTENCY:
T0: Account A: $1000, Account B: $500
T1: Transfer $100 (A → B)
T2: Node 1 shows: A: $900, B: $600  ✅
    Node 2 shows: A: $1000, B: $500  ❌ (stale data)
    Node 3 shows: A: $1000, B: $600  ❌ (inconsistent)
     ↓
Different users see different data → Inconsistent!
```

**Real-World Analogy:**
- Like a **single source of truth**
- Everyone looking at the **same scoreboard** at a stadium
- No matter which screen you look at, you see the **same score**

**Technical Implementation:**
- **Synchronous replication**: All replicas updated before acknowledging write
- **Distributed locks**: Ensure only one writer at a time
- **Two-phase commit (2PC)**: Coordinate writes across nodes
- **Consensus algorithms**: Paxos, Raft

**Consistency Levels:**

1. **Strong Consistency** (Linearizability)
   - Read always returns most recent write
   - Example: Bank account balance

2. **Sequential Consistency**
   - Operations appear in some order
   - All nodes see same order

3. **Eventual Consistency**
   - Eventually all nodes converge
   - Temporary inconsistencies allowed

**Code Example:**
```python
# Strong Consistency
def transfer_money(from_account, to_account, amount):
    # Lock both accounts
    lock(from_account, to_account)
    
    # Begin distributed transaction
    begin_transaction()
    
    # Deduct from source (all replicas updated synchronously)
    update(from_account, -amount)
    
    # Add to destination (all replicas updated synchronously)
    update(to_account, +amount)
    
    # Commit - ensures all nodes see the change
    commit()
    
    # Unlock
    unlock(from_account, to_account)
    
    # At this point, ALL nodes have consistent data
    # Any read from any node returns correct balance
```

---

### 2. Availability (A)

**Definition**: Every request receives a (non-error) response, **without guarantee** that it contains the most recent write. The system remains operational even if some nodes fail.

**In Simple Terms:**
- System always responds to requests (read or write)
- No downtime or "system unavailable" errors
- Service continues even if some servers fail
- May return stale data, but always returns *something*

**Example - Social Media Posts:**
```
Scenario: User posts a status update

✅ WITH AVAILABILITY:
T0: User posts "Hello World!" from their phone
T1: Post saved to nearest server (US-East)
T2: User's friend in Europe refreshes feed
     → Gets response (might be old feed without new post yet)
     → But system is AVAILABLE (no error)
T3: Eventually, new post appears for everyone

❌ WITHOUT AVAILABILITY:
T0: User posts "Hello World!" from their phone
T1: System tries to update ALL servers globally
T2: Europe server is down (network issue)
T3: System says: "Service unavailable, try again later"
     → User gets ERROR (system unavailable)
```

**Real-World Analogy:**
- Like a **24/7 convenience store**
- Store is **always open**, even if some products are out of stock
- You can always enter and get *something*, even if not exactly what you want

**Technical Implementation:**
- **Asynchronous replication**: Don't wait for all nodes
- **Read from any replica**: Even if slightly outdated
- **Eventual consistency**: Accept temporary inconsistencies
- **No blocking**: Never refuse requests

**Availability Metrics:**

```
Availability % = (Uptime / Total Time) × 100

99.9%   (3 nines)  = 8.76 hours downtime/year
99.99%  (4 nines)  = 52.56 minutes downtime/year
99.999% (5 nines)  = 5.26 minutes downtime/year
```

**Code Example:**
```python
# High Availability System
def get_user_profile(user_id):
    try:
        # Try primary database
        return primary_db.get(user_id)
    except DatabaseUnavailable:
        # Primary down? Use replica (might be slightly stale)
        try:
            return replica_db_1.get(user_id)
        except DatabaseUnavailable:
            # Replica 1 down? Try replica 2
            try:
                return replica_db_2.get(user_id)
            except DatabaseUnavailable:
                # All DBs down? Return cached data
                return cache.get(user_id)
    
    # System ALWAYS returns something (high availability)
    # Might not be latest data, but no "503 Service Unavailable"
```

**Availability Patterns:**
- **Active-Active**: All nodes serve requests
- **Active-Passive**: Standby takes over if primary fails
- **Load Balancing**: Distribute requests across nodes
- **Circuit Breaker**: Skip unhealthy nodes

---

### 3. Partition Tolerance (P)

**Definition**: The system continues to operate despite **network partitions** (communication breakdown between nodes). Data can be distributed across multiple nodes, and the system survives network failures.

**In Simple Terms:**
- System works even when nodes can't communicate
- Network failures don't bring down the system
- Nodes may be temporarily isolated but system continues
- Essential for distributed systems

**Example - Multi-Region System:**
```
Scenario: Network cable cut between US and Europe data centers

✅ WITH PARTITION TOLERANCE:
Normal:
[US-EAST] ←→ [EU-WEST] ←→ [ASIA]
     ↕          ↕          ↕
  Users      Users      Users

Network Partition (cable cut):
[US-EAST]  ✗✗✗  [EU-WEST] ←→ [ASIA]
     ↕                ↕          ↕
  Users            Users      Users
  
Result:
- US users still served by US-EAST
- Europe/Asia users served by EU-WEST or ASIA
- System continues working!
- Each partition operates independently

❌ WITHOUT PARTITION TOLERANCE:
[US-EAST]  ✗✗✗  [EU-WEST] ←→ [ASIA]

Result:
- Entire system fails
- All users get errors
- System requires all nodes connected
```

**Real-World Analogy:**
- Like **regional offices** of a company
- If phone lines between offices go down, each office **continues working independently**
- They sync up later when connection restored

**Network Partition Causes:**
- **Physical**: Cable cuts, hardware failures
- **Network**: Router failures, firewall issues
- **Geographic**: Natural disasters, power outages
- **Congestion**: Network overload, DDoS attacks

**Technical Implementation:**
- **Data replication**: Keep copies on multiple nodes
- **Independent operation**: Each partition works alone
- **Conflict resolution**: Merge changes when partition heals
- **Quorum systems**: Majority voting

**Code Example:**
```python
# Partition Tolerant System
class PartitionTolerantDB:
    def __init__(self):
        self.local_node = Node("US-EAST")
        self.remote_nodes = [Node("EU-WEST"), Node("ASIA")]
    
    def write(self, key, value):
        # Write to local node (always succeeds)
        self.local_node.write(key, value)
        
        # Try to replicate to remote nodes
        for node in self.remote_nodes:
            try:
                node.write(key, value, timeout=100ms)
            except NetworkPartition:
                # Remote node unreachable due to partition
                # Queue write for later (eventual consistency)
                self.queue_for_replication(node, key, value)
                # System continues working!
        
        # Return success even if some nodes unreachable
        return "OK"
    
    def read(self, key):
        # Read from local node (partition tolerant)
        return self.local_node.read(key)
        
        # If local fails, try remote (if reachable)
        # System adapts to partition
```

**Partition Scenarios:**

```
Scenario 1: Complete Split (Split-Brain)
[Node 1, Node 2] ✗✗✗ [Node 3, Node 4]
- Two independent groups
- Each continues serving requests
- Conflict resolution needed when healed

Scenario 2: Node Isolation
[Node 1, Node 2, Node 3] ✗✗✗ [Node 4]
- Majority group continues normally
- Isolated node may reject writes (quorum)

Scenario 3: Multiple Partitions
[Node 1] ✗✗✗ [Node 2] ✗✗✗ [Node 3] ✗✗✗ [Node 4]
- Each node isolated
- Complex recovery scenario
```

---

## CAP Trade-offs: Choose 2 of 3

### Why Only 2 of 3?

In a distributed system with network partitions (P is mandatory):

```
         When Network Partition Occurs
                     ↓
         ┌───────────┴───────────┐
         ↓                       ↓
    Prioritize C?           Prioritize A?
         ↓                       ↓
   Sacrifice A             Sacrifice C
   (CP System)             (AP System)
         ↓                       ↓
   "Please wait..."      "Here's old data"
```

**The Fundamental Dilemma:**

During a network partition, you face a choice:

1. **Choose Consistency (C) over Availability (A)**:
   - Refuse to respond if you can't guarantee latest data
   - Better to return error than wrong data
   - **CP System**

2. **Choose Availability (A) over Consistency (C)**:
   - Always respond, even with stale data
   - Better to return something than nothing
   - **AP System**

**You CANNOT have both C and A during a partition!**

---

## CAP Combinations

### 1. CA Systems (Consistency + Availability, No Partition Tolerance)

**Characteristics:**
- Guarantee consistency and availability
- **Cannot handle network partitions**
- Typically single-node or same-datacenter systems
- Not truly distributed

**The Problem:**
- Modern distributed systems **MUST** handle network partitions
- Network failures are inevitable in distributed systems
- Therefore, **pure CA systems don't exist** in distributed environments

**Examples:**
- **Single-server RDBMS**: MySQL on one machine, PostgreSQL on one machine
- **Same-datacenter clusters**: All nodes in same rack (minimal partition risk)
- **Traditional RDBMS with replication** (before distributed focus)

**Reality Check:**
```
"CA systems are theoretical in distributed environments.
You can't prevent network partitions, so you must tolerate them.
Therefore, you must choose between CP or AP."
```

**Use Cases:**
- Single-server applications
- Non-distributed databases
- Systems where network partitions are "impossible"

---

### 2. CP Systems (Consistency + Partition Tolerance, Sacrifice Availability)

**Characteristics:**
- **Always return correct data** or error
- **Tolerate network partitions**
- **Sacrifice availability** during partitions
- May refuse requests if consistency can't be guaranteed

**Philosophy:**
> "Better to return an error than wrong data"

**How It Works:**

```
Scenario: Network partition occurs

[Node A] ✗✗✗ [Node B]
    ↓            ↓
  Write?       Write?
    ↓            ↓
 BLOCKED!     BLOCKED!

Result:
- Nodes can't coordinate to ensure consistency
- System rejects writes: "Service Unavailable"
- Reads might be blocked too (if can't guarantee latest)
- System is UNAVAILABLE but maintains CONSISTENCY
```

**Examples:**

#### 1. **Traditional RDBMS with Strong Consistency**
```sql
-- PostgreSQL with synchronous replication
-- postgresql.conf
synchronous_commit = on
synchronous_standby_names = 'standby1'

-- If standby unreachable:
INSERT INTO accounts (balance) VALUES (1000);
-- Error: could not connect to standby
-- Transaction blocked until standby responds
-- Ensures consistency, sacrifices availability
```

#### 2. **Apache HBase**
```
- Guarantees strong consistency
- Uses HDFS for partition tolerance
- During partition: region servers may be unavailable
- Prefers correctness over availability
```

#### 3. **MongoDB (Strict Mode)**
```javascript
// MongoDB with majority write concern
db.collection.insertOne(
  { name: "Alice", balance: 1000 },
  { writeConcern: { w: "majority" } }
)

// During partition:
// If majority of nodes unreachable → Write fails
// Ensures consistency, sacrifices availability
```

#### 4. **Consul**
- Service discovery and configuration
- Strong consistency via Raft consensus
- Leader election during partition
- May be unavailable until consensus reached

#### 5. **etcd**
```go
// etcd - distributed key-value store
// Uses Raft consensus algorithm
client.Put(context.Background(), "key", "value")

// During partition:
// If leader unreachable → Operation fails
// Waits for leader election
// Consistency maintained, availability sacrificed
```

#### 6. **Google Spanner**
- Globally distributed SQL database
- Strong consistency using TrueTime API
- May delay responses to ensure consistency

**When to Choose CP:**

✅ **Financial Systems**: Bank transactions, payment processing
✅ **Inventory Management**: Stock levels, reservations
✅ **Booking Systems**: Flight seats, hotel rooms
✅ **Critical Data**: Healthcare records, legal documents
✅ **Compliance**: Systems requiring audit trails

**Trade-off Example:**

```python
# CP System Behavior
def transfer_money(from_account, to_account, amount):
    # During network partition:
    
    # Check if can reach all nodes
    if not can_reach_majority_nodes():
        raise ServiceUnavailable("Cannot guarantee consistency")
        # User sees: "Service temporarily unavailable"
        # But data remains consistent!
    
    # Proceed with transaction
    begin_transaction()
    deduct(from_account, amount)
    add(to_account, amount)
    
    # Wait for confirmation from majority
    commit_with_majority_consensus()
    
    return "Success"
```

**Advantages:**
✅ Strong data integrity
✅ No data corruption
✅ Predictable behavior
✅ Compliance-friendly

**Disadvantages:**
❌ Service downtime during partitions
❌ Reduced availability
❌ May frustrate users (errors)
❌ Not suitable for high-availability needs

---

### 3. AP Systems (Availability + Partition Tolerance, Sacrifice Consistency)

**Characteristics:**
- **Always available** - never refuse requests
- **Tolerate network partitions**
- **Sacrifice strong consistency** - may return stale data
- Use **eventual consistency**

**Philosophy:**
> "Better to return something (even if slightly outdated) than nothing"

**How It Works:**

```
Scenario: Network partition occurs

[Node A] ✗✗✗ [Node B]
    ↓            ↓
Write "X"    Write "Y"
    ↓            ↓
  Success!    Success!

Result:
- Both writes succeed independently
- Nodes have different data temporarily
- System is AVAILABLE during partition
- Consistency sacrificed (temporary)
- Data converges later (eventual consistency)
```

**Examples:**

#### 1. **Amazon DynamoDB**
```python
# DynamoDB - eventual consistency by default
response = dynamodb.get_item(
    TableName='users',
    Key={'user_id': '123'}
)

# Returns immediately (available)
# Might return slightly stale data (eventually consistent)
```

#### 2. **Apache Cassandra**
```sql
-- Cassandra tunable consistency
-- Low consistency = High availability
INSERT INTO users (id, name, email) 
VALUES (123, 'Alice', 'alice@example.com');

-- Write succeeds if ANY node responds
-- Other nodes updated asynchronously
-- Always available, eventually consistent
```

**Cassandra Consistency Levels:**
```
ONE     → Write to 1 node (highest availability)
QUORUM  → Write to majority (balanced)
ALL     → Write to all nodes (lowest availability)

AP systems typically use ONE or QUORUM
```

#### 3. **Riak**
```erlang
%% Riak - designed for availability
%% Even during network partition, accepts writes
%% Uses vector clocks for conflict resolution

riakc_pb_socket:put(Pid, Object)
%% Returns success immediately
%% Replication happens asynchronously
```

#### 4. **Couchbase**
```javascript
// Couchbase - eventually consistent
bucket.upsert('user:123', {
  name: 'Alice',
  balance: 1000
})

// During partition:
// Different data centers accept writes
// Conflicts resolved via revision IDs
// System remains available
```

#### 5. **Amazon S3**
```python
# S3 - eventual consistency (for some operations)
s3.put_object(
    Bucket='my-bucket',
    Key='file.txt',
    Body='Hello World'
)

# Immediately returns success
# Object available eventually across all regions
# May read old version briefly
```

#### 6. **DNS (Domain Name System)**
```
- Highly available distributed system
- Updates propagate slowly (TTL)
- May return stale IP addresses briefly
- Classic AP system
```

**When to Choose AP:**

✅ **Social Media**: Likes, comments, posts (ok if slightly delayed)
✅ **Content Delivery**: Videos, images (stale ok)
✅ **Shopping Carts**: Temporary inconsistency acceptable
✅ **Analytics**: Approximate data acceptable
✅ **Collaborative Tools**: Google Docs (operational transformation)
✅ **Caching Systems**: Redis, Memcached

**Trade-off Example:**

```python
# AP System Behavior
def get_user_profile(user_id):
    # Always returns a response (availability)
    
    try:
        # Try primary node
        return primary_node.get(user_id)
    except NetworkPartition:
        # Primary unreachable? Return from replica
        # Might be stale, but system stays available
        return replica_node.get(user_id)
    
    # Never throws "Service Unavailable"
    # Always returns something (maybe outdated)
```

**Conflict Resolution Strategies:**

```python
# Last Write Wins (LWW)
def resolve_conflict(value1, value2):
    # Use timestamp to pick winner
    return value1 if value1.timestamp > value2.timestamp else value2

# Vector Clocks
def resolve_conflict(value1, value2):
    # Track causality
    if value1.vector_clock > value2.vector_clock:
        return value1
    elif value2.vector_clock > value1.vector_clock:
        return value2
    else:
        # Concurrent writes - application decides
        return merge(value1, value2)

# Application-Level Merge
def resolve_shopping_cart_conflict(cart1, cart2):
    # Merge items from both carts (union)
    return cart1.items + cart2.items
```

**Advantages:**
✅ High availability (no downtime)
✅ Better user experience (no errors)
✅ Good for read-heavy workloads
✅ Scales easily

**Disadvantages:**
❌ Temporary data inconsistencies
❌ Complex conflict resolution
❌ Not suitable for critical transactions
❌ May show stale data

---

## CAP Theorem in Practice

### Database Classification

```
CP Systems (Consistency + Partition Tolerance):
├── HBase
├── MongoDB (with strong consistency)
├── Redis (with replication)
├── Consul
├── etcd
└── Google Spanner

AP Systems (Availability + Partition Tolerance):
├── Cassandra
├── DynamoDB
├── Riak
├── CouchDB
├── Voldemort
└── SimpleDB

CA Systems (Theoretical in distributed environments):
├── PostgreSQL (single node)
├── MySQL (single node)
└── Traditional RDBMS
```

### Real-World Examples

#### Example 1: Facebook - AP System

```
Scenario: User likes a post

During Network Partition:
[US Data Center] ✗✗✗ [EU Data Center]

US User likes post:
  → Write to US data center (success)
  → EU users might not see like immediately
  → Eventually propagates to EU
  
EU User likes same post:
  → Write to EU data center (success)
  → Both writes succeed independently
  → Like counter eventually becomes consistent

Result:
✅ High availability (no errors)
✅ Partition tolerance (works during split)
❌ Temporary inconsistency (acceptable for likes)
```

#### Example 2: Banking - CP System

```
Scenario: Transfer money between accounts

During Network Partition:
[Main Server] ✗✗✗ [Replica Server]

User attempts transfer:
  → System detects partition
  → Cannot guarantee consistency
  → Rejects transaction: "Service temporarily unavailable"
  
Result:
✅ Strong consistency (no data corruption)
✅ Partition tolerance (detected partition)
❌ Reduced availability (user sees error)
```

#### Example 3: E-commerce - Hybrid Approach

```
Product Catalog → AP System (eventual consistency ok)
  - Product descriptions can be slightly stale
  - High availability more important
  
Shopping Cart → AP System (eventual consistency ok)
  - Merge conflicts if needed
  - Better to show something than error
  
Checkout/Payment → CP System (strong consistency required)
  - Inventory must be accurate
  - Payment must be consistent
  - Better to show error than oversell
```

---

## Tunable Consistency

Many modern databases offer **tunable consistency** - adjust the trade-off based on operation.

### Cassandra Example

```sql
-- Tunable consistency per query
-- AP-leaning (high availability)
SELECT * FROM users WHERE id = 123 
USING CONSISTENCY ONE;  -- Read from any 1 node

-- CP-leaning (strong consistency)
SELECT * FROM accounts WHERE id = 456 
USING CONSISTENCY QUORUM;  -- Read from majority

-- Fully CP (all nodes)
SELECT * FROM transactions WHERE id = 789 
USING CONSISTENCY ALL;  -- Read from all nodes
```

### MongoDB Example

```javascript
// AP: Fast reads, might be stale
db.products.find({}).readConcern("local")

// CP: Guaranteed latest data
db.accounts.find({}).readConcern("linearizable")

// Balanced: Read from majority
db.orders.find({}).readConcern("majority")
```

---

## Modern Perspective: PACELC Theorem

**Extension of CAP**: PACELC = "PAC" + "ELC"

```
IF Partition (P):
  Choose between Availability (A) and Consistency (C)
ELSE (E):
  Choose between Latency (L) and Consistency (C)
```

**Key Insight:** Even without partitions, there's a trade-off between latency and consistency.

### Examples

**PA/EL Systems** (Available during partition, Low latency):
- Cassandra, DynamoDB, Riak
- Prioritize availability and speed

**PC/EC Systems** (Consistent during partition, Strong consistency):
- HBase, MongoDB, BigTable
- Prioritize correctness

**PA/EC Systems** (Available during partition, but consistent otherwise):
- Cosmos DB (with eventual consistency mode)

---

## Choosing the Right System

### Decision Framework

```
┌─────────────────────────────────────────────┐
│   Is data correctness absolutely critical?  │
└─────────────────┬───────────────────────────┘
                  ↓
        YES ─────┴───── NO
         ↓               ↓
    CP System        AP System
         ↓               ↓
    Examples:        Examples:
    - Banking        - Social Media
    - Inventory      - Content Delivery
    - Reservations   - Caching
    - Compliance     - Analytics
```

### Questions to Ask

1. **Can I tolerate stale data?**
   - YES → AP System
   - NO → CP System

2. **Is downtime acceptable?**
   - YES → CP System
   - NO → AP System

3. **What's worse: wrong data or no data?**
   - Wrong data → CP System
   - No data → AP System

4. **Do I need regulatory compliance?**
   - YES → CP System
   - NO → AP or CP

5. **Is user experience more important than accuracy?**
   - YES → AP System
   - NO → CP System

---

## CAP Misconceptions

### Myth 1: "You must choose 2 of 3"
**Reality:** You choose 2 when a partition occurs. Without partitions, you can have CA.

### Myth 2: "It's a binary choice"
**Reality:** Modern databases offer tunable consistency - adjust per operation.

### Myth 3: "AP systems are eventually consistent"
**Reality:** AP systems CAN provide strong consistency when there's no partition.

### Myth 4: "CP systems are always unavailable"
**Reality:** CP systems are only unavailable during partitions that prevent consistency.

### Myth 5: "All NoSQL databases are AP"
**Reality:** HBase, MongoDB (strict mode) are CP systems.

---

## Key Takeaways

1. 🎯 **CAP Theorem**: Consistency, Availability, Partition Tolerance - pick 2 during partition
2. 🌐 **P is Mandatory**: Distributed systems must handle network partitions
3. ⚖️ **CP vs AP**: Choose based on business requirements
4. 🔧 **Tunable**: Many databases allow per-operation consistency levels
5. 💰 **Trade-offs**: No perfect solution - every choice has consequences
6. 🎭 **Hybrid Approach**: Use different databases for different data types
7. 📊 **Context Matters**: Same company may use both CP and AP systems

**Remember:**
> "CAP Theorem isn't about what you can build, it's about understanding the trade-offs you're making. Choose wisely based on what matters most to your users and business!"

---

## DBMS vs File System vs Excel

### Comparison Table

| Feature | File System | Excel | DBMS |
|---------|------------|-------|------|
| **Data Structure** | Unstructured files | Rows & columns in sheets | Structured tables with relationships |
| **Data Size** | Limited by OS | ~1 million rows max | Millions to billions of records |
| **Concurrent Access** | Poor (file locking) | Limited (conflicts) | Excellent (multiple users) |
| **Data Integrity** | No built-in constraints | Manual validation | Built-in constraints & rules |
| **Query Capability** | Manual search | Basic formulas & filters | Powerful SQL queries |
| **Data Redundancy** | High (duplicate files) | High (copy-paste data) | Low (normalized design) |
| **Security** | OS-level only | Password protection | Multi-level (user, role, object) |
| **Transaction Support** | None | None | Full ACID support |
| **Backup & Recovery** | Manual file copies | Manual saves/autosave | Automated backup & recovery |
| **Scalability** | Poor | Very limited | Highly scalable |
| **Cost** | Free (built-in OS) | Low (MS Office) | Varies (free to enterprise) |
| **Learning Curve** | Easy | Easy | Moderate to steep |
| **Best Use Case** | Simple storage | Small datasets, calculations | Enterprise applications |

### File System

#### What is it?
- Traditional method of storing data in files (text, binary, etc.)
- Managed by operating system (Windows, Linux, macOS)
- Files organized in directories/folders

#### Advantages
- ✅ Simple and easy to use
- ✅ No additional software needed
- ✅ Good for unstructured data (documents, images)
- ✅ Fast for small amounts of data
- ✅ Direct file access

#### Disadvantages (Major Problems)

##### 1. **Data Redundancy and Inconsistency**
- Same data is duplicated in multiple files
- **Example**: Employee address stored in payroll.txt, hr.txt, benefits.txt
- **Problem**: Update address in one file but forget others → inconsistent data
- Wastes storage space
- Hard to maintain and synchronize

##### 2. **Difficulty in Accessing Data**
- Need to write new programs for each new task
- No standard query language
- **Example**: Want to find "employees earning > $50k in IT dept"
  - In File System: Write a custom program to read files, parse, filter
  - In DBMS: Simple SQL query
- Time-consuming and requires programming knowledge
- Ad-hoc queries are nearly impossible

##### 3. **Data Isolation**
- Data scattered in various files with different formats
- Files may be in different formats (.txt, .csv, .dat)
- Hard to write programs that access data from multiple files
- **Example**: Combining employee data (CSV) with department data (text file)
- Difficult to establish relationships between data

##### 4. **Integrity Problems**
- No automatic data validation
- Integrity constraints must be coded in every program
- **Example**: "Salary must be positive", "Age must be 18-65"
- If constraint needs to change, must modify all programs
- Easy to violate constraints accidentally
- No centralized enforcement

##### 5. **Atomicity Problems**

**What is Atomicity?**
- **Atomicity** means "all or nothing" - a transaction either completes fully or has no effect at all
- Comes from the word "atom" (indivisible)
- A transaction is treated as a single, indivisible unit of work

**The Problem in File Systems:**
- No transaction support
- Operations can't be rolled back
- No guarantee that all steps complete together
- Partial updates can leave system in inconsistent state

**Real-World Example 1: Money Transfer**
```
Transaction: Transfer $500 from Account A to Account B

Step 1: Read balance of Account A ($1000)
Step 2: Deduct $500 from Account A → $500
Step 3: Read balance of Account B ($2000)
Step 4: Add $500 to Account B → $2500
```

**What can go wrong without atomicity:**
- System crashes after Step 2 but before Step 4
- Result: $500 deducted from A, but never added to B
- **Money disappears!** 💸
- Database is now in inconsistent state

**With Atomicity (DBMS):**
- Either ALL steps complete successfully → COMMIT
- OR if any step fails → ROLLBACK (undo everything)
- Money can never disappear
- System remains consistent

**Real-World Example 2: Online Shopping**
```
Transaction: Place an order

Step 1: Reduce product inventory (quantity - 1)
Step 2: Create order record
Step 3: Charge customer's credit card
Step 4: Create shipping entry
```

**Without Atomicity:**
- If crash after Step 1 (inventory reduced)
- But no order created, no payment charged
- Result: Lost inventory, no sale!

**With Atomicity:**
- All 4 steps succeed together, or none happen
- Inventory stays consistent with orders

**Real-World Example 3: Student Enrollment**
```
Transaction: Enroll student in course

Step 1: Check if course has available seats
Step 2: Add student to course roster
Step 3: Update course enrollment count
Step 4: Charge student's account
Step 5: Send confirmation email
```

**Without Atomicity:**
- Crash after Step 2
- Student added to roster, but count not updated
- Course appears to have more seats than reality
- Account not charged!

**How DBMS Ensures Atomicity:**
1. **Transaction Log**: Records every operation
2. **Commit Point**: All operations successful
3. **Rollback**: If failure, undo all changes using log
4. **Checkpoint**: Save consistent state periodically

**Summary:**
- **File System**: ❌ No atomicity → Partial updates possible
- **DBMS**: ✅ Atomicity guaranteed → All-or-nothing execution

##### 6. **Concurrent-Access Anomalies**
- Multiple users accessing same file causes problems
- File locking prevents simultaneous access
- **Problem 1 - Lost Update**:
  - User A reads balance: $1000
  - User B reads balance: $1000
  - User A deposits $100, writes $1100
  - User B deposits $50, writes $1050
  - Result: $1050 (lost User A's update!)
- **Problem 2 - File Locking**:
  - User A opens file for editing
  - User B cannot access until User A closes
- Reduces productivity and efficiency

##### 7. **Security Problems**
- Only OS-level file permissions (read/write/execute)
- Can't restrict access to specific data items
- **Example**: Can't allow HR to see salary but not SSN
- All-or-nothing access: Either full file access or none
- No user authentication within the application
- No audit trail of who accessed what
- Difficult to implement fine-grained access control

---

#### Summary: Why File Systems Fail
All these problems arise because:
- No centralized control
- No standard access method
- Application programs are data-dependent
- No separation between data and programs

**Solution**: Database Management System (DBMS) solves all these problems!

#### Example Scenario
```
employees.txt
departments.txt
salaries.txt
```
- Each file managed separately
- Updating employee info requires checking multiple files
- No automatic validation if department exists
- Risk of data mismatch

---

### Excel (Spreadsheet)

#### What is it?
- Spreadsheet software for organizing data in rows and columns
- Part of Microsoft Office suite
- Good for small to medium datasets with calculations

#### Advantages
- ✅ User-friendly interface (GUI)
- ✅ Built-in formulas and functions
- ✅ Quick data visualization (charts, graphs)
- ✅ No programming required
- ✅ Good for analysis and reporting
- ✅ Flexible formatting
- ✅ Easy to share (email, cloud)
- ✅ Offline access

#### Disadvantages
- ❌ **Size Limitations**: Max ~1,048,576 rows in Excel
- ❌ **Poor Concurrent Access**: Multiple users cause conflicts
- ❌ **No Data Integrity**: Easy to input invalid data
- ❌ **Data Redundancy**: Copy-paste creates duplicates
- ❌ **Limited Relationships**: Can't enforce foreign keys
- ❌ **Performance Issues**: Slow with large datasets
- ❌ **No Transaction Control**: Can't undo multiple operations
- ❌ **Version Control Problems**: Multiple copies, confusion
- ❌ **Limited Security**: Basic password protection
- ❌ **Error-Prone**: Formula mistakes, accidental deletions

#### Example Scenario
```
Sheet1: Employees (ID, Name, DeptID, Salary)
Sheet2: Departments (DeptID, DeptName)
```
- Manual VLOOKUP to link data
- No automatic validation if DeptID exists
- Performance degrades with thousands of rows
- Multiple people can't edit simultaneously

---

### DBMS (Database Management System)

#### What is it?
- Software designed to store, retrieve, and manage large amounts of structured data
- Examples: MySQL, PostgreSQL, Oracle, SQL Server, MongoDB

#### Advantages
- ✅ **Data Integrity**: Constraints ensure valid data
- ✅ **Data Consistency**: Updates reflect everywhere
- ✅ **Reduced Redundancy**: Normalization eliminates duplicates
- ✅ **Excellent Concurrent Access**: Multiple users simultaneously
- ✅ **Powerful Queries**: Complex SQL operations
- ✅ **Relationships**: Foreign keys link tables
- ✅ **Transaction Support**: ACID properties, rollback
- ✅ **Strong Security**: User roles, permissions, encryption
- ✅ **Automated Backup**: Point-in-time recovery
- ✅ **Highly Scalable**: Handles millions of records
- ✅ **Data Independence**: Changes don't affect applications

#### Disadvantages
- ❌ **Complex Setup**: Requires installation and configuration
- ❌ **Learning Curve**: Need to learn SQL and concepts
- ❌ **Cost**: Enterprise versions can be expensive
- ❌ **Requires Hardware**: Need server resources
- ❌ **Administration**: Need DBA for large systems
- ❌ **Overkill for Simple Tasks**: Too complex for small projects

#### Example Scenario
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    DeptID INT,
    Salary DECIMAL(10,2),
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
);

CREATE TABLE Departments (
    DeptID INT PRIMARY KEY,
    DeptName VARCHAR(100)
);
```
- Automatic validation (can't insert invalid DeptID)
- Multiple users can query and update simultaneously
- Complex queries: "Find avg salary by department"
- Transaction support: Rollback if error occurs

---

### When to Use What?

#### Use **File System** when:
- Storing unstructured data (documents, images, videos)
- Simple, small-scale storage needs
- No need for complex queries or relationships
- Single user access
- Example: Personal documents, photos, logs

#### Use **Excel** when:
- Small to medium datasets (< 100,000 rows)
- Quick calculations and analysis needed
- Creating charts and visualizations
- Sharing simple data with non-technical users
- Budget tracking, inventory lists, small reports
- Example: Monthly expense tracker, product catalog

#### Use **DBMS** when:
- Large datasets (> 100,000 records)
- Multiple concurrent users
- Data integrity is critical
- Complex relationships between data
- Need for security and access control
- Transaction support required
- Enterprise applications
- Example: E-commerce website, banking system, hospital management

---

### Real-World Example: Student Management

#### File System Approach
```
students.txt
courses.txt
enrollments.txt
```
- Manual searching through files
- No validation if student/course exists
- Hard to get "students enrolled in CS101"

#### Excel Approach
```
Students sheet: StudentID, Name, Email
Courses sheet: CourseID, CourseName
Enrollments sheet: StudentID, CourseID, Grade
```
- VLOOKUP to link data
- Slows down with 10,000+ students
- Multiple people can't edit together
- Easy to break formulas

#### DBMS Approach
```sql
CREATE TABLE Students (...);
CREATE TABLE Courses (...);
CREATE TABLE Enrollments (
    StudentID INT,
    CourseID INT,
    Grade CHAR(2),
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID),
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)
);

-- Query: Find all students in a course
SELECT s.Name 
FROM Students s 
JOIN Enrollments e ON s.StudentID = e.StudentID 
WHERE e.CourseID = 'CS101';
```
- Guaranteed data integrity
- Fast queries even with millions of records
- Multiple users can access simultaneously
- Automatic validation

---

### Migration Path

Most organizations follow this evolution:

1. **Start**: Excel spreadsheets (small business)
2. **Growth**: Multiple Excel files, becoming unmanageable
3. **Problems**: Data inconsistency, version conflicts, size limits
4. **Solution**: Migrate to DBMS (MySQL, PostgreSQL)
5. **Scale**: As data grows, upgrade to enterprise DBMS

**Key Takeaway**: Choose the tool based on your data size, complexity, number of users, and integrity requirements!

---

## Database Architecture

### View of Data (Three-Schema Architecture)

#### Purpose of DBMS Architecture
- **Main Purpose**: Provide users with an **abstract view** of the data
- The system **hides** certain details of how the data is stored and maintained
- Simplifies user interaction with the system through several levels of abstraction

#### Main Objective
- Enable **multiple users** to access the same data
- Provide **personalized view** for each user
- Store the **underlying data only once** (no redundancy)
- Achieve data independence

---

### Three Levels of Data Abstraction

```
┌─────────────────────────────────────────┐
│     VIEW LEVEL (External Level)        │  ← What users see
│  View 1  │  View 2  │  View 3  │ ...   │
├─────────────────────────────────────────┤
│   LOGICAL LEVEL (Conceptual Level)     │  ← What data & relationships
│         Database Schema                 │
├─────────────────────────────────────────┤
│   PHYSICAL LEVEL (Internal Level)      │  ← How data is stored
│    Storage Structure & Indexes          │
└─────────────────────────────────────────┘
```

---

### 1. Physical Level / Internal Level

**The Lowest Level of Abstraction**

#### Description
- Describes **how the data are actually stored** on storage media
- Deals with complex low-level data structures
- Closest to physical storage

#### Components
- **Low-level data structures used**: B-trees, hash tables, linked lists
- **Physical schema**: Describes physical storage structure of the database
- **Storage allocation**: How memory/disk space is allocated (N-ary tree, etc.)
- **Data compression**: Techniques to reduce storage space
- **Data encryption**: Security at storage level

#### Goal
- **Efficient access to data**
- Optimize storage and retrieval performance
- Must define algorithms that allow efficient access

#### Who Cares?
- Database administrators (DBAs)
- System programmers
- Database engine developers

#### Example
```
Student record stored as:
- Block size: 4KB
- Record length: 128 bytes
- Index: B+ tree on StudentID
- Location: Cylinder 10, Track 5, Sector 20
- Compression: Run-length encoding
- Pointer: Address 0x7F3A2B10
```

---

### 2. Logical Level / Conceptual Level

**The Middle Level**

#### Description
- Describes **what data are stored** in the database
- Describes **what relationships exist** among those data
- Entire database view from designer's perspective
- Hides low-level implementation details

#### Components
- **Conceptual schema**: Complete design of the database
  - Tables/entities and their attributes
  - Data types of attributes
  - Relationships between tables
  - Integrity constraints
- User at logical level does **not need to be aware** of physical-level structures

#### Who Decides?
- **DBA (Database Administrator)** decides:
  - What information to keep in the database
  - What relationships to maintain
  - Integrity constraints to enforce
  - Security and authorization

#### Goal
- **Ease of use** for database designers and administrators
- Provide complete view without physical complexity

#### Example
```sql
-- Conceptual Schema
ENTITY: Student
Attributes:
  - StudentID: INTEGER (Primary Key)
  - Name: VARCHAR(100)
  - Email: VARCHAR(100) UNIQUE
  - DeptID: INTEGER (Foreign Key)
  - DateOfBirth: DATE
  - GPA: DECIMAL(3,2)

RELATIONSHIP: Student BELONGS TO Department
- One student belongs to one department
- One department has many students (1:N)

CONSTRAINTS:
- StudentID must be unique and not null
- GPA must be between 0.00 and 4.00
- DeptID must exist in Department table
```

---

### 3. View Level / External Level

**The Highest Level of Abstraction**

#### Description
- Simplifies interaction with the system
- Provides **different view to different end-users**
- Only relevant data shown to each user
- Security through limiting data visibility

#### Components
- **View schema**: Describes the database part that a particular user group is interested in
- **Hides** the remaining database from that user group
- Multiple views can exist for the same database

#### Purpose
- **Customization**: Each user sees only what they need
- **Security**: Users cannot see data they shouldn't access
- **Simplification**: Complex database appears simple to users
- **Different perspectives**: Same data, different interpretations

#### Goal
- Simplify user interaction
- Provide role-based access
- Enhance security

#### Who Uses?
- **End-users**: Employees, customers, students, etc.
- Each user group has different requirements
- Different applications may have different views

#### Examples

**View 1: Student View**
```sql
CREATE VIEW StudentView AS
SELECT StudentID, Name, CourseName, Grade
FROM Students S
JOIN Enrollments E ON S.StudentID = E.StudentID
JOIN Courses C ON E.CourseID = C.CourseID
WHERE S.StudentID = CURRENT_USER_ID;
```
- Students see: Their own courses and grades
- Students DON'T see: Other students' data, salary info

**View 2: Faculty View**
```sql
CREATE VIEW FacultyView AS
SELECT S.StudentID, S.Name, C.CourseName, E.Grade
FROM Students S
JOIN Enrollments E ON S.StudentID = E.StudentID
JOIN Courses C ON E.CourseID = C.CourseID
WHERE C.InstructorID = CURRENT_FACULTY_ID;
```
- Faculty see: All students in their courses
- Faculty DON'T see: Students in other courses, salary info

**View 3: HR View**
```sql
CREATE VIEW HRView AS
SELECT EmployeeID, Name, Department, Salary, Performance
FROM Employees;
```
- HR sees: Employee details including salary
- HR DON'T see: Technical database details

**View 4: Payroll View**
```sql
CREATE VIEW PayrollView AS
SELECT EmployeeID, Name, Salary, BankAccount, TaxInfo
FROM Employees;
```
- Payroll sees: Financial information
- Payroll DON'T see: Performance reviews, personal details

---

### Data Independence

#### 1. Physical Data Independence
- Ability to **change physical schema** without affecting conceptual schema
- Changes at physical level are transparent to logical level

**Examples:**
- Changing storage device (HDD to SSD)
- Changing indexing strategy (B-tree to Hash)
- Data compression techniques
- Moving data to different server
- Changing file organization

**Benefit**: Applications don't need to be rewritten when storage changes

#### 2. Logical Data Independence
- Ability to **change conceptual schema** without affecting external schemas (views)
- Changes at logical level don't affect user views

**Examples:**
- Adding new attributes to a table
- Creating new tables
- Changing relationships
- Modifying constraints

**Benefit**: User applications continue to work even if database structure changes

---

### Summary: Why Three-Schema Architecture?

| Level | Focus | Users | Example |
|-------|-------|-------|---------|
| **View Level/external** | What users see | End users, Applications | "Show my courses" |
| **Logical Level/conceptual** | What data exists | DBA, Designers | "Students table with attributes" |
| **Physical Level/internal** | How data is stored | System programmers | "B+ tree index on disk block 1024" |

**Key Benefits:**
1. ✅ **Data Abstraction**: Hide complexity from users
2. ✅ **Data Independence**: Changes at one level don't affect others
3. ✅ **Multiple Views**: Different users see different perspectives
4. ✅ **Security**: Users only access what they need
5. ✅ **Flexibility**: Easy to modify without affecting applications
6. ✅ **Efficiency**: Optimize physical storage without affecting logic

---

### Database Schema vs Database Instance

#### Database Schema
**Definition**: The overall design/structure of the database

**Characteristics:**
- **Blueprint** of the database
- Describes how data is organized
- Defines tables, attributes, data types, constraints, relationships
- **Rarely changes** - relatively static
- Like the "plan" or "architecture" of a building

**Example:**
```sql
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(100) NOT NULL,
    Email VARCHAR(100) UNIQUE,
    DeptID INT,
    GPA DECIMAL(3,2),
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
);
```
This is the **schema** - it defines the structure

---

#### Database Instance (Database State)
**Definition**: The actual data stored in the database at a particular moment in time

**Characteristics:**
- **Snapshot** of the database at a specific point in time
- The actual content/data stored in tables
- **Changes frequently** - very dynamic
- Changes with every INSERT, UPDATE, DELETE operation
- Like the "actual building with people and furniture"

**Example:**
```
Students Table (Instance at 10:00 AM on Nov 10, 2025):
┌───────────┬────────────┬──────────────────┬────────┬──────┐
│ StudentID │    Name    │      Email       │ DeptID │ GPA  │
├───────────┼────────────┼──────────────────┼────────┼──────┤
│   101     │ John Doe   │ john@uni.edu     │   1    │ 3.75 │
│   102     │ Jane Smith │ jane@uni.edu     │   2    │ 3.90 │
│   103     │ Bob Wilson │ bob@uni.edu      │   1    │ 3.50 │
└───────────┴────────────┴──────────────────┴────────┴──────┘

After INSERT INTO Students VALUES (104, 'Alice Brown', 'alice@uni.edu', 2, 3.85):

Students Table (Instance at 10:05 AM on Nov 10, 2025):
┌───────────┬─────────────┬──────────────────┬────────┬──────┐
│ StudentID │    Name     │      Email       │ DeptID │ GPA  │
├───────────┼─────────────┼──────────────────┼────────┼──────┤
│   101     │ John Doe    │ john@uni.edu     │   1    │ 3.75 │
│   102     │ Jane Smith  │ jane@uni.edu     │   2    │ 3.90 │
│   103     │ Bob Wilson  │ bob@uni.edu      │   1    │ 3.50 │
│   104     │ Alice Brown │ alice@uni.edu    │   2    │ 3.85 │ ← New row!
└───────────┴─────────────┴──────────────────┴────────┴──────┘
```
The data in the table is the **instance** - it changes over time

---

#### Key Differences

| Aspect | Schema | Instance |
|--------|--------|----------|
| **Definition** | Database structure/design | Actual data at a moment |
| **Nature** | Logical description | Physical data |
| **Frequency of Change** | Rarely changes | Changes frequently |
| **Changes When** | Alter table structure | INSERT/UPDATE/DELETE |
| **Analogy** | Blueprint of a house | Contents of the house |
| **Another Analogy** | Variable declaration | Variable value |
| **Example** | Table definition (columns, types) | Rows of data in table |
| **Defined By** | DDL (Data Definition Language) | DML (Data Manipulation Language) |
| **Visibility** | DESCRIBE or SHOW TABLES | SELECT query results |

---

#### Real-World Analogy

**Think of a Library:**

**Schema (Structure):**
- Books must have: ISBN, Title, Author, Year, Genre
- Members must have: MemberID, Name, Email, Phone
- Loans must have: LoanID, BookISBN, MemberID, DueDate
- Rules: ISBN is unique, MemberID is unique, etc.

**Instance (Content at 3 PM today):**
- Books table has 5,000 actual books
- Members table has 300 actual members
- Loans table has 150 current loans
- At 4 PM, someone borrows a book → instance changes (151 loans)
- Tomorrow, someone returns a book → instance changes (150 loans)
- The schema (structure) remains the same!

---

#### Programming Analogy

```python
# Schema (Class definition - structure)
class Student:
    def __init__(self, student_id, name, email, gpa):
        self.student_id = student_id  # INT
        self.name = name              # STRING
        self.email = email            # STRING
        self.gpa = gpa                # FLOAT

# Instances (Objects - actual data)
student1 = Student(101, "John Doe", "john@uni.edu", 3.75)
student2 = Student(102, "Jane Smith", "jane@uni.edu", 3.90)
student3 = Student(103, "Bob Wilson", "bob@uni.edu", 3.50)

# The class definition (schema) stays the same
# The objects (instances) are created and destroyed
```

---

#### Types of Schemas

**1. Physical Schema**
- How data is stored physically on disk
- File organization, indexing methods
- Example: "Use B+ tree index on StudentID"

**2. Logical Schema (Conceptual Schema)**
- Overall logical structure of database
- Tables, attributes, relationships, constraints
- Most important for users and application programmers
- Example: "Students table with 5 attributes"

**3. View Schema (External Schema)**
- Individual user views
- Subset of logical schema
- Example: "Students can see only their own records"

---

#### Important Notes

**Schema Evolution:**
- When business requirements change, schema may need to change
- Example: Add new column "DateOfBirth" to Students table
- This is called **schema evolution** or **schema modification**
- Requires ALTER TABLE commands

**Instance Lifecycle:**
```
Empty Database (Initial State)
    ↓
INSERT operations → Database grows
    ↓
UPDATE operations → Data modified
    ↓
DELETE operations → Data removed
    ↓
TRUNCATE → All data removed (back to empty)
```

**Key Point:**
- **Schema** = What CAN be stored (structure/rules)
- **Instance** = What IS stored (actual data/state)

---

#### Schema vs Instance: Question Practice

**Q1:** When you execute `CREATE TABLE`, do you modify schema or instance?
**A1:** **Schema** - You're defining the structure

**Q2:** When you execute `INSERT INTO`, do you modify schema or instance?
**A2:** **Instance** - You're adding data

**Q3:** When you execute `ALTER TABLE ADD COLUMN`, do you modify schema or instance?
**A3:** **Schema** - You're changing the structure

**Q4:** When you execute `UPDATE`, do you modify schema or instance?
**A4:** **Instance** - You're modifying existing data

**Q5:** When you execute `DELETE FROM`, do you modify schema or instance?
**A5:** **Instance** - You're removing data

**Q6:** When you execute `DROP TABLE`, what happens?
**A6:** Both **schema** (table structure removed) and **instance** (all data lost)

---

## DBMS Application Architecture

### Overview

**DBMS Application Architecture** defines how applications interact with the database and where the processing logic resides. The architecture determines:
- Where the application logic runs
- How data is processed
- Network communication patterns
- Scalability and performance
- Deployment complexity

---

### Types of DBMS Application Architectures

```
Evolution of Database Architectures:

1950s-1970s  →  Centralized (Mainframe)
1980s-1990s  →  Client-Server (2-Tier)
1990s-2000s  →  Three-Tier Architecture
2000s-Present → N-Tier & Cloud Architecture
```

---

### 1. Centralized Architecture (Single-Tier)

#### Structure
```
┌─────────────────────────────────────┐
│         MAINFRAME/SERVER            │
│  ┌──────────────────────────────┐   │
│  │  Application + DBMS + Data   │   │
│  │  (Everything in one place)   │   │
│  └──────────────────────────────┘   │
│            ↕  ↕  ↕  ↕               │
│        Dumb Terminals                │
│      (Input/Output only)             │
└─────────────────────────────────────┘
```

#### Characteristics
- **All processing** happens on a central mainframe
- Users access via **dumb terminals** (no processing power)
- Terminals only display output and capture input
- Single point of processing and storage
- Used in mainframe era (1960s-1980s)

#### Advantages
- ✅ **Centralized control**: Easy to manage and maintain
- ✅ **Data security**: All data in one secure location
- ✅ **Consistent performance**: No network latency issues
- ✅ **Simple backup**: Single point to backup
- ✅ **No data redundancy**: One copy of data

#### Disadvantages
- ❌ **Single point of failure**: If server fails, entire system down
- ❌ **Poor scalability**: Limited by single server capacity
- ❌ **High cost**: Expensive mainframe hardware
- ❌ **Limited concurrent users**: Bottleneck at central server
- ❌ **No flexibility**: Hard to upgrade or modify

#### Example Use Cases
- Legacy banking systems
- Government mainframe systems
- Old airline reservation systems

---

### 2. Two-Tier Architecture (Client-Server)

#### Structure
```
┌─────────────────┐         Network         ┌──────────────┐
│  CLIENT TIER    │ ←――――――――――――――――――――→ │ SERVER TIER  │
│  (Presentation  │                         │   (DBMS +    │
│   + Business    │    SQL Queries          │    Data)     │
│   Logic)        │ ―――――――――――――――――――→   │              │
│                 │ ←―――――――――――――――――――    │              │
│  Desktop App    │    Result Sets          │  Database    │
└─────────────────┘                         └──────────────┘
   (Fat Client)                              (Database Server)
```

#### Characteristics
- **Client (Tier 1)**: User interface + Application logic
- **Server (Tier 2)**: Database management system + Data
- Direct communication between client and database
- Also called **Fat Client** or **Thick Client** architecture

#### Two Variants

**A. Thin Client Model**
- Most logic on server
- Client only handles UI
- Example: Web-based applications accessing database

**B. Thick Client Model**
- Most logic on client
- Server only manages data
- Example: Desktop applications (MS Access, VB applications)

#### Advantages
- ✅ **Better than centralized**: Distributed processing
- ✅ **Cost-effective**: Cheaper than mainframes
- ✅ **User-friendly**: Rich desktop interfaces (GUI)
- ✅ **Performance**: Client-side processing reduces server load
- ✅ **Flexibility**: Different clients can connect

#### Disadvantages
- ❌ **Maintenance overhead**: Need to update all clients
- ❌ **Scalability issues**: Each client connects directly to DB
- ❌ **Security concerns**: Direct database access from clients
- ❌ **Network dependency**: Requires stable network
- ❌ **Difficult deployment**: Install/update software on each client
- ❌ **Limited users**: Database connections limited

#### Example
```sql
-- Client Application Code (Desktop App)
// User clicks "Get Students" button
Button_Click() {
    // Direct database connection from client
    Connection conn = DriverManager.getConnection(
        "jdbc:mysql://dbserver:3306/university", 
        "username", 
        "password"
    );
    
    // Execute query
    Statement stmt = conn.createStatement();
    ResultSet rs = stmt.executeQuery("SELECT * FROM Students");
    
    // Display in UI
    while (rs.next()) {
        displayStudent(rs.getString("Name"), rs.getDouble("GPA"));
    }
}
```

#### Real-World Examples
- Microsoft Access applications
- Legacy desktop applications (VB, Delphi)
- Early client-server applications
- Some enterprise desktop software

---

### 3. Three-Tier Architecture

#### Structure
```
┌──────────────────┐      ┌──────────────────┐      ┌──────────────┐
│  PRESENTATION    │      │   APPLICATION    │      │     DATA     │
│      TIER        │      │      TIER        │      │     TIER     │
│  (Client/UI)     │      │  (Business Logic)│      │   (DBMS)     │
├──────────────────┤      ├──────────────────┤      ├──────────────┤
│  Web Browser     │ HTTP │  Web Server      │ SQL  │  Database    │
│  Mobile App      │ ←――→ │  App Server      │ ←――→ │  Server      │
│  Desktop App     │      │  API Layer       │      │  (MySQL,     │
│  (Thin Client)   │      │  (Java, .NET,    │      │   Oracle,    │
│                  │      │   Node.js)       │      │   etc.)      │
└──────────────────┘      └──────────────────┘      └──────────────┘
  Tier 1                    Tier 2                    Tier 3
```

#### Characteristics
- **Tier 1 - Presentation**: User interface (UI/UX)
- **Tier 2 - Application**: Business logic and processing
- **Tier 3 - Data**: Database management and storage
- **Clients don't connect directly to database**
- Communication through application server (middleware)

#### Detailed Layer Description

**Tier 1: Presentation Layer (Client Side)**
- **Purpose**: User interaction
- **Components**: HTML, CSS, JavaScript, Mobile UI
- **Responsibilities**:
  - Display data to users
  - Capture user input
  - Send requests to application tier
  - Render responses
- **Examples**: Web browsers, mobile apps, desktop clients

**Tier 2: Application Layer (Middle Tier)**
- **Purpose**: Business logic and processing
- **Components**: Web servers, application servers, APIs
- **Responsibilities**:
  - Process business rules
  - Validate data
  - Authentication and authorization
  - Coordinate between presentation and data tiers
  - Execute transactions
- **Technologies**: 
  - Java (Spring Boot, J2EE)
  - .NET (ASP.NET, C#)
  - Node.js (Express)
  - Python (Django, Flask)
  - PHP (Laravel)
  - Ruby on Rails

**Tier 3: Data Layer (Database Side)**
- **Purpose**: Data storage and management
- **Components**: DBMS, storage systems
- **Responsibilities**:
  - Store and retrieve data
  - Execute SQL queries
  - Enforce data integrity
  - Manage transactions
  - Handle concurrent access
- **Examples**: MySQL, PostgreSQL, Oracle, SQL Server

#### Advantages
- ✅ **Scalability**: Each tier can scale independently
- ✅ **Security**: Database not directly accessible from clients
- ✅ **Maintainability**: Changes in one tier don't affect others
- ✅ **Reusability**: Business logic can be reused by multiple clients
- ✅ **Flexibility**: Easy to swap components (change database, UI, etc.)
- ✅ **Load balancing**: Distribute load across multiple servers
- ✅ **Easier updates**: Update application server without touching clients

#### Disadvantages
- ❌ **Complexity**: More components to manage
- ❌ **Network latency**: Multiple network hops
- ❌ **Higher cost**: More servers required
- ❌ **Debugging difficulty**: Issues can be in any tier

#### Example Flow

**Scenario: Student Registration System**

```
User Action: Register for a course

Step 1: Presentation Tier (Web Browser)
    ↓
    User fills form: StudentID=101, CourseID=CS101
    Clicks "Register" button
    
Step 2: HTTP Request to Application Tier
    ↓
    POST /api/register
    Body: {"studentId": 101, "courseId": "CS101"}
    
Step 3: Application Tier (Node.js Server)
    ↓
    // Receive request
    app.post('/api/register', (req, res) => {
        // Business logic
        const {studentId, courseId} = req.body;
        
        // Validate
        if (!studentId || !courseId) {
            return res.status(400).json({error: "Invalid input"});
        }
        
        // Check if course is full
        const isCourseFull = checkCourseCapacity(courseId);
        if (isCourseFull) {
            return res.status(400).json({error: "Course full"});
        }
        
        // Call Data Tier
        const result = database.query(
            "INSERT INTO Enrollments VALUES (?, ?)",
            [studentId, courseId]
        );
        
        res.json({success: true, message: "Registered successfully"});
    });
    
Step 4: Data Tier (MySQL Database)
    ↓
    Execute: INSERT INTO Enrollments (StudentID, CourseID, EnrollDate) 
             VALUES (101, 'CS101', NOW());
    
Step 5: Response back through tiers
    ↓
    Database → Application Server → Client Browser
    Display: "Registration Successful!"
```

#### Real-World Examples
- **E-commerce websites** (Amazon, eBay)
- **Banking applications**
- **Social media platforms** (Facebook, Twitter)
- **Enterprise applications** (CRM, ERP)
- **Most modern web applications**

---

### 4. N-Tier Architecture (Multi-Tier)

#### Structure
```
┌────────────┐   ┌────────────┐   ┌────────────┐   ┌────────────┐   ┌──────────┐
│Presentation│   │   API      │   │  Business  │   │    Data    │   │ Database │
│   Layer    │←→│  Gateway   │←→│   Layer    │←→│   Access   │←→│  Server  │
│ (Client)   │   │ (REST API) │   │ (Services) │   │   Layer    │   │ (DBMS)   │
└────────────┘   └────────────┘   └────────────┘   └────────────┘   └──────────┘
    Tier 1          Tier 2           Tier 3           Tier 4         Tier 5

Additional layers: Cache, Message Queue, Load Balancer, CDN, etc.
```

#### Characteristics
- Extension of three-tier architecture
- **More than 3 tiers/layers**
- Each layer has specific responsibility
- Highly modular and distributed

#### Common Layers
1. **Presentation Layer**: UI (Web/Mobile/Desktop)
2. **API Gateway**: Routes requests, authentication
3. **Service Layer**: Business logic (microservices)
4. **Data Access Layer**: ORM, data operations
5. **Database Layer**: Data storage
6. **Cache Layer**: Redis, Memcached (optional)
7. **Message Queue**: RabbitMQ, Kafka (optional)
8. **File Storage**: AWS S3, Azure Blob (optional)

#### Advantages
- ✅ **Highly scalable**: Each component scales independently
- ✅ **Microservices ready**: Easy to implement microservices
- ✅ **Fault isolation**: Failure in one layer doesn't crash system
- ✅ **Technology diversity**: Different tech for different layers
- ✅ **Load distribution**: Distribute work across many servers

#### Disadvantages
- ❌ **Very complex**: Many moving parts
- ❌ **High infrastructure cost**: Many servers needed
- ❌ **Network overhead**: Multiple network calls
- ❌ **Difficult debugging**: Hard to trace issues
- ❌ **Requires expertise**: Need skilled DevOps team

#### Example: E-Commerce Application
```
User (Browser)
    ↓
Load Balancer
    ↓
API Gateway (Authentication, Rate Limiting)
    ↓
├─→ Product Service (Get products)
├─→ Cart Service (Manage cart)
├─→ Order Service (Place order)
├─→ Payment Service (Process payment)
├─→ Notification Service (Send email/SMS)
    ↓
Data Access Layer (ORM - Hibernate, Sequelize)
    ↓
├─→ Product Database (MongoDB)
├─→ User Database (PostgreSQL)
├─→ Order Database (MySQL)
├─→ Cache (Redis)
└─→ Message Queue (RabbitMQ)
```

---

### 5. Cloud-Based Architecture

#### Structure
```
┌─────────────────────────────────────────────────────────────┐
│                    CLOUD PLATFORM (AWS/Azure/GCP)           │
├─────────────────────────────────────────────────────────────┤
│  Load Balancer  │  Auto Scaling  │  CDN  │  API Gateway    │
├─────────────────────────────────────────────────────────────┤
│  Application Servers (Containerized - Docker/Kubernetes)    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │ Service 1│  │ Service 2│  │ Service 3│  │ Service 4│   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
├─────────────────────────────────────────────────────────────┤
│  Managed Database Services                                   │
│  ┌────────────┐  ┌──────────┐  ┌─────────┐  ┌──────────┐  │
│  │  RDS/Aurora│  │ DynamoDB │  │  Redis  │  │   S3     │  │
│  │  (MySQL)   │  │ (NoSQL)  │  │ (Cache) │  │ (Files)  │  │
│  └────────────┘  └──────────┘  └─────────┘  └──────────┘  │
└─────────────────────────────────────────────────────────────┘
```

#### Characteristics
- **Infrastructure as a Service (IaaS)**
- **Platform as a Service (PaaS)**
- **Software as a Service (SaaS)**
- **Serverless computing** (AWS Lambda, Azure Functions)
- **Managed database services** (AWS RDS, Azure SQL)
- **Auto-scaling** and **high availability**

#### Cloud Database Options

**AWS (Amazon Web Services):**
- RDS (Relational Database Service) - MySQL, PostgreSQL, Oracle
- Aurora - High-performance MySQL/PostgreSQL
- DynamoDB - NoSQL database
- Redshift - Data warehouse

**Azure (Microsoft):**
- Azure SQL Database
- Cosmos DB - Multi-model NoSQL
- Azure Database for MySQL/PostgreSQL

**GCP (Google Cloud Platform):**
- Cloud SQL - MySQL, PostgreSQL
- Cloud Spanner - Globally distributed
- Firestore - NoSQL

#### Advantages
- ✅ **Scalability**: Auto-scale based on demand
- ✅ **High availability**: Built-in redundancy
- ✅ **Pay-as-you-go**: Only pay for what you use
- ✅ **Managed services**: Less maintenance overhead
- ✅ **Global reach**: Deploy in multiple regions
- ✅ **Disaster recovery**: Automated backups

#### Disadvantages
- ❌ **Vendor lock-in**: Hard to switch providers
- ❌ **Costs can escalate**: Usage-based pricing
- ❌ **Less control**: Managed services limit customization
- ❌ **Security concerns**: Data stored off-premises
- ❌ **Internet dependency**: Requires reliable connection

---

### Comparison of Architectures

| Architecture | Scalability | Maintenance | Cost | Complexity | Best For |
|--------------|-------------|-------------|------|------------|----------|
| **Centralized** | ⭐ Poor | ⭐⭐⭐⭐⭐ Easy | ⭐⭐⭐⭐⭐ High | ⭐ Simple | Legacy systems |
| **Two-Tier** | ⭐⭐ Limited | ⭐⭐ Difficult | ⭐⭐⭐ Moderate | ⭐⭐ Simple | Small apps |
| **Three-Tier** | ⭐⭐⭐⭐ Good | ⭐⭐⭐ Moderate | ⭐⭐⭐ Moderate | ⭐⭐⭐ Moderate | Most web apps |
| **N-Tier** | ⭐⭐⭐⭐⭐ Excellent | ⭐⭐ Complex | ⭐⭐ High | ⭐⭐⭐⭐⭐ Complex | Enterprise |
| **Cloud** | ⭐⭐⭐⭐⭐ Excellent | ⭐⭐⭐⭐ Easy | ⭐⭐⭐⭐ Variable | ⭐⭐⭐ Moderate | Modern apps |

---

### Modern Architecture Patterns

#### 1. Microservices Architecture
```
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│  User    │  │  Product │  │   Cart   │  │  Order   │
│ Service  │  │ Service  │  │ Service  │  │ Service  │
└────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘
     │             │              │              │
     └─────────────┴──────────────┴──────────────┘
                          │
                   API Gateway
                          │
                   Client Apps
```

- Each service has its own database
- Independent deployment
- Loose coupling

#### 2. Serverless Architecture
```
Client → API Gateway → Lambda Functions → Managed Databases
                                       → S3 Storage
                                       → DynamoDB
```

- No server management
- Event-driven
- Auto-scaling
- Pay-per-execution

---

### Choosing the Right Architecture

**Choose Centralized when:**
- ❌ Rarely used today (legacy only)

**Choose Two-Tier when:**
- Small internal applications
- Limited users (< 50)
- Desktop applications
- Tight budget

**Choose Three-Tier when:**
- Web applications
- Moderate scale (100-10,000 users)
- Need good security
- Standard enterprise apps

**Choose N-Tier when:**
- Large-scale applications (10,000+ users)
- Complex business logic
- Microservices needed
- High availability required

**Choose Cloud when:**
- Need rapid scaling
- Global user base
- Want managed services
- Startup with limited DevOps

---

### Real-World Example: Online Banking System

**Three-Tier Implementation:**

```
┌─────────────────────────────────────────────────────┐
│ Tier 1: Presentation (Web Browser / Mobile App)    │
│  - Login page                                       │
│  - Account dashboard                                │
│  - Transfer money form                              │
└────────────────────┬────────────────────────────────┘
                     │ HTTPS
┌────────────────────▼────────────────────────────────┐
│ Tier 2: Application Server (Java/Spring Boot)      │
│  - Authentication service                           │
│  - Account service (get balance)                    │
│  - Transaction service (transfer money)             │
│  - Business rules (daily limit check)               │
│  - Logging and audit                                │
└────────────────────┬────────────────────────────────┘
                     │ JDBC/SQL
┌────────────────────▼────────────────────────────────┐
│ Tier 3: Database Server (Oracle/PostgreSQL)        │
│  - Accounts table                                   │
│  - Transactions table                               │
│  - Users table                                      │
│  - Audit logs                                       │
└─────────────────────────────────────────────────────┘
```

**Transaction Flow:**
1. User logs in → Presentation sends credentials to App tier
2. App tier validates → Queries User table in DB tier
3. User transfers $500 → App tier checks balance and limits
4. App tier executes transaction → Updates both accounts in DB
5. DB commits transaction → Returns success
6. App tier logs activity → Sends confirmation to Presentation
7. User sees success message

---

### Key Takeaways

1. **Evolution**: Architectures evolved from centralized to distributed
2. **No one-size-fits-all**: Choose based on requirements
3. **Three-tier is standard**: Most common for web applications
4. **Cloud is future**: Increasing adoption of cloud-based architectures
5. **Security**: More tiers = better security (database not directly exposed)
6. **Scalability**: More tiers = better scalability but more complexity

---

## Master-Slave Architecture

### Overview

**Master-Slave Architecture** (also called **Primary-Replica** or **Leader-Follower**) is a database replication model where:
- **One Master (Primary)** database handles all **write operations**
- **Multiple Slave (Replica)** databases handle **read operations**
- Data is **replicated** from master to slaves
- Provides **read scalability** and **fault tolerance**

```
                    [MASTER/PRIMARY]
                   (Handles ALL Writes)
                          ↓
            Replication (Binary Log/WAL)
                          ↓
        ┌─────────────────┼─────────────────┐
        ↓                 ↓                 ↓
    [SLAVE 1]         [SLAVE 2]         [SLAVE 3]
   (Read Only)       (Read Only)       (Read Only)
        ↓                 ↓                 ↓
    Read Queries      Read Queries      Read Queries
```

**Key Concept:**
> "Write to Master, Read from Slaves"

---

## Core Components

### 1. Master (Primary) Server

**Responsibilities:**
- ✍️ **Accept ALL write operations** (INSERT, UPDATE, DELETE)
- 📖 **Accept read operations** (though usually redirected to slaves)
- 📝 **Maintain binary log/WAL** (Write-Ahead Log) of all changes
- 📤 **Send changes to slaves** for replication
- 🔐 **Enforce data integrity** and constraints
- ⚡ **Execute transactions** with ACID guarantees

**Characteristics:**
- **Single point of write**: Only one master at a time
- **Source of truth**: Contains the authoritative data
- **High availability**: Critical for system operation
- **Performance bottleneck**: All writes go through here

---

### 2. Slave (Replica) Server

**Responsibilities:**
- 📖 **Handle read operations** to distribute load
- 📥 **Receive changes from master** via replication
- 🔄 **Apply changes** to maintain data consistency
- 📊 **Serve analytics queries** without affecting master
- 💾 **Backup source** for disaster recovery

**Characteristics:**
- **Read-only**: Cannot accept direct writes (usually)
- **Eventually consistent**: May lag slightly behind master
- **Scalable**: Can add more slaves as needed
- **Geographic distribution**: Can be in different locations

---

## How Master-Slave Replication Works

### Replication Process

```
Step 1: Client → Master
        ↓
    Write Operation (INSERT/UPDATE/DELETE)
        ↓
Step 2: Master processes write
        ↓
    Updates its database
        ↓
Step 3: Master logs change
        ↓
    Binary Log / Write-Ahead Log (WAL)
        ↓
Step 4: Master sends to Slaves
        ↓
    Replication Stream
        ↓
Step 5: Slaves receive and apply
        ↓
    Update their local copies
        ↓
Step 6: Slaves acknowledge (optional)
```

### Detailed Flow

**1. Write Operation**
```sql
-- Client sends to Master
INSERT INTO users (name, email) VALUES ('Alice', 'alice@example.com');
```

**2. Master Processing**
- Master validates the query
- Checks constraints and permissions
- Executes the transaction
- Commits to its database
- **Records in binary log**: `users table: INSERT id=1001, name='Alice', email='alice@example.com'`

**3. Replication to Slaves**
- Master's replication thread sends binary log entries
- Slaves' I/O threads receive the log entries
- Slaves' SQL threads apply the changes

**4. Read Operations**
```sql
-- Client can read from any slave
SELECT * FROM users WHERE name = 'Alice';
-- Executed on Slave 1, Slave 2, or Slave 3
```

---

## Types of Master-Slave Replication

### 1. Synchronous Replication

**How It Works:**
- Master **waits** for slave(s) to confirm before acknowledging write
- Guarantees slave has the data before master commits

```
Client → Master
          ↓
      Write Data
          ↓
   Send to Slaves ───→ Slaves
          ↓                ↓
   Wait for ACK ←─────── Acknowledge
          ↓
   Commit & Return Success to Client
```

#### Characteristics

✅ **Advantages:**
- **Strong consistency**: Slaves always have latest data
- **No data loss**: Data guaranteed on multiple servers
- **Immediate consistency**: No replication lag

❌ **Disadvantages:**
- **Slower writes**: Must wait for network round-trip
- **Higher latency**: Affected by slowest slave
- **Reduced availability**: Write fails if slave down

#### Use Cases
- Banking and financial systems
- Critical data that cannot be lost
- When consistency > performance

#### Configuration Example (MySQL)

```sql
-- On Master
INSTALL PLUGIN rpl_semi_sync_master SONAME 'semisync_master.so';
SET GLOBAL rpl_semi_sync_master_enabled = 1;
SET GLOBAL rpl_semi_sync_master_timeout = 10000; -- 10 seconds

-- On Slave
INSTALL PLUGIN rpl_semi_sync_slave SONAME 'semisync_slave.so';
SET GLOBAL rpl_semi_sync_slave_enabled = 1;
STOP SLAVE IO_THREAD;
START SLAVE IO_THREAD;

-- Check status
SHOW STATUS LIKE 'Rpl_semi_sync%';
```

---

### 2. Asynchronous Replication

**How It Works:**
- Master **does NOT wait** for slaves
- Commits transaction immediately
- Sends to slaves in background

```
Client → Master
          ↓
      Write Data
          ↓
      Commit (FAST!)
          ↓
   Return Success to Client
          ↓
   (Later) Send to Slaves ───→ Slaves
                                   ↓
                            Apply changes
```

#### Characteristics

✅ **Advantages:**
- **Fast writes**: No waiting for slaves
- **Low latency**: Master not blocked
- **High performance**: Best throughput
- **Availability**: Master continues even if all slaves down

❌ **Disadvantages:**
- **Replication lag**: Slaves may be seconds/minutes behind
- **Data loss risk**: If master crashes before replicating
- **Eventual consistency**: Slaves eventually catch up
- **Stale reads**: May read outdated data from slaves

#### Use Cases
- Read-heavy applications (blogs, news sites)
- Non-critical data
- Analytics and reporting (ok if slightly delayed)
- High-performance requirements

#### Configuration Example (MySQL)

```sql
-- Master configuration (my.cnf)
[mysqld]
server-id = 1
log_bin = /var/log/mysql/mysql-bin.log
binlog_format = ROW

-- This is DEFAULT mode - asynchronous
-- No special plugins needed

-- Slave configuration
[mysqld]
server-id = 2
relay_log = /var/log/mysql/mysql-relay-bin
read_only = 1
```

---

### 3. Semi-Synchronous Replication

**How It Works:**
- **Hybrid** between synchronous and asynchronous
- Master waits for **at least ONE slave** to acknowledge
- Falls back to async if no slaves respond in time

```
Client → Master
          ↓
      Write Data
          ↓
   Send to Slaves ───→ Slave 1 (Confirms ✓)
          ↓            Slave 2 (Busy...)
   Wait for 1 ACK ←── Slave 3 (Down ✗)
          ↓
   Commit & Return Success
```

#### Characteristics

✅ **Advantages:**
- **Balanced**: Good compromise between sync and async
- **Reduced data loss**: At least one slave has data
- **Better performance**: Don't wait for all slaves
- **Graceful degradation**: Falls back to async

❌ **Disadvantages:**
- **Some replication lag**: Other slaves may lag
- **Slight performance impact**: Waits for one slave
- **Still some risk**: If master and one slave both fail

#### Use Cases
- Most production systems
- When you need reasonable durability without big performance hit
- E-commerce, social media platforms

#### Configuration Example (MySQL)

```sql
-- Install plugin on master
INSTALL PLUGIN rpl_semi_sync_master SONAME 'semisync_master.so';

SET GLOBAL rpl_semi_sync_master_enabled = 1;
SET GLOBAL rpl_semi_sync_master_timeout = 1000; -- 1 second timeout

-- After timeout, falls back to async
-- No write failures, just reduced guarantee
```

---

## Setting Up Master-Slave Replication

### MySQL Master-Slave Setup

#### Step 1: Configure Master

**Edit MySQL config (my.cnf or my.ini):**
```ini
[mysqld]
# Unique server ID
server-id = 1

# Enable binary logging
log_bin = /var/log/mysql/mysql-bin.log
binlog_format = ROW

# Optional: Databases to replicate
binlog_do_db = production_db
# binlog_ignore_db = test_db

# Optional: Expire old binlogs after 7 days
expire_logs_days = 7
max_binlog_size = 100M
```

**Restart MySQL:**
```bash
sudo systemctl restart mysql
```

**Create replication user:**
```sql
-- Create user for replication
CREATE USER 'replicator'@'%' IDENTIFIED BY 'StrongPassword123!';

-- Grant replication privileges
GRANT REPLICATION SLAVE ON *.* TO 'replicator'@'%';

-- Apply changes
FLUSH PRIVILEGES;
```

**Get master status:**
```sql
-- Lock tables (optional, for consistent snapshot)
FLUSH TABLES WITH READ LOCK;

-- Note these values - you'll need them for slave!
SHOW MASTER STATUS;

-- Output:
-- +------------------+----------+--------------+------------------+
-- | File             | Position | Binlog_Do_DB | Binlog_Ignore_DB |
-- +------------------+----------+--------------+------------------+
-- | mysql-bin.000003 |      154 | production_db|                  |
-- +------------------+----------+--------------+------------------+

-- Unlock tables after slave setup
UNLOCK TABLES;
```

---

#### Step 2: Configure Slave

**Edit MySQL config (my.cnf or my.ini):**
```ini
[mysqld]
# Unique server ID (different from master!)
server-id = 2

# Relay log for replication
relay_log = /var/log/mysql/mysql-relay-bin
relay_log_index = /var/log/mysql/mysql-relay-bin.index

# Read-only mode (prevents accidental writes)
read_only = 1

# Skip certain errors (optional, use carefully!)
# slave_skip_errors = 1062,1053

# Optional: Replicate specific databases
# replicate_do_db = production_db
# replicate_ignore_db = test_db
```

**Restart MySQL:**
```bash
sudo systemctl restart mysql
```

**Copy data from master** (if master has existing data):
```bash
# Option 1: Using mysqldump
mysqldump -h master_host -u root -p --all-databases --master-data > master_dump.sql
mysql -u root -p < master_dump.sql

# Option 2: Using Percona XtraBackup
xtrabackup --backup --target-dir=/backup --user=root --password=xxx
xtrabackup --prepare --target-dir=/backup
xtrabackup --copy-back --target-dir=/backup
```

**Configure slave to connect to master:**
```sql
-- Connect to master
CHANGE MASTER TO
    MASTER_HOST = '192.168.1.100',          -- Master IP
    MASTER_PORT = 3306,
    MASTER_USER = 'replicator',
    MASTER_PASSWORD = 'StrongPassword123!',
    MASTER_LOG_FILE = 'mysql-bin.000003',   -- From SHOW MASTER STATUS
    MASTER_LOG_POS = 154;                   -- From SHOW MASTER STATUS

-- Start replication
START SLAVE;

-- Check replication status
SHOW SLAVE STATUS\G

-- Key fields to verify:
-- Slave_IO_Running: Yes
-- Slave_SQL_Running: Yes
-- Seconds_Behind_Master: 0
-- Last_Error: (should be empty)
```

---

### PostgreSQL Master-Slave Setup

#### Step 1: Configure Master (Primary)

**Edit postgresql.conf:**
```ini
# Enable WAL archiving
wal_level = replica
max_wal_senders = 3                 # Max number of slaves
wal_keep_size = 64                  # Keep 64MB of WAL files

# Archive mode (optional, for point-in-time recovery)
archive_mode = on
archive_command = 'cp %p /var/lib/pgsql/archive/%f'

# Hot standby (allows read queries on slave)
hot_standby = on
```

**Edit pg_hba.conf** (allow replication connections):
```ini
# TYPE  DATABASE        USER            ADDRESS                 METHOD
host    replication     replicator      192.168.1.0/24          md5
```

**Create replication user:**
```sql
-- Create replication user
CREATE ROLE replicator WITH REPLICATION LOGIN PASSWORD 'StrongPassword123!';
```

**Restart PostgreSQL:**
```bash
sudo systemctl restart postgresql
```

---

#### Step 2: Configure Slave (Standby)

**Stop PostgreSQL on slave:**
```bash
sudo systemctl stop postgresql
```

**Remove existing data directory:**
```bash
sudo rm -rf /var/lib/postgresql/14/main/*
```

**Copy data from master using pg_basebackup:**
```bash
pg_basebackup \
    -h 192.168.1.100 \              # Master IP
    -D /var/lib/postgresql/14/main \  # Data directory
    -U replicator \                  # Replication user
    -P \                            # Show progress
    -v \                            # Verbose
    -R \                            # Create recovery.conf (auto)
    -X stream \                     # Stream WAL
    -C \                            # Create replication slot
    -S slave1                       # Slot name

# Enter password when prompted
```

**Edit postgresql.conf on slave:**
```ini
# Mark as hot standby
hot_standby = on

# Optional: Read-only queries allowed on standby
```

**Start PostgreSQL on slave:**
```bash
sudo systemctl start postgresql
```

**Verify replication:**
```sql
-- On Master: Check replication status
SELECT * FROM pg_stat_replication;

-- Output:
-- application_name | client_addr | state     | sync_state | replay_lag
-- slave1          | 192.168.1.2 | streaming | async      | 00:00:00

-- On Slave: Check if in recovery mode
SELECT pg_is_in_recovery();
-- Returns: t (true, meaning it's a slave)
```

---

## Monitoring Master-Slave Replication

### MySQL Monitoring

#### Check Slave Status
```sql
SHOW SLAVE STATUS\G

-- Important fields:
*************************** 1. row ***************************
               Slave_IO_State: Waiting for master to send event
                  Master_Host: 192.168.1.100
                  Master_User: replicator
                  Master_Port: 3306
             Slave_IO_Running: Yes         ← Should be Yes
            Slave_SQL_Running: Yes         ← Should be Yes
              Master_Log_File: mysql-bin.000003
          Read_Master_Log_Pos: 23456
          Seconds_Behind_Master: 0         ← Replication lag (should be low)
                 Last_IO_Error:             ← Should be empty
                Last_SQL_Error:             ← Should be empty
```

#### Monitor Replication Lag
```sql
-- Method 1: Check seconds behind master
SELECT 
    IF(Seconds_Behind_Master IS NULL, 'Not Running', 
       Seconds_Behind_Master) AS replication_lag
FROM (SELECT * FROM information_schema.replica_host_status) AS status;

-- Method 2: Compare binlog positions
SHOW MASTER STATUS;  -- On master
SHOW SLAVE STATUS\G  -- On slave, compare positions
```

#### Monitor Binary Logs
```sql
-- Show binary logs on master
SHOW BINARY LOGS;

-- Show binary log events
SHOW BINLOG EVENTS IN 'mysql-bin.000003' LIMIT 10;

-- Purge old binary logs
PURGE BINARY LOGS TO 'mysql-bin.000003';
-- or
PURGE BINARY LOGS BEFORE '2025-11-01 00:00:00';
```

---

### PostgreSQL Monitoring

#### Check Replication Status
```sql
-- On Primary: Check connected standbys
SELECT 
    client_addr,
    state,
    sync_state,
    replay_lag,
    write_lag,
    flush_lag
FROM pg_stat_replication;

-- Output:
--  client_addr  |   state   | sync_state | replay_lag | write_lag | flush_lag
-- 192.168.1.2  | streaming |   async    | 00:00:00   | 00:00:00  | 00:00:00
```

#### Check Replication Lag
```sql
-- On Primary: Calculate lag in bytes
SELECT 
    client_addr,
    pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS lag_bytes
FROM pg_stat_replication;

-- On Standby: Check if recovering
SELECT pg_is_in_recovery();
SELECT pg_last_wal_receive_lsn(), pg_last_wal_replay_lsn();
```

---

## Load Balancing Reads Across Slaves

### Application-Level Load Balancing

```python
import random
from mysql.connector import connect

class MasterSlavePool:
    def __init__(self):
        self.master = {
            'host': '192.168.1.100',
            'user': 'app_user',
            'password': 'password',
            'database': 'production_db'
        }
        self.slaves = [
            {'host': '192.168.1.101', 'user': 'app_user', 
             'password': 'password', 'database': 'production_db'},
            {'host': '192.168.1.102', 'user': 'app_user', 
             'password': 'password', 'database': 'production_db'},
            {'host': '192.168.1.103', 'user': 'app_user', 
             'password': 'password', 'database': 'production_db'},
        ]
    
    def get_write_connection(self):
        """All writes go to master"""
        return connect(**self.master)
    
    def get_read_connection(self):
        """Reads distributed across slaves (round-robin)"""
        slave = random.choice(self.slaves)
        return connect(**slave)

# Usage
pool = MasterSlavePool()

# Write operation
conn = pool.get_write_connection()
cursor = conn.cursor()
cursor.execute("INSERT INTO users (name) VALUES ('Alice')")
conn.commit()
conn.close()

# Read operation
conn = pool.get_read_connection()
cursor = conn.cursor()
cursor.execute("SELECT * FROM users WHERE name = 'Alice'")
result = cursor.fetchall()
conn.close()
```

---

### Using ProxySQL for Load Balancing

**ProxySQL Configuration:**
```sql
-- Add master and slaves
INSERT INTO mysql_servers (hostgroup_id, hostname, port) 
VALUES 
    (0, '192.168.1.100', 3306),  -- Master (hostgroup 0)
    (1, '192.168.1.101', 3306),  -- Slave 1 (hostgroup 1)
    (1, '192.168.1.102', 3306),  -- Slave 2 (hostgroup 1)
    (1, '192.168.1.103', 3306);  -- Slave 3 (hostgroup 1)

LOAD MYSQL SERVERS TO RUNTIME;
SAVE MYSQL SERVERS TO DISK;

-- Define query routing rules
INSERT INTO mysql_query_rules (rule_id, active, match_pattern, destination_hostgroup, apply)
VALUES
    (1, 1, '^SELECT.*FOR UPDATE', 0, 1),  -- SELECT FOR UPDATE → Master
    (2, 1, '^SELECT', 1, 1),              -- SELECT → Slaves
    (3, 1, '^INSERT|^UPDATE|^DELETE', 0, 1);  -- Writes → Master

LOAD MYSQL QUERY RULES TO RUNTIME;
SAVE MYSQL QUERY RULES TO DISK;

-- Application connects to ProxySQL (not directly to MySQL)
-- ProxySQL automatically routes queries
```

---

### Using HAProxy for Load Balancing

**HAProxy Configuration (haproxy.cfg):**
```bash
global
    log 127.0.0.1 local0
    maxconn 4096

defaults
    mode tcp
    log global
    option tcplog
    timeout connect 10s
    timeout client 30s
    timeout server 30s

# Master (writes)
listen mysql_master
    bind *:3306
    mode tcp
    balance roundrobin
    option mysql-check user haproxy_check
    server master1 192.168.1.100:3306 check

# Slaves (reads)
listen mysql_slaves
    bind *:3307
    mode tcp
    balance roundrobin
    option mysql-check user haproxy_check
    server slave1 192.168.1.101:3306 check
    server slave2 192.168.1.102:3306 check
    server slave3 192.168.1.103:3306 check

# Application connects to:
# - localhost:3306 for writes (master)
# - localhost:3307 for reads (slaves)
```

---

## Failover and High Availability

### Automatic Failover Tools

#### 1. MySQL with Orchestrator

**Orchestrator** automatically detects master failure and promotes a slave.

```bash
# Install Orchestrator
wget https://github.com/openark/orchestrator/releases/download/v3.2.6/orchestrator-3.2.6-1.x86_64.rpm
rpm -i orchestrator-3.2.6-1.x86_64.rpm

# Configure orchestrator.conf.json
{
  "MySQLTopologyUser": "orchestrator",
  "MySQLTopologyPassword": "password",
  "MySQLOrchestratorHost": "localhost",
  "MySQLOrchestratorPort": 3306,
  "MySQLOrchestratorDatabase": "orchestrator",
  "AutoFailover": true,
  "FailureDetectionPeriodBlockMinutes": 60
}

# Start Orchestrator
orchestrator http

# Access web UI: http://localhost:3000
```

**Failover Process:**
1. Orchestrator detects master failure (no heartbeat)
2. Identifies best slave to promote (most up-to-date)
3. Promotes slave to new master
4. Reconfigures other slaves to replicate from new master
5. Updates application connection (via VIP or DNS)

---

#### 2. PostgreSQL with Patroni

**Patroni** provides automatic failover for PostgreSQL using etcd/Consul.

```yaml
# patroni.yml
scope: postgres_cluster
name: node1

restapi:
  listen: 0.0.0.0:8008
  connect_address: 192.168.1.101:8008

etcd:
  hosts: 192.168.1.100:2379

bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576
    
postgresql:
  listen: 0.0.0.0:5432
  connect_address: 192.168.1.101:5432
  data_dir: /var/lib/postgresql/14/main
  pgpass: /tmp/pgpass
  authentication:
    replication:
      username: replicator
      password: password
    superuser:
      username: postgres
      password: password
  parameters:
    max_connections: 100
    shared_buffers: 256MB
```

**Start Patroni:**
```bash
patroni /etc/patroni.yml
```

**Check cluster status:**
```bash
patronictl -c /etc/patroni.yml list

# + Cluster: postgres_cluster (123456789) -----+----+-----------+
# | Member | Host         | Role    | State     | TL | Lag in MB |
# +--------+--------------+---------+-----------+----+-----------+
# | node1  | 192.168.1.101| Leader  | running   | 1  |           |
# | node2  | 192.168.1.102| Replica | streaming | 1  | 0         |
# | node3  | 192.168.1.103| Replica | streaming | 1  | 0         |
# +--------+--------------+---------+-----------+----+-----------+
```

---

#### 3. Manual Failover Process

If master fails and you don't have automatic failover:

**MySQL Manual Failover:**
```sql
-- On chosen slave to promote:

-- 1. Stop replication
STOP SLAVE;

-- 2. Reset slave status
RESET SLAVE ALL;

-- 3. Disable read-only mode
SET GLOBAL read_only = 0;

-- 4. Enable binary logging (if not already)
-- Edit my.cnf and restart

-- 5. On other slaves, point to new master
CHANGE MASTER TO
    MASTER_HOST = '192.168.1.101',  -- New master IP
    MASTER_USER = 'replicator',
    MASTER_PASSWORD = 'password',
    MASTER_AUTO_POSITION = 1;  -- Use GTID if enabled

START SLAVE;
```

**PostgreSQL Manual Failover:**
```bash
# On standby to promote:

# 1. Promote standby to primary
pg_ctl promote -D /var/lib/postgresql/14/main

# 2. Or trigger file method
touch /tmp/postgresql.trigger.5432

# 3. Verify it's now primary
psql -c "SELECT pg_is_in_recovery();"  -- Should return 'f' (false)

# 4. Reconfigure other standbys to follow new primary
# Edit recovery.conf or standby.signal
primary_conninfo = 'host=192.168.1.101 port=5432 user=replicator password=xxx'
```

---

## Common Issues and Troubleshooting

### Issue 1: Replication Lag

**Symptoms:**
```sql
-- On slave
SHOW SLAVE STATUS\G
-- Seconds_Behind_Master: 3600  (1 hour lag!)
```

**Causes:**
- Slow queries on slave
- Network bandwidth limitations
- Slave hardware insufficient
- Large transactions on master

**Solutions:**

```sql
-- 1. Enable parallel replication (MySQL 5.7+)
STOP SLAVE;
SET GLOBAL slave_parallel_type = 'LOGICAL_CLOCK';
SET GLOBAL slave_parallel_workers = 4;
START SLAVE;

-- 2. Optimize slow queries on slave
SET GLOBAL slow_query_log = 1;
SET GLOBAL long_query_time = 1;
-- Check slow_query_log file

-- 3. Increase slave resources (CPU, RAM, disk I/O)

-- 4. Check network
ping master_ip
iperf3 -c master_ip  # Test bandwidth
```

---

### Issue 2: Replication Stopped

**Symptoms:**
```sql
SHOW SLAVE STATUS\G
-- Slave_IO_Running: No
-- Slave_SQL_Running: No
-- Last_Error: Error 'Duplicate entry' on query
```

**Causes:**
- Duplicate key errors
- Missing rows (deleted on slave but updated on master)
- Network issues
- Binary log corruption

**Solutions:**

```sql
-- Solution 1: Skip one error (use carefully!)
STOP SLAVE;
SET GLOBAL sql_slave_skip_counter = 1;
START SLAVE;

-- Solution 2: Skip specific error types
SET GLOBAL slave_skip_errors = 1062,1053;  -- Duplicate key, server shutdown

-- Solution 3: Rebuild slave from scratch
STOP SLAVE;
RESET SLAVE ALL;
-- Take fresh backup from master and restore
-- Reconfigure replication

-- Solution 4: Use GTID for automatic error recovery
-- Enable GTID on master and slaves
SET GLOBAL gtid_mode = ON;
```

---

### Issue 3: Master Crash During Write

**Problem:**
- Master crashes mid-transaction
- Some slaves have partial data
- Need to determine which slave is most up-to-date

**Solution:**

```sql
-- Check which slave has most recent data
-- On each slave:
SHOW SLAVE STATUS\G

-- Compare:
-- Master_Log_File: mysql-bin.000005
-- Read_Master_Log_Pos: 45678

-- Slave with highest position is most current
-- Promote that slave to new master
```

---

### Issue 4: Split-Brain Scenario

**Problem:**
- Network partition separates master and slaves
- Some slaves think master is down
- Multiple masters may emerge

**Prevention:**

```sql
-- Use automatic failover tools (Orchestrator, Patroni)
-- They use quorum/consensus to prevent split-brain

-- Use fencing/STONITH
-- "Shoot The Other Node In The Head"
-- Ensure old master cannot accept writes
```

---

## Performance Optimization

### 1. Binary Log Optimization

```sql
-- Use ROW format for deterministic replication
SET GLOBAL binlog_format = 'ROW';

-- Compress binary logs (MySQL 8.0.20+)
SET GLOBAL binlog_transaction_compression = ON;

-- Group commits for better throughput
SET GLOBAL binlog_group_commit_sync_delay = 1000;  -- 1ms
SET GLOBAL binlog_group_commit_sync_no_delay_count = 10;
```

### 2. Slave Configuration

```sql
-- Parallel replication
SET GLOBAL slave_parallel_type = 'LOGICAL_CLOCK';
SET GLOBAL slave_parallel_workers = 4;

-- Relay log optimization
SET GLOBAL sync_relay_log = 10000;  -- Sync every 10000 events

-- Binary log caching
SET GLOBAL binlog_cache_size = 1M;
```

### 3. Network Optimization

```bash
# Use compression for replication (if bandwidth limited)
-- On slave:
CHANGE MASTER TO MASTER_COMPRESS = 1;

# Use dedicated network interface for replication
# Configure in my.cnf:
[mysqld]
bind-address = 192.168.2.100  # Replication network
```

---

## Best Practices

### 1. Design Best Practices

✅ **Use GTID** (Global Transaction Identifiers)
- Simplifies failover
- No need to track binary log position
- Automatic gap detection

```sql
-- Enable GTID
[mysqld]
gtid_mode = ON
enforce_gtid_consistency = ON
log_slave_updates = ON
```

✅ **Monitor Replication Lag**
- Alert if lag > threshold (e.g., 30 seconds)
- Use monitoring tools (Prometheus, Grafana)

✅ **Regular Backups**
- Don't rely solely on replication
- Take backups from slaves (don't affect master)

✅ **Test Failover Regularly**
- Practice failover procedures
- Measure RTO (Recovery Time Objective)
- Ensure team knows the process

---

### 2. Security Best Practices

✅ **Secure Replication User**
```sql
-- Minimal privileges
GRANT REPLICATION SLAVE ON *.* TO 'replicator'@'slave_ip';

-- Use strong password
-- Use SSL for replication
CHANGE MASTER TO
    MASTER_SSL = 1,
    MASTER_SSL_CA = '/path/to/ca.pem',
    MASTER_SSL_CERT = '/path/to/client-cert.pem',
    MASTER_SSL_KEY = '/path/to/client-key.pem';
```

✅ **Encrypt Binary Logs**
```sql
-- MySQL 8.0.14+
ALTER INSTANCE ROTATE BINLOG MASTER KEY;
```

✅ **Firewall Rules**
```bash
# Only allow slaves to connect to master port 3306
iptables -A INPUT -p tcp -s slave_ip --dport 3306 -j ACCEPT
iptables -A INPUT -p tcp --dport 3306 -j DROP
```

---

### 3. Operational Best Practices

✅ **Read-Only Slaves**
```sql
SET GLOBAL read_only = 1;
SET GLOBAL super_read_only = 1;  -- Even prevents superuser writes
```

✅ **Consistent Backups**
```bash
# Take backup from slave without stopping replication
mysqldump --single-transaction --master-data=2 \
          --host=slave_ip --all-databases > backup.sql

# Or use Percona XtraBackup
xtrabackup --backup --slave-info --safe-slave-backup
```

✅ **Capacity Planning**
```
Number of slaves = (Peak read load / Slave capacity) + 1

Example:
- Peak read QPS: 10,000
- Each slave handles: 3,000 QPS
- Slaves needed: 10,000 / 3,000 = 3.33 → 4 slaves
- Add 1 for redundancy → 5 slaves total
```

---

## Advantages and Disadvantages

### Advantages

✅ **Read Scalability**
- Distribute read load across multiple slaves
- Add more slaves as read traffic grows
- Example: 1 master + 10 slaves = 10x read capacity

✅ **High Availability**
- If master fails, promote a slave
- Slaves can serve stale data during master downtime
- Geographic redundancy

✅ **Backup without Impact**
- Take backups from slave
- No performance impact on master
- Can stop slave temporarily for consistent backup

✅ **Analytics Offloading**
- Run heavy analytics queries on slave
- No impact on production traffic
- Can add dedicated analytics slave

✅ **Disaster Recovery**
- Slaves in different data centers/regions
- Quick recovery from master failure
- Point-in-time recovery from binary logs

✅ **Cost-Effective**
- Scales reads without expensive master upgrade
- Slaves can be lower-spec machines
- Better ROI than vertical scaling

---

### Disadvantages

❌ **Single Point of Failure (Writes)**
- All writes go through master
- Master failure stops all writes
- Need failover mechanism

❌ **Replication Lag**
- Slaves may be behind master (seconds to minutes)
- Users may read stale data
- Not suitable for real-time consistency needs

❌ **Write Scalability Limited**
- Cannot scale writes (only reads)
- Master is bottleneck for writes
- Need sharding for write scalability

❌ **Complexity**
- More servers to manage and monitor
- Replication issues to troubleshoot
- Failover procedures to maintain

❌ **Data Consistency Challenges**
- Eventual consistency (async replication)
- Different slaves may have different data
- Application must handle stale reads

❌ **Maintenance Overhead**
- Monitor replication lag
- Manage binary logs
- Handle slave drift
- Test failover regularly

---

## Use Cases

### When to Use Master-Slave

✅ **Read-Heavy Applications**
- Blogs, news sites (90% reads, 10% writes)
- Social media feeds
- Content management systems
- E-commerce product catalogs

✅ **Reporting and Analytics**
- Run reports on slave
- Business intelligence queries
- Data warehouse ETL
- Don't impact production traffic

✅ **Geographic Distribution**
- Slaves in different regions
- Reduce latency for global users
- Example: Master in US, slaves in EU and Asia

✅ **High Availability Requirements**
- Quick failover to slave
- 99.9% or higher uptime SLA
- Disaster recovery

✅ **Development and Testing**
- Use slave for testing
- Staging environment with production data
- Load testing without affecting production

---

### When NOT to Use Master-Slave

❌ **Write-Heavy Applications**
- Master becomes bottleneck
- Example: High-frequency trading, IoT data ingestion
- Solution: Consider sharding or NoSQL

❌ **Strong Consistency Requirements**
- Cannot tolerate any replication lag
- Example: Banking transactions, inventory management
- Solution: Use synchronous replication or single node

❌ **Simple Single-User Applications**
- Overkill for small apps
- Adds unnecessary complexity
- Solution: Single database instance

❌ **Real-Time Collaboration**
- Need immediate consistency
- Example: Google Docs, real-time gaming
- Solution: Use operational transformation or CRDT

---

## Real-World Examples

### Example 1: Facebook's MySQL Setup

```
Architecture:
- Thousands of MySQL instances
- Master-Slave replication everywhere
- Read traffic: 99% from slaves
- Write traffic: 1% to masters
- Caching layer (Memcached) reduces DB hits

Key Points:
- Heavy read traffic → Perfect for master-slave
- Geographic distribution → Slaves worldwide
- Sharding for write scalability
```

---

### Example 2: Wikipedia

```
Architecture:
- Master in primary data center
- Multiple slaves in same DC
- Slaves for read traffic
- MediaWiki application uses master for edits
- Anonymous reads from slaves

Traffic Pattern:
- 95% reads (viewing articles)
- 5% writes (edits)
- Master-slave ideal for this workload
```

---

### Example 3: E-commerce Product Catalog

```python
# Application design with master-slave

class ProductCatalog:
    def __init__(self):
        self.master_conn = connect_to_master()
        self.slave_pool = [
            connect_to_slave(1),
            connect_to_slave(2),
            connect_to_slave(3)
        ]
    
    def create_product(self, product_data):
        """Writes go to master"""
        cursor = self.master_conn.cursor()
        cursor.execute(
            "INSERT INTO products (name, price, stock) VALUES (%s, %s, %s)",
            (product_data['name'], product_data['price'], product_data['stock'])
        )
        self.master_conn.commit()
    
    def update_stock(self, product_id, quantity):
        """Critical writes to master"""
        cursor = self.master_conn.cursor()
        cursor.execute(
            "UPDATE products SET stock = stock - %s WHERE id = %s",
            (quantity, product_id)
        )
        self.master_conn.commit()
    
    def get_product(self, product_id):
        """Reads from slave (ok if slightly stale)"""
        slave = random.choice(self.slave_pool)
        cursor = slave.cursor()
        cursor.execute("SELECT * FROM products WHERE id = %s", (product_id,))
        return cursor.fetchone()
    
    def search_products(self, keyword):
        """Heavy search queries on slaves"""
        slave = random.choice(self.slave_pool)
        cursor = slave.cursor()
        cursor.execute(
            "SELECT * FROM products WHERE name LIKE %s LIMIT 50",
            (f'%{keyword}%',)
        )
        return cursor.fetchall()

# Result:
# - Product browsing doesn't affect write performance
# - Search queries distributed across slaves
# - Inventory updates go to master (critical consistency)
```

---

## Key Takeaways

1. 🎯 **Master-Slave = Read Scaling**: Master handles writes, slaves handle reads
2. 📖 **Write to One, Read from Many**: All writes to master, reads distributed
3. ⚡ **Replication Types**: Synchronous (slow, safe) vs Asynchronous (fast, risky)
4. 🔄 **Failover Essential**: Master failure = need to promote slave
5. 📊 **Monitor Replication Lag**: Critical for data consistency
6. 🚀 **Use Cases**: Read-heavy apps, reporting, geographic distribution
7. ⚠️ **Not a Silver Bullet**: Doesn't scale writes, eventual consistency

**Remember:**
> "Master-Slave architecture is perfect for read-heavy workloads but requires careful monitoring of replication lag and robust failover mechanisms. Plan for failure, because it WILL happen!"

---

## Data Models

### What is a Data Model?

**Definition**: A data model is a collection of concepts and tools for describing:
- Data
- Data relationships
- Data semantics (meaning)
- Data constraints

**Purpose:**
- Provides a way to describe the design of a database at logical level
- Bridge between real-world requirements and database implementation
- Communication tool between users, designers, and developers

**Types of Data Models:**
1. **High-Level/Conceptual Data Models**: Entity-Relationship Model
2. **Representational/Implementation Data Models**: Relational, Network, Hierarchical
3. **Low-Level/Physical Data Models**: How data is stored on disk

---

### 1. Entity-Relationship (ER) Model

**Purpose:** Used for database design at conceptual level

#### Basic Concepts

**Entity:**
- Real-world object or thing that has independent existence
- Can be physical (Student, Car, Book) or conceptual (Course, Loan, Project)
- Represented by **Rectangle** in ER diagram

**Attribute:**
- Properties or characteristics of an entity
- Examples: StudentID, Name, Age, Email
- Represented by **Ellipse** in ER diagram

**Relationship:**
- Association between two or more entities
- Examples: Student **Enrolls** in Course, Employee **Works** for Department
- Represented by **Diamond** in ER diagram

---

#### ER Diagram Components

```
┌─────────────┐              ┌─────────────┐
│   STUDENT   │              │   COURSE    │
│  (Entity)   │              │  (Entity)   │
└─────────────┘              └─────────────┘
      │                             │
      │         ◇ ENROLLS ◇         │
      └─────────(Relationship)──────┘
      
      
    ○ Name                    ○ CourseID
    ○ StudentID               ○ CourseName
    ○ Email                   ○ Credits
  (Attributes)              (Attributes)
```

**Symbols:**
- **Rectangle**: Entity Set
- **Ellipse/Oval**: Attribute
- **Diamond**: Relationship
- **Line**: Links attributes to entities and entities to relationships
- **Double Ellipse**: Multi-valued attribute
- **Dashed Ellipse**: Derived attribute
- **Underlined Attribute**: Primary key

---

#### Types of Attributes

Attributes can be classified based on different characteristics. Understanding these types is crucial for proper database design.

---

### Classification 1: Based on Divisibility

#### 1. Simple Attribute (Atomic Attribute)

**Definition:** Cannot be divided into smaller meaningful parts

**Characteristics:**
- Indivisible
- Stores single, atomic value
- Most common type of attribute
- Directly stored in database

**Symbol in ER Diagram:** Single ellipse ○

**Examples:**
| Attribute | Entity | Why Simple? |
|-----------|--------|-------------|
| Age | Person | Single number, cannot be meaningfully divided |
| StudentID | Student | Unique identifier, atomic value |
| Gender | Employee | Single character/value (M/F) |
| Salary | Employee | Single numeric value |
| ISBN | Book | Single identifier |
| Price | Product | Single amount |
| Quantity | Inventory | Single number |

**ER Diagram:**
```
┌─────────┐
│ STUDENT │
└─────────┘
    │
    ├── ○ StudentID (Simple)
    ├── ○ Age (Simple)
    ├── ○ Gender (Simple)
    └── ○ GPA (Simple)
```

**In Relational Table:**
```sql
CREATE TABLE Students (
    StudentID INT,          -- Simple
    Age INT,                -- Simple
    Gender CHAR(1),         -- Simple
    GPA DECIMAL(3,2)        -- Simple
);
```

---

#### 2. Composite Attribute (Compound Attribute)

**Definition:** Can be divided into smaller sub-parts (sub-attributes)

**Characteristics:**
- Has meaningful components
- Each component can be accessed independently
- Provides flexibility in queries
- Can be stored as multiple columns or single combined column

**Symbol in ER Diagram:** Ellipse with sub-attributes branching from it

**Why Use Composite Attributes?**
- More flexible for queries (search by first name only)
- Better data organization
- Allows partial data (e.g., no middle name)
- Enables sorting/filtering by components

**Common Examples:**

**Example 1: Name**
```
○ Name (Composite)
  ├── ○ FirstName
  ├── ○ MiddleName
  └── ○ LastName

Instance: 
  FirstName: "John"
  MiddleName: "William"
  LastName: "Doe"
```

**Example 2: Address**
```
○ Address (Composite)
  ├── ○ Street
  ├── ○ City
  ├── ○ State
  ├── ○ ZipCode
  └── ○ Country

Instance:
  Street: "123 Main St"
  City: "New York"
  State: "NY"
  ZipCode: "10001"
  Country: "USA"
```

**Example 3: DateTime**
```
○ DateTime (Composite)
  ├── ○ Date
  │   ├── ○ Day
  │   ├── ○ Month
  │   └── ○ Year
  └── ○ Time
      ├── ○ Hour
      ├── ○ Minute
      └── ○ Second
```

**Example 4: ContactInfo**
```
○ ContactInfo (Composite)
  ├── ○ Email
  ├── ○ Phone
  └── ○ Website
```

**ER Diagram:**
```
┌─────────┐
│ EMPLOYEE│
└─────────┘
    │
    ├── ○ Name
    │   ├── ○ FirstName
    │   ├── ○ MiddleName
    │   └── ○ LastName
    │
    └── ○ Address
        ├── ○ Street
        ├── ○ City
        ├── ○ State
        └── ○ ZipCode
```

**Implementation Options:**

**Option 1: Store as Separate Columns (Recommended)**
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    FirstName VARCHAR(50),
    MiddleName VARCHAR(50),
    LastName VARCHAR(50),
    Street VARCHAR(100),
    City VARCHAR(50),
    State VARCHAR(2),
    ZipCode VARCHAR(10)
);

-- Query flexibility:
SELECT * FROM Employees WHERE LastName = 'Smith';
SELECT * FROM Employees WHERE City = 'New York';
```

**Option 2: Store as Single Column**
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    FullName VARCHAR(200),      -- "John William Doe"
    FullAddress VARCHAR(500)    -- "123 Main St, New York, NY, 10001"
);

-- Less flexible for queries
```

**Real-World Scenario:**
```
Person Entity:
- Simple: Age, Gender, SSN
- Composite: Name (First, Middle, Last), Address (Street, City, State, Zip)

Why Address is Composite?
✅ Can search by city
✅ Can group by state
✅ Can validate zipcode separately
✅ Can sort by city or state
```

---

### Classification 2: Based on Number of Values

#### 3. Single-valued Attribute

**Definition:** Has exactly one value for an entity instance

**Characteristics:**
- Most common type
- One-to-one mapping with entity
- Each entity has exactly one value (or NULL)
- Standard database column

**Examples:**
| Attribute | Entity | Explanation |
|-----------|--------|-------------|
| StudentID | Student | One ID per student |
| DateOfBirth | Person | One birth date per person |
| SSN | Employee | One social security number |
| Passport Number | Person | One passport (in most countries) |
| VIN | Vehicle | One vehicle identification number |
| Email | User | One primary email (if enforced) |

**ER Diagram:**
```
┌─────────┐
│ STUDENT │
└─────────┘
    │
    ├── ○ StudentID (Single-valued)
    ├── ○ DateOfBirth (Single-valued)
    └── ○ GPA (Single-valued)
```

**In Database:**
```sql
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,     -- Single-valued
    DateOfBirth DATE,               -- Single-valued
    GPA DECIMAL(3,2)                -- Single-valued
);

-- Data:
INSERT INTO Students VALUES (101, '2000-05-15', 3.75);
-- Each student has ONE value for each attribute
```

---

#### 4. Multi-valued Attribute

**Definition:** Can have multiple values for a single entity instance

**Characteristics:**
- One-to-many relationship with entity
- Variable number of values (0, 1, or more)
- Violates First Normal Form (1NF)
- Requires separate table in relational model

**Symbol in ER Diagram:** Double ellipse ⦿

**Common Examples:**

**Example 1: Phone Numbers**
```
Person Entity:
⦿ PhoneNumbers (Multi-valued)

Instance:
Person 1: (555-1234, 555-5678, 555-9012)
Person 2: (555-4444)
Person 3: (No phone numbers)
```

**Example 2: Email Addresses**
```
Employee Entity:
⦿ EmailAddresses (Multi-valued)

Instance:
Employee 1: (john@work.com, john@personal.com, john@freelance.com)
Employee 2: (jane@work.com)
```

**Example 3: Skills**
```
Employee Entity:
⦿ Skills (Multi-valued)

Instance:
Developer: (Java, Python, SQL, JavaScript, Docker)
Manager: (Leadership, Project Management)
```

**Example 4: Hobbies**
```
Person Entity:
⦿ Hobbies (Multi-valued)

Instance:
Person 1: (Reading, Swimming, Cooking, Photography)
Person 2: (Gaming)
Person 3: (None)
```

**Example 5: Degrees**
```
Employee Entity:
⦿ Degrees (Multi-valued)

Instance:
Professor: (BS Computer Science, MS Data Science, PhD AI)
Employee: (BA Business Administration)
```

**ER Diagram:**
```
┌─────────┐
│ EMPLOYEE│
└─────────┘
    │
    ├── ○ EmpID (Single-valued)
    ├── ○ Name (Single-valued)
    ├── ⦿ PhoneNumbers (Multi-valued)
    ├── ⦿ EmailAddresses (Multi-valued)
    └── ⦿ Skills (Multi-valued)
```

**Implementation in Relational Database:**

**❌ Wrong Way (Violates 1NF):**
```sql
CREATE TABLE Employees (
    EmpID INT,
    Name VARCHAR(100),
    PhoneNumbers VARCHAR(500)  -- "555-1234, 555-5678, 555-9012"
);
-- Problems:
-- ❌ Hard to search for specific phone
-- ❌ Hard to validate format
-- ❌ No limit on number of phones
-- ❌ Inconsistent separators
```

**✅ Correct Way (Separate Table):**
```sql
-- Main table
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100)
);

-- Separate table for multi-valued attribute
CREATE TABLE EmployeePhones (
    EmpID INT,
    PhoneNumber VARCHAR(15),
    PhoneType VARCHAR(20),  -- Optional: Home, Work, Mobile
    PRIMARY KEY (EmpID, PhoneNumber),
    FOREIGN KEY (EmpID) REFERENCES Employees(EmpID)
);

-- Data:
-- Employees table:
INSERT INTO Employees VALUES (101, 'John Doe');

-- EmployeePhones table:
INSERT INTO EmployeePhones VALUES (101, '555-1234', 'Home');
INSERT INTO EmployeePhones VALUES (101, '555-5678', 'Work');
INSERT INTO EmployeePhones VALUES (101, '555-9012', 'Mobile');

-- Query: Get all phones for an employee
SELECT e.Name, ep.PhoneNumber, ep.PhoneType
FROM Employees e
JOIN EmployeePhones ep ON e.EmpID = ep.EmpID
WHERE e.EmpID = 101;
```

**Another Example: Skills**
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100)
);

CREATE TABLE EmployeeSkills (
    EmpID INT,
    Skill VARCHAR(100),
    ProficiencyLevel VARCHAR(20),  -- Beginner, Intermediate, Expert
    PRIMARY KEY (EmpID, Skill),
    FOREIGN KEY (EmpID) REFERENCES Employees(EmpID)
);

-- Data:
INSERT INTO EmployeeSkills VALUES (101, 'Java', 'Expert');
INSERT INTO EmployeeSkills VALUES (101, 'Python', 'Intermediate');
INSERT INTO EmployeeSkills VALUES (101, 'SQL', 'Expert');
```

**When to Use Multi-valued Attributes:**
- ✅ Natural real-world scenario (multiple phones, emails)
- ✅ Unpredictable number of values
- ✅ Need to query/filter by individual values
- ✅ Values are similar in nature

**When NOT to Use:**
- ❌ Fixed number of values (use separate single-valued attributes)
- ❌ Different types of data (use composite instead)
- ❌ Better modeled as separate entity

---

### Classification 3: Based on Derivability

#### 5. Stored Attribute (Base Attribute)

**Definition:** Value is explicitly stored in the database

**Characteristics:**
- Directly provided by user or system
- Stored physically in database
- Cannot be calculated from other attributes
- Foundation for derived attributes

**Examples:**
- DateOfBirth (cannot be calculated)
- Salary (must be entered)
- Price (must be specified)
- QuantityInStock (must be tracked)

**ER Diagram:**
```
┌─────────┐
│ EMPLOYEE│
└─────────┘
    │
    ├── ○ DateOfBirth (Stored)
    ├── ○ BasicSalary (Stored)
    └── ○ Bonus (Stored)
```

---

#### 6. Derived Attribute (Calculated Attribute)

**Definition:** Value can be calculated/derived from other attributes

**Characteristics:**
- Not stored physically (usually)
- Computed when needed
- Depends on other attributes
- Can become outdated if base attributes change
- Saves storage space
- Always consistent with base attributes

**Symbol in ER Diagram:** Dashed ellipse ⊙

**Common Examples:**

**Example 1: Age from DateOfBirth**
```
Stored: ○ DateOfBirth
Derived: ⊙ Age

Calculation:
Age = Current Year - Birth Year

Why Derived?
✅ Changes over time (becomes outdated)
✅ Can be calculated anytime
✅ Saves storage
✅ Always accurate
```

**Example 2: Total Salary**
```
Stored: ○ BasicSalary, ○ Bonus, ○ Allowance
Derived: ⊙ TotalSalary

Calculation:
TotalSalary = BasicSalary + Bonus + Allowance
```

**Example 3: Order Total**
```
Stored: ○ Quantity, ○ UnitPrice
Derived: ⊙ TotalAmount

Calculation:
TotalAmount = Quantity × UnitPrice
```

**Example 4: Grade**
```
Stored: ○ Marks
Derived: ⊙ Grade

Calculation:
Grade = A (if Marks >= 90)
        B (if Marks >= 80)
        C (if Marks >= 70)
        D (if Marks >= 60)
        F (if Marks < 60)
```

**Example 5: Employee Experience**
```
Stored: ○ JoiningDate
Derived: ⊙ YearsOfExperience

Calculation:
YearsOfExperience = Current Year - Joining Year
```

**Example 6: Student Status**
```
Stored: ○ Credits
Derived: ⊙ Status

Calculation:
Status = Freshman (Credits < 30)
         Sophomore (30 <= Credits < 60)
         Junior (60 <= Credits < 90)
         Senior (Credits >= 90)
```

**ER Diagram:**
```
┌─────────┐
│ EMPLOYEE│
└─────────┘
    │
    ├── ○ DateOfBirth (Stored)
    ├── ⊙ Age (Derived from DateOfBirth)
    ├── ○ BasicSalary (Stored)
    ├── ○ Bonus (Stored)
    └── ⊙ TotalSalary (Derived from BasicSalary + Bonus)
```

**Implementation Options:**

**Option 1: Don't Store (Recommended)**
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    DateOfBirth DATE,           -- Stored
    BasicSalary DECIMAL(10,2),  -- Stored
    Bonus DECIMAL(10,2)         -- Stored
    -- Don't create Age column
    -- Don't create TotalSalary column
);

-- Calculate when needed:
SELECT 
    EmpID,
    DateOfBirth,
    YEAR(CURDATE()) - YEAR(DateOfBirth) AS Age,  -- Derived
    BasicSalary,
    Bonus,
    BasicSalary + Bonus AS TotalSalary            -- Derived
FROM Employees;
```

**Option 2: Store (When Performance Matters)**
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    DateOfBirth DATE,
    Age INT,                    -- Stored derived attribute
    BasicSalary DECIMAL(10,2),
    Bonus DECIMAL(10,2),
    TotalSalary DECIMAL(10,2)  -- Stored derived attribute
);

-- Use triggers to keep updated:
DELIMITER $$
CREATE TRIGGER update_totalsalary
BEFORE INSERT OR UPDATE ON Employees
FOR EACH ROW
BEGIN
    SET NEW.TotalSalary = NEW.BasicSalary + NEW.Bonus;
    SET NEW.Age = YEAR(CURDATE()) - YEAR(NEW.DateOfBirth);
END$$
DELIMITER ;
```

**Advantages of NOT Storing Derived Attributes:**
- ✅ Saves storage space
- ✅ Always current/accurate
- ✅ No data inconsistency
- ✅ Easier to maintain

**When to Store Derived Attributes:**
- ✅ Expensive computation
- ✅ Frequently accessed
- ✅ Performance critical
- ✅ Historical data needed
- ⚠️ Must use triggers to keep updated

**Real-World Comparison:**

| Attribute | Stored | Derived |
|-----------|--------|---------|
| DateOfBirth | ✓ | Age |
| Price | ✓ | TotalPrice (Price × Quantity) |
| StartDate | ✓ | Duration |
| Radius | ✓ | Area (π × r²), Circumference (2 × π × r) |
| Length, Width | ✓ | Area (Length × Width) |
| Principal, Rate, Time | ✓ | Interest (P × R × T / 100) |

---

### Classification 4: Based on Uniqueness

#### 7. Key Attribute (Unique Identifier)

**Definition:** Uniquely identifies each entity instance

**Characteristics:**
- Unique across all instances
- Cannot be NULL
- Used as primary key
- Immutable (should not change)
- Minimal (no redundant parts)

**Symbol in ER Diagram:** Underlined attribute

**Examples:**

**Example 1: Student Entity**
```
┌─────────┐
│ STUDENT │
└─────────┘
    │
    ├── StudentID (Key) ← Unique identifier
    ├── ○ Name
    ├── ○ Email
    └── ○ GPA
```

**Example 2: Product Entity**
```
┌─────────┐
│ PRODUCT │
└─────────┘
    │
    ├── ProductID (Key)
    ├── ○ ProductName
    ├── ○ Price
    └── ○ Category
```

**Types of Key Attributes:**

**1. Simple Key** (Single attribute)
```sql
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,  -- Key attribute
    Name VARCHAR(100),
    Email VARCHAR(100)
);
```

**2. Composite Key** (Multiple attributes together)
```sql
CREATE TABLE Enrollments (
    StudentID INT,
    CourseID VARCHAR(10),
    Semester VARCHAR(20),
    PRIMARY KEY (StudentID, CourseID, Semester),  -- Composite key
    Grade CHAR(2)
);
```

**Examples of Good Key Attributes:**
- StudentID (simple, unique, immutable)
- SSN (unique, though privacy concerns)
- Email (unique, but can change)
- ISBN (for books)
- VIN (for vehicles)
- ProductSKU (for products)

**Examples of Bad Key Attributes:**
- ❌ Name (not unique, people have same names)
- ❌ Phone Number (can change, can be shared)
- ❌ Address (can change)
- ❌ Age (not unique, changes over time)

---

#### 8. Non-Key Attribute (Descriptor)

**Definition:** Provides additional information but doesn't uniquely identify

**Characteristics:**
- Can have duplicate values
- Can be NULL
- Describes properties of entity
- Most attributes are non-key

**Examples:**
- Name, Age, Address, Salary (in Employee)
- Title, Author, Year (in Book)
- Color, Size, Price (in Product)

---

### Complete Example: Person Entity

**Showing All Types of Attributes:**

```
┌────────┐
│ PERSON │
└────────┘
    │
    ├── PersonID (Simple, Single-valued, Stored, Key)
    │
    ├── ○ Name (Composite, Single-valued, Stored, Non-key)
    │   ├── ○ FirstName
    │   ├── ○ MiddleName
    │   └── ○ LastName
    │
    ├── ○ DateOfBirth (Simple, Single-valued, Stored, Non-key)
    │
    ├── ⊙ Age (Simple, Single-valued, Derived, Non-key)
    │   Derived from: Current Year - Birth Year
    │
    ├── ○ Gender (Simple, Single-valued, Stored, Non-key)
    │
    ├── ⦿ PhoneNumbers (Simple, Multi-valued, Stored, Non-key)
    │
    ├── ⦿ EmailAddresses (Simple, Multi-valued, Stored, Non-key)
    │
    ├── ○ Address (Composite, Single-valued, Stored, Non-key)
    │   ├── ○ Street
    │   ├── ○ City
    │   ├── ○ State
    │   └── ○ ZipCode
    │
    └── ⦿ Degrees (Simple, Multi-valued, Stored, Non-key)
```

**Relational Implementation:**

```sql
-- Main table
CREATE TABLE Persons (
    PersonID INT PRIMARY KEY,               -- Simple, Single-valued, Key
    FirstName VARCHAR(50),                  -- Component of Composite
    MiddleName VARCHAR(50),                 -- Component of Composite
    LastName VARCHAR(50),                   -- Component of Composite
    DateOfBirth DATE,                       -- Simple, Single-valued, Stored
    -- Age is Derived, not stored
    Gender CHAR(1),                         -- Simple, Single-valued
    Street VARCHAR(100),                    -- Component of Composite
    City VARCHAR(50),                       -- Component of Composite
    State VARCHAR(2),                       -- Component of Composite
    ZipCode VARCHAR(10)                     -- Component of Composite
);

-- Separate table for multi-valued: PhoneNumbers
CREATE TABLE PersonPhones (
    PersonID INT,
    PhoneNumber VARCHAR(15),
    PhoneType VARCHAR(20),
    PRIMARY KEY (PersonID, PhoneNumber),
    FOREIGN KEY (PersonID) REFERENCES Persons(PersonID)
);

-- Separate table for multi-valued: EmailAddresses
CREATE TABLE PersonEmails (
    PersonID INT,
    Email VARCHAR(100),
    EmailType VARCHAR(20),
    PRIMARY KEY (PersonID, Email),
    FOREIGN KEY (PersonID) REFERENCES Persons(PersonID)
);

-- Separate table for multi-valued: Degrees
CREATE TABLE PersonDegrees (
    PersonID INT,
    Degree VARCHAR(100),
    Institution VARCHAR(200),
    Year INT,
    PRIMARY KEY (PersonID, Degree, Institution),
    FOREIGN KEY (PersonID) REFERENCES Persons(PersonID)
);

-- Query with derived attribute:
SELECT 
    PersonID,
    CONCAT(FirstName, ' ', LastName) AS FullName,  -- Composite combined
    DateOfBirth,
    YEAR(CURDATE()) - YEAR(DateOfBirth) AS Age,    -- Derived
    Gender,
    CONCAT(Street, ', ', City, ', ', State, ' ', ZipCode) AS FullAddress  -- Composite combined
FROM Persons;
```

---

### Summary: Attribute Types Quick Reference

| Type | Symbol | Storage | Example | Use Case |
|------|--------|---------|---------|----------|
| **Simple** | ○ | Yes | Age, StudentID | Indivisible data |
| **Composite** | ○ with branches | Yes (components) | Name, Address | Has meaningful parts |
| **Single-valued** | ○ | Yes | DateOfBirth | One value per entity |
| **Multi-valued** | ⦿ | Separate table | PhoneNumbers | Multiple values possible |
| **Stored** | ○ | Yes | Salary | Cannot be calculated |
| **Derived** | ⊙ | No (usually) | Age from DOB | Can be calculated |
| **Key** | Underlined | Yes | StudentID | Unique identifier |
| **Non-key** | ○ | Yes | Name, Color | Descriptive data |

---

### Decision Flowchart: Choosing Attribute Type

```
Is it a unique identifier?
├─ Yes → KEY ATTRIBUTE
└─ No → Can it be divided into meaningful parts?
    ├─ Yes → COMPOSITE ATTRIBUTE
    └─ No → Can it have multiple values?
        ├─ Yes → MULTI-VALUED ATTRIBUTE
        └─ No → Can it be calculated from other attributes?
            ├─ Yes → DERIVED ATTRIBUTE
            └─ No → SIMPLE, SINGLE-VALUED, STORED ATTRIBUTE
```

---

### Key Takeaways

1. **Simple vs Composite**: Can it be meaningfully divided?
2. **Single vs Multi-valued**: One value or many?
3. **Stored vs Derived**: Calculate or store?
4. **Key vs Non-key**: Does it uniquely identify?
5. **Most attributes are**: Simple, Single-valued, Stored, Non-key
6. **Multi-valued** → Always need separate table in relational model
7. **Derived** → Usually don't store (calculate when needed)
8. **Composite** → Store as separate columns for flexibility

---

#### Entity Types

**1. Strong Entity**
- Has its own primary key
- Can exist independently
- Example: Student, Employee, Department
- Symbol: Single rectangle □

**2. Weak Entity**
- Does NOT have its own primary key
- Depends on another entity for identification
- Example: Dependent (depends on Employee)
- Symbol: Double rectangle ▯
- Has **partial key** (discriminator)

**Example:**
```
Employee (Strong Entity) ── HAS ── Dependent (Weak Entity)
- EmployeeID (PK)                   - DependentName (Partial Key)
                                    - Relationship
                                    - EmployeeID (from Employee)
```

---

#### Relationship Types and Cardinality

**Relationship**: An association between two or more entities

**Cardinality**: Specifies the number of instances of one entity that can be associated with instances of another entity

---

### Types of Relationships Based on Cardinality

#### 1. One-to-One (1:1) Relationship

**Definition**: 
- One entity instance in A is associated with at most one entity instance in B
- One entity instance in B is associated with at most one entity instance in A
- Bidirectional one-to-one mapping

**Symbol**: (1) ────── (1)

**Characteristics:**
- Least common type
- Often indicates entities should be merged
- Used for security or logical separation
- Can be split across tables for performance

**ER Diagram:**
```
┌────────┐           ┌──────────┐
│ PERSON │───(1:1)───│ PASSPORT │
└────────┘           └──────────┘
PersonID             PassportNo
Name                 IssueDate
DOB                  ExpiryDate
```

**Real-World Examples:**

**Example 1: Person ↔ Passport**
```
One person has one passport
One passport belongs to one person

PERSON (1) ────── HAS ────── (1) PASSPORT

Person 1 → Passport A
Person 2 → Passport B
Person 3 → Passport C
```

**Example 2: Country ↔ Capital City**
```
One country has one capital
One capital belongs to one country

COUNTRY (1) ────── HAS_CAPITAL ────── (1) CITY

India → New Delhi
USA → Washington DC
Japan → Tokyo
```

**Example 3: Employee ↔ Desk**
```
One employee assigned to one desk
One desk assigned to one employee

EMPLOYEE (1) ────── ASSIGNED_TO ────── (1) DESK
```

**Example 4: User ↔ Profile**
```
One user has one profile
One profile belongs to one user

USER (1) ────── HAS ────── (1) PROFILE
(Login credentials)      (Personal info, settings)
```

**Example 5: Product ↔ Warranty**
```
One product has one warranty
One warranty covers one product

PRODUCT (1) ────── HAS ────── (1) WARRANTY
```

**Implementation in Relational Model:**

**Method 1: Foreign Key in Either Table (Most Common)**
```sql
-- Option A: FK in Persons table
CREATE TABLE Persons (
    PersonID INT PRIMARY KEY,
    Name VARCHAR(100),
    DOB DATE,
    PassportNo VARCHAR(20) UNIQUE,  -- Foreign Key
    FOREIGN KEY (PassportNo) REFERENCES Passports(PassportNo)
);

CREATE TABLE Passports (
    PassportNo VARCHAR(20) PRIMARY KEY,
    IssueDate DATE,
    ExpiryDate DATE,
    CountryCode VARCHAR(3)
);

-- OR Option B: FK in Passports table
CREATE TABLE Persons (
    PersonID INT PRIMARY KEY,
    Name VARCHAR(100),
    DOB DATE
);

CREATE TABLE Passports (
    PassportNo VARCHAR(20) PRIMARY KEY,
    IssueDate DATE,
    ExpiryDate DATE,
    PersonID INT UNIQUE,  -- Foreign Key
    FOREIGN KEY (PersonID) REFERENCES Persons(PersonID)
);
```

**Method 2: Merge into Single Table** (If both have total participation)
```sql
CREATE TABLE PersonPassport (
    PersonID INT PRIMARY KEY,
    Name VARCHAR(100),
    DOB DATE,
    PassportNo VARCHAR(20) UNIQUE,
    IssueDate DATE,
    ExpiryDate DATE
);
```

**When to Use 1:1:**
- ✅ Security separation (sensitive data in separate table)
- ✅ Performance (frequently vs rarely accessed data)
- ✅ Optional relationships (not all entities have related entity)
- ✅ Logical organization

**Advantages:**
- ✅ Clear, simple relationship
- ✅ Easy to enforce uniqueness
- ✅ Can optimize storage/access patterns

**Disadvantages:**
- ❌ Often indicates poor design (could merge tables)
- ❌ Requires JOIN for complete data
- ❌ Additional overhead

---

#### 2. One-to-Many (1:N) / Many-to-One (N:1) Relationship

**Definition**: 
- One entity instance in A is associated with zero or more entity instances in B
- One entity instance in B is associated with at most one entity instance in A
- Most common relationship type

**Symbol**: (1) ────── (N) or (N) ────── (1)

**Characteristics:**
- Most common and natural relationship type
- Parent-child relationship
- Easy to implement with foreign keys
- Efficient storage and querying

**ER Diagram:**
```
┌────────────┐              ┌──────────┐
│ DEPARTMENT │───(1:N)───│ EMPLOYEE │
└────────────┘              └──────────┘
DeptID                      EmpID
DeptName                    Name
Location                    Salary
                            DeptID (FK)
```

**Real-World Examples:**

**Example 1: Department ↔ Employees**
```
One department has many employees
One employee works in one department

DEPARTMENT (1) ────── HAS ────── (N) EMPLOYEE

CS Department → (Emp1, Emp2, Emp3, Emp4)
HR Department → (Emp5, Emp6)
Finance Dept  → (Emp7, Emp8, Emp9)
```

**Example 2: Customer ↔ Orders**
```
One customer places many orders
One order belongs to one customer

CUSTOMER (1) ────── PLACES ────── (N) ORDER

Customer A → (Order1, Order2, Order3)
Customer B → (Order4)
Customer C → (Order5, Order6)
```

**Example 3: Author ↔ Books**
```
One author writes many books
One book has one author (simplified)

AUTHOR (1) ────── WRITES ────── (N) BOOK

J.K. Rowling → (HP1, HP2, HP3, HP4, HP5, HP6, HP7)
Dan Brown    → (Da Vinci Code, Angels & Demons)
```

**Example 4: Country ↔ Cities**
```
One country has many cities
One city belongs to one country

COUNTRY (1) ────── CONTAINS ────── (N) CITY

USA   → (New York, Los Angeles, Chicago, ...)
India → (Mumbai, Delhi, Bangalore, ...)
```

**Example 5: Teacher ↔ Students (Class Teacher)**
```
One teacher supervises many students
One student has one class teacher

TEACHER (1) ────── SUPERVISES ────── (N) STUDENT
```

**Example 6: Blog ↔ Posts**
```
One blog has many posts
One post belongs to one blog

BLOG (1) ────── CONTAINS ────── (N) POST
```

**Example 7: University ↔ Departments**
```
One university has many departments
One department belongs to one university

UNIVERSITY (1) ────── HAS ────── (N) DEPARTMENT
```

**Implementation in Relational Model:**

**Rule: Add foreign key in the "Many" side**

```sql
-- "One" side: Department
CREATE TABLE Departments (
    DeptID INT PRIMARY KEY,
    DeptName VARCHAR(100),
    Location VARCHAR(100),
    Budget DECIMAL(12,2)
);

-- "Many" side: Employee (contains FK)
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    Email VARCHAR(100),
    Salary DECIMAL(10,2),
    JoiningDate DATE,
    DeptID INT,  -- Foreign Key to Departments
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
);

-- Sample Data:
-- Departments:
INSERT INTO Departments VALUES (1, 'Computer Science', 'Building A', 500000);
INSERT INTO Departments VALUES (2, 'Human Resources', 'Building B', 200000);

-- Employees:
INSERT INTO Employees VALUES (101, 'John', 'john@company.com', 75000, '2020-01-15', 1);
INSERT INTO Employees VALUES (102, 'Jane', 'jane@company.com', 80000, '2019-03-20', 1);
INSERT INTO Employees VALUES (103, 'Bob', 'bob@company.com', 70000, '2021-06-10', 1);
INSERT INTO Employees VALUES (104, 'Alice', 'alice@company.com', 65000, '2020-09-05', 2);

-- Query: Get all employees in a department
SELECT e.Name, e.Salary
FROM Employees e
WHERE e.DeptID = 1;

-- Query: Get department info for an employee
SELECT e.Name, d.DeptName, d.Location
FROM Employees e
JOIN Departments d ON e.DeptID = d.DeptID
WHERE e.EmpID = 101;
```

**When to Use 1:N:**
- ✅ Parent-child relationships
- ✅ Category-item relationships
- ✅ Container-content relationships
- ✅ Hierarchical data

**Advantages:**
- ✅ Natural and intuitive
- ✅ Simple implementation (FK in many side)
- ✅ Efficient storage
- ✅ Easy to query
- ✅ Maintains referential integrity

**Disadvantages:**
- ❌ Cannot represent many-to-many (need M:N for that)

---

#### 3. Many-to-Many (M:N) Relationship

**Definition**: 
- One entity instance in A is associated with zero or more entity instances in B
- One entity instance in B is associated with zero or more entity instances in A
- Bidirectional many relationship

**Symbol**: (M) ────── (N)

**Characteristics:**
- Common in real-world scenarios
- Cannot be directly implemented in relational model
- Requires junction/bridge/associative table
- Can have relationship attributes

**ER Diagram:**
```
┌─────────┐              ┌────────┐
│ STUDENT │───(M:N)───│ COURSE │
└─────────┘              └────────┘
StudentID                CourseID
Name                     CourseName
Email                    Credits
```

**Real-World Examples:**

**Example 1: Student ↔ Courses**
```
One student enrolls in many courses
One course has many students

STUDENT (M) ────── ENROLLS ────── (N) COURSE

Student A → (CS101, MATH201, PHYS101)
Student B → (CS101, CS102)
Student C → (MATH201, CHEM101)

CS101    → (Student A, Student B)
MATH201  → (Student A, Student C)
```

**Example 2: Doctor ↔ Patients**
```
One doctor treats many patients
One patient can see many doctors

DOCTOR (M) ────── TREATS ────── (N) PATIENT

Dr. Smith → (Patient A, Patient B, Patient C)
Dr. Jones → (Patient A, Patient D)

Patient A → (Dr. Smith, Dr. Jones)
```

**Example 3: Actor ↔ Movies**
```
One actor acts in many movies
One movie has many actors

ACTOR (M) ────── ACTS_IN ────── (N) MOVIE

Tom Hanks → (Forrest Gump, Cast Away, Saving Private Ryan)
Forrest Gump → (Tom Hanks, Robin Wright, Gary Sinise)
```

**Example 4: Book ↔ Authors** (Multiple authors)
```
One book can have multiple authors
One author can write multiple books

BOOK (M) ────── WRITTEN_BY ────── (N) AUTHOR

Book A → (Author 1, Author 2)
Book B → (Author 2, Author 3)
Author 2 → (Book A, Book B, Book C)
```

**Example 5: Product ↔ Suppliers**
```
One product can be supplied by multiple suppliers
One supplier supplies multiple products

PRODUCT (M) ────── SUPPLIED_BY ────── (N) SUPPLIER
```

**Example 6: Employee ↔ Projects**
```
One employee works on many projects
One project has many employees

EMPLOYEE (M) ────── WORKS_ON ────── (N) PROJECT
```

**Example 7: User ↔ Roles** (Many-to-Many with attributes)
```
One user can have multiple roles
One role can be assigned to multiple users

USER (M) ────── HAS_ROLE ────── (N) ROLE
             │
         Relationship Attributes:
         ○ AssignedDate
         ○ AssignedBy
         ○ ExpiryDate
```

**Implementation in Relational Model:**

**Rule: Create a junction/bridge table with foreign keys from both entities**

```sql
-- Entity 1: Students
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(100),
    Email VARCHAR(100),
    Major VARCHAR(50)
);

-- Entity 2: Courses
CREATE TABLE Courses (
    CourseID VARCHAR(10) PRIMARY KEY,
    CourseName VARCHAR(100),
    Credits INT,
    InstructorName VARCHAR(100)
);

-- Junction Table (Bridge/Associative Table)
CREATE TABLE Enrollments (
    StudentID INT,
    CourseID VARCHAR(10),
    EnrollmentDate DATE,
    Grade CHAR(2),
    Semester VARCHAR(20),
    PRIMARY KEY (StudentID, CourseID),  -- Composite PK
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID),
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)
);

-- Sample Data:
-- Students:
INSERT INTO Students VALUES (101, 'Alice', 'alice@uni.edu', 'CS');
INSERT INTO Students VALUES (102, 'Bob', 'bob@uni.edu', 'Math');
INSERT INTO Students VALUES (103, 'Charlie', 'charlie@uni.edu', 'CS');

-- Courses:
INSERT INTO Courses VALUES ('CS101', 'Intro to CS', 3, 'Dr. Smith');
INSERT INTO Courses VALUES ('MATH201', 'Calculus II', 4, 'Dr. Johnson');
INSERT INTO Courses VALUES ('CS102', 'Data Structures', 3, 'Dr. Williams');

-- Enrollments (M:N relationship):
INSERT INTO Enrollments VALUES (101, 'CS101', '2025-01-15', 'A', 'Fall 2025');
INSERT INTO Enrollments VALUES (101, 'MATH201', '2025-01-15', 'B+', 'Fall 2025');
INSERT INTO Enrollments VALUES (101, 'CS102', '2025-01-15', 'A-', 'Fall 2025');
INSERT INTO Enrollments VALUES (102, 'CS101', '2025-01-16', 'B', 'Fall 2025');
INSERT INTO Enrollments VALUES (102, 'MATH201', '2025-01-16', 'A', 'Fall 2025');
INSERT INTO Enrollments VALUES (103, 'CS101', '2025-01-17', 'A', 'Fall 2025');

-- Query: Get all courses for a student
SELECT s.Name, c.CourseName, e.Grade
FROM Students s
JOIN Enrollments e ON s.StudentID = e.StudentID
JOIN Courses c ON e.CourseID = c.CourseID
WHERE s.StudentID = 101;

-- Query: Get all students in a course
SELECT c.CourseName, s.Name, e.Grade
FROM Courses c
JOIN Enrollments e ON c.CourseID = e.CourseID
JOIN Students s ON e.StudentID = s.StudentID
WHERE c.CourseID = 'CS101';

-- Query: Find students taking more than 2 courses
SELECT s.Name, COUNT(*) AS CourseCount
FROM Students s
JOIN Enrollments e ON s.StudentID = e.StudentID
GROUP BY s.StudentID, s.Name
HAVING COUNT(*) > 2;
```

**Junction Table with Additional Attributes:**

```sql
-- Employee-Project relationship with additional info
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    Department VARCHAR(50)
);

CREATE TABLE Projects (
    ProjectID INT PRIMARY KEY,
    ProjectName VARCHAR(100),
    Budget DECIMAL(12,2)
);

-- Junction table with relationship attributes
CREATE TABLE EmployeeProjects (
    EmpID INT,
    ProjectID INT,
    Role VARCHAR(50),           -- Relationship attribute
    StartDate DATE,             -- Relationship attribute
    EndDate DATE,               -- Relationship attribute
    HoursWorked INT,            -- Relationship attribute
    PRIMARY KEY (EmpID, ProjectID),
    FOREIGN KEY (EmpID) REFERENCES Employees(EmpID),
    FOREIGN KEY (ProjectID) REFERENCES Projects(ProjectID)
);
```

**When to Use M:N:**
- ✅ Students and courses
- ✅ Products and suppliers
- ✅ Doctors and patients
- ✅ Employees and projects
- ✅ Tags and articles
- ✅ Users and permissions

**Advantages:**
- ✅ Represents complex real-world relationships
- ✅ Flexible (easy to add/remove associations)
- ✅ Can store relationship-specific data
- ✅ Efficient querying with proper indexes

**Disadvantages:**
- ❌ More complex than 1:1 or 1:N
- ❌ Requires junction table (extra table)
- ❌ Requires JOINs for queries (can be slower)
- ❌ More storage space needed

---

### Other Types of Relationships

#### 4. Unary Relationship (Recursive / Self-Referencing)

**Definition**: A relationship between instances of the SAME entity

**Common Types:**
- **1:1 Unary**: Person married to Person
- **1:N Unary**: Employee managed by Employee (Manager)
- **M:N Unary**: Person friends with Person

**Example 1: Employee-Manager (1:N Unary)**
```
┌──────────┐
│ EMPLOYEE │───MANAGES───┐
└──────────┘             │
     ↑                   │
     └───────────────────┘

One manager manages many employees
One employee has one manager
```

**Implementation:**
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    Salary DECIMAL(10,2),
    ManagerID INT,  -- Foreign Key to same table
    FOREIGN KEY (ManagerID) REFERENCES Employees(EmpID)
);

-- Data:
INSERT INTO Employees VALUES (1, 'CEO', 200000, NULL);         -- No manager
INSERT INTO Employees VALUES (2, 'VP Sales', 150000, 1);       -- Reports to CEO
INSERT INTO Employees VALUES (3, 'VP Eng', 150000, 1);         -- Reports to CEO
INSERT INTO Employees VALUES (4, 'Sales Rep', 75000, 2);       -- Reports to VP Sales
INSERT INTO Employees VALUES (5, 'Developer', 80000, 3);       -- Reports to VP Eng

-- Query: Get manager for an employee
SELECT e.Name AS Employee, m.Name AS Manager
FROM Employees e
LEFT JOIN Employees m ON e.ManagerID = m.EmpID;

-- Query: Get all employees under a manager
SELECT m.Name AS Manager, e.Name AS Employee
FROM Employees m
JOIN Employees e ON m.EmpID = e.ManagerID
WHERE m.EmpID = 1;
```

**Example 2: Social Network Friends (M:N Unary)**
```
┌────────┐
│ PERSON │───FRIENDS_WITH───┐
└────────┘                  │
    ↑                       │
    └───────────────────────┘
```

**Implementation:**
```sql
CREATE TABLE Persons (
    PersonID INT PRIMARY KEY,
    Name VARCHAR(100)
);

CREATE TABLE Friendships (
    PersonID1 INT,
    PersonID2 INT,
    FriendshipDate DATE,
    PRIMARY KEY (PersonID1, PersonID2),
    FOREIGN KEY (PersonID1) REFERENCES Persons(PersonID),
    FOREIGN KEY (PersonID2) REFERENCES Persons(PersonID),
    CHECK (PersonID1 < PersonID2)  -- Prevent duplicates
);
```

**Example 3: Course Prerequisites (M:N Unary)**
```
COURSE (M) ────── PREREQUISITE_OF ────── (N) COURSE

CS102 requires CS101
CS201 requires CS101, CS102
```

---

#### 5. Binary Relationship

**Definition**: Relationship between TWO entities (most common)

All examples above (1:1, 1:N, M:N) are binary relationships
- Person-Passport
- Department-Employee
- Student-Course

---

#### 6. Ternary Relationship

**Definition**: Relationship among THREE entities simultaneously

**Example: Supplier-Part-Project**
```
       ┌──────────┐
       │ SUPPLIER │
       └──────────┘
            │
            │
       ┌────┴────┐
       │  SUPPLY │ (Ternary Relationship)
       └────┬────┘
           ╱│╲
          ╱ │ ╲
         ╱  │  ╲
    ┌────┐ │ ┌────────┐
    │PART│ │ │PROJECT │
    └────┘ │ └────────┘
```

**Meaning**: A supplier supplies a specific part to a specific project
- Supplier S1 supplies Part P1 to Project Pr1
- Supplier S1 supplies Part P2 to Project Pr1
- Supplier S2 supplies Part P1 to Project Pr2

**Implementation:**
```sql
CREATE TABLE Suppliers (
    SupplierID INT PRIMARY KEY,
    SupplierName VARCHAR(100)
);

CREATE TABLE Parts (
    PartID INT PRIMARY KEY,
    PartName VARCHAR(100)
);

CREATE TABLE Projects (
    ProjectID INT PRIMARY KEY,
    ProjectName VARCHAR(100)
);

-- Ternary relationship table
CREATE TABLE Supply (
    SupplierID INT,
    PartID INT,
    ProjectID INT,
    Quantity INT,
    SupplyDate DATE,
    PRIMARY KEY (SupplierID, PartID, ProjectID),
    FOREIGN KEY (SupplierID) REFERENCES Suppliers(SupplierID),
    FOREIGN KEY (PartID) REFERENCES Parts(PartID),
    FOREIGN KEY (ProjectID) REFERENCES Projects(ProjectID)
);
```

**Example 2: Doctor-Patient-Medicine**
```
Doctor prescribes Medicine to Patient

DOCTOR-PATIENT-MEDICINE (Ternary)
- Dr. Smith prescribes Aspirin to Patient A
- Dr. Jones prescribes Aspirin to Patient B
```

---

#### 7. N-ary Relationship

**Definition**: Relationship among N entities (N > 2)

- Binary: N = 2
- Ternary: N = 3
- Quaternary: N = 4
- And so on...

**Generally avoided** because:
- Complex to understand
- Difficult to implement
- Can usually be decomposed into binary relationships

---

### Relationship Attributes

**Definition**: Attributes that belong to the relationship itself, not to any entity

**When Needed:**
- Information that only makes sense in context of relationship
- Cannot logically belong to either entity
- Common in M:N relationships

**Examples:**

**Example 1: Student-Course Enrollment**
```
STUDENT (M) ────── ENROLLS ────── (N) COURSE
                      │
                  Attributes:
                  ○ Grade (belongs to enrollment, not student or course)
                  ○ EnrollmentDate
                  ○ Semester
```

**Example 2: Employee-Project Assignment**
```
EMPLOYEE (M) ────── WORKS_ON ────── (N) PROJECT
                       │
                   Attributes:
                   ○ Role
                   ○ HoursWorked
                   ○ StartDate
```

**Implementation:**
```sql
-- Relationship attributes go in junction table
CREATE TABLE Enrollments (
    StudentID INT,
    CourseID VARCHAR(10),
    Grade CHAR(2),           -- Relationship attribute
    EnrollmentDate DATE,     -- Relationship attribute
    Semester VARCHAR(20),    -- Relationship attribute
    PRIMARY KEY (StudentID, CourseID),
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID),
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)
);
```

---

### Comparison Table: Relationship Types

| Type | Entities | Notation | Example | Junction Table? | Common? |
|------|----------|----------|---------|-----------------|---------|
| **1:1** | 2 | (1)──(1) | Person-Passport | No | Rare |
| **1:N** | 2 | (1)──(N) | Dept-Employee | No | Very Common |
| **M:N** | 2 | (M)──(N) | Student-Course | Yes | Common |
| **Unary** | 1 | Self-loop | Employee-Manager | Depends | Common |
| **Ternary** | 3 | Triangle | Supplier-Part-Project | Yes | Rare |

---

### Quick Decision Guide

**Question 1: How many entities involved?**
- 1 Entity → Unary (Recursive)
- 2 Entities → Binary (most common)
- 3 Entities → Ternary
- More → N-ary

**Question 2: What's the cardinality? (for binary)**
- Each A with 0-1 B, Each B with 0-1 A → **1:1**
- Each A with many B, Each B with 0-1 A → **1:N**
- Each A with many B, Each B with many A → **M:N**

**Implementation:**
- **1:1** → FK in either table (or merge)
- **1:N** → FK in "N" side
- **M:N** → Junction table with 2 FKs
- **Unary 1:N** → FK to same table
- **Unary M:N** → Junction table referencing same entity twice

---

### Key Takeaways

1. **Most common**: 1:N relationship
2. **M:N always needs**: Junction table
3. **1:1 often indicates**: Tables should be merged
4. **Relationship attributes**: Go in junction table
5. **Unary relationships**: Same entity, FK to itself
6. **Avoid N-ary**: Use binary relationships when possible
7. **Choose FK placement carefully**: In "many" side for 1:N

---

### Participation Constraints

**Definition**: Specifies whether all or some entity instances participate in a relationship

---

#### 1. Total Participation (Mandatory Participation)

**Definition**: EVERY instance of the entity MUST participate in the relationship

**Symbol in ER Diagram**: 
- Double line (═══) or bold line
- Minimum cardinality = 1

**Meaning**: 
- Existence dependency
- Cannot exist without the relationship
- NOT NULL constraint in database

**Notation:**
```
Entity A ═══════ Relationship ─────── Entity B
         ↑
    Total Participation
```

**Real-World Examples:**

**Example 1: Employee ↔ Department**
```
EMPLOYEE ═══════ WORKS_FOR ─────── DEPARTMENT
(Total)                            (Partial)

Every employee MUST work for a department
(But not every department has employees - new dept)
```

**Implementation:**
```sql
CREATE TABLE Departments (
    DeptID INT PRIMARY KEY,
    DeptName VARCHAR(100)
);

CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    DeptID INT NOT NULL,  -- NOT NULL = Total Participation
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
);
```

**Example 2: Order ↔ Customer**
```
ORDER ═══════ PLACED_BY ─────── CUSTOMER
(Total)                         (Partial)

Every order MUST be placed by a customer
(But not every customer has orders - new customer)
```

**Example 3: Book ↔ Author**
```
BOOK ═══════ WRITTEN_BY ─────── AUTHOR
(Total)                         (Partial)

Every book MUST have an author
(But some authors may not have published books yet)
```

**Example 4: Course ↔ Department**
```
COURSE ═══════ OFFERED_BY ─────── DEPARTMENT

Every course must belong to a department
```

**Example 5: Loan ↔ Customer**
```
LOAN ═══════ TAKEN_BY ─────── CUSTOMER

Every loan must have a customer
```

**Characteristics:**
- ✅ Enforces business rule: "Must have"
- ✅ Prevents orphan records
- ✅ Implemented as NOT NULL FK
- ✅ Minimum cardinality = 1

**When to Use:**
- Entity cannot exist meaningfully without relationship
- Business rule requires association
- Mandatory dependencies

---

#### 2. Partial Participation (Optional Participation)

**Definition**: Some instances of the entity MAY participate in the relationship (not mandatory)

**Symbol in ER Diagram**: 
- Single line (───)
- Minimum cardinality = 0

**Meaning**: 
- Optional relationship
- Can exist without the relationship
- NULL allowed in foreign key

**Notation:**
```
Entity A ─────── Relationship ─────── Entity B
         ↑
    Partial Participation
```

**Real-World Examples:**

**Example 1: Employee ↔ Project**
```
EMPLOYEE ─────── MANAGES ─────── PROJECT
(Partial)                        (Partial)

Not every employee manages a project (only managers do)
Not every project is currently managed (new/upcoming projects)
```

**Implementation:**
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    Department VARCHAR(50)
);

CREATE TABLE Projects (
    ProjectID INT PRIMARY KEY,
    ProjectName VARCHAR(100),
    ManagerID INT NULL,  -- NULL allowed = Partial Participation
    FOREIGN KEY (ManagerID) REFERENCES Employees(EmpID)
);
```

**Example 2: Person ↔ Driver's License**
```
PERSON ─────── HAS ─────── DRIVERS_LICENSE
(Partial)                  (Total)

Not every person has a driver's license (children, non-drivers)
```

**Example 3: Student ↔ Scholarship**
```
STUDENT ─────── RECEIVES ─────── SCHOLARSHIP
(Partial)                        (Total)

Not every student receives a scholarship
```

**Example 4: Product ↔ Discount**
```
PRODUCT ─────── HAS_DISCOUNT ─────── DISCOUNT
(Partial)                            (Total)

Not all products have discounts
```

**Example 5: Employee ↔ Company Car**
```
EMPLOYEE ─────── ASSIGNED ─────── COMPANY_CAR
(Partial)                         (Total)

Not all employees get company cars (only senior staff)
```

**Characteristics:**
- ✅ Flexible relationships
- ✅ Optional dependencies
- ✅ Implemented as NULL FK
- ✅ Minimum cardinality = 0

**When to Use:**
- Relationship is optional
- Not all entities will participate
- Conditional associations

---

#### 3. Combinations of Participation Constraints

**Scenario 1: Both Total**
```
EMPLOYEE ═══════ WORKS_FOR ═══════ DEPARTMENT

Every employee must work for a department
Every department must have employees
```

**Scenario 2: Both Partial**
```
EMPLOYEE ─────── MANAGES ─────── PROJECT

Not all employees manage projects
Not all projects have managers yet
```

**Scenario 3: Mixed (Most Common)**
```
EMPLOYEE ═══════ WORKS_FOR ─────── DEPARTMENT
(Total)                            (Partial)

Every employee must belong to a department
But departments can exist without employees (new departments)
```

---

### Min-Max Notation (Cardinality with Participation)

**Format**: (min, max)
- **min**: Minimum participation (0 = partial, 1+ = total)
- **max**: Maximum participation (1, N, or *)

**Examples:**

**Example 1: Employee-Department**
```
EMPLOYEE (1,1) ────── WORKS_FOR ────── (0,N) DEPARTMENT

Employee: min=1, max=1 → Must work for exactly 1 department
Department: min=0, max=N → Can have 0 to many employees
```

**Example 2: Student-Course**
```
STUDENT (1,N) ────── ENROLLS ────── (10,100) COURSE

Student: Must enroll in at least 1 course, max N courses
Course: Must have min 10, max 100 students
```

**Example 3: Person-Passport**
```
PERSON (0,1) ────── HAS ────── (1,1) PASSPORT

Person: May have 0 or 1 passport (optional)
Passport: Belongs to exactly 1 person (mandatory)
```

**Example 4: Author-Book**
```
AUTHOR (0,N) ────── WRITES ────── (1,3) BOOK

Author: May write 0 to many books
Book: Must have 1 to 3 authors
```

**Implementation:**
```sql
-- Student-Course with constraints
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(100)
);

CREATE TABLE Courses (
    CourseID VARCHAR(10) PRIMARY KEY,
    CourseName VARCHAR(100)
);

CREATE TABLE Enrollments (
    StudentID INT,
    CourseID VARCHAR(10),
    PRIMARY KEY (StudentID, CourseID),
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID),
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)
);

-- Trigger to enforce min=1 for students (must enroll in at least 1 course)
CREATE TRIGGER enforce_min_enrollment
BEFORE DELETE ON Enrollments
FOR EACH ROW
BEGIN
    IF (SELECT COUNT(*) FROM Enrollments WHERE StudentID = OLD.StudentID) = 1 THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Student must be enrolled in at least one course';
    END IF;
END;

-- Check constraint for max students per course (10-100)
ALTER TABLE Enrollments ADD CONSTRAINT check_course_capacity
CHECK (
    (SELECT COUNT(*) FROM Enrollments WHERE CourseID = CourseID) 
    BETWEEN 10 AND 100
);
```

---

### Visual Summary: Participation

| Participation | Symbol | Min | Max | FK Constraint | Example |
|---------------|--------|-----|-----|---------------|---------|
| **Total** | ══════ | 1+ | 1, N, * | NOT NULL | Employee-Department |
| **Partial** | ────── | 0 | 1, N, * | NULL | Employee-Project |

**Combined with Cardinality:**

| Relationship Type | Entity A | Entity B | Example |
|-------------------|----------|----------|---------|
| 1:1 Both Total | (1,1) | (1,1) | Person-Heart |
| 1:1 A Total | (1,1) | (0,1) | Employee-Desk |
| 1:N B Total | (0,N) | (1,1) | Department-Employee |
| M:N Both Partial | (0,N) | (0,N) | Student-Course |
| M:N A Total | (1,N) | (0,N) | Student-Course (min 1) |

---

### Key Points

1. **Total Participation** = Existence dependency (NOT NULL FK)
2. **Partial Participation** = Optional relationship (NULL FK)
3. **Double line** = Total (must participate)
4. **Single line** = Partial (may participate)
5. **Min-Max notation** = More precise than symbols
6. **Most 1:N relationships** = "Many" side has total participation
7. **Implementation** = Database constraints (NOT NULL, triggers, checks)

---

#### ER Diagram Example: University Database

```
     ○ Name         ○ Email              ○ CourseName
     ○ StudentID    ○ Major              ○ CourseID
          │            │                      │
          └────┬───────┘                      │
               │                              │
         ┌──────────┐                   ┌──────────┐
         │ STUDENT  │                   │  COURSE  │
         └──────────┘                   └──────────┘
               │                              │
               │      ◇ ENROLLS ◇             │
               └────(M)────────(N)────────────┘
                         │
                    ○ Grade
                    ○ Semester
               (Relationship Attributes)

         ┌──────────┐     ◇ TEACHES ◇    ┌──────────┐
         │INSTRUCTOR│────(1)────────(N)───│  COURSE  │
         └──────────┘                     └──────────┘
              │
         ○ InstructorID
         ○ Name
         ○ Office
```

---

#### Converting ER Diagram to Relational Schema

**The process of converting ER model to relational tables**

##### Step 1: Convert Strong Entities to Tables

**Rule:** Each strong entity becomes a table
- Entity name → Table name
- Attributes → Columns
- Key attribute → Primary key

**Example:**
```
ER Model:
┌─────────┐
│ STUDENT │
└─────────┘
  ○ StudentID (Key)
  ○ Name
  ○ Email
  ○ GPA

Relational Table:
Students(StudentID, Name, Email, GPA)
         ^^^^^^^^^ Primary Key
```

**SQL:**
```sql
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(100),
    Email VARCHAR(100),
    GPA DECIMAL(3,2)
);
```

---

##### Step 2: Convert Weak Entities to Tables

**Rule:** Weak entity becomes a table
- Include partial key
- Include foreign key from owner entity
- Primary key = Partial key + Foreign key

**Example:**
```
ER Model:
┌─────────┐        ┌──────────┐
│EMPLOYEE │══ HAS ═│DEPENDENT │ (Weak Entity)
└─────────┘        └──────────┘
  ○ EmpID           ○ DependentName (Partial Key)
                    ○ Age
                    ○ Relationship

Relational Tables:
Employees(EmpID, Name, Salary)
Dependents(EmpID, DependentName, Age, Relationship)
           ^^^^^  ^^^^^^^^^^^^^^ Together form Primary Key
           Foreign Key
```

**SQL:**
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    Salary DECIMAL(10,2)
);

CREATE TABLE Dependents (
    EmpID INT,
    DependentName VARCHAR(100),
    Age INT,
    Relationship VARCHAR(50),
    PRIMARY KEY (EmpID, DependentName),
    FOREIGN KEY (EmpID) REFERENCES Employees(EmpID)
);
```

---

##### Step 3: Convert Relationships to Tables

**A. One-to-One (1:1) Relationship**

**Method 1: Foreign Key Approach** (Preferred)
- Add foreign key in either table
- Choose table with total participation

**Example:**
```
ER Model:
┌────────┐      ┌──────────┐
│ PERSON │─(1:1)│ PASSPORT │
└────────┘      └──────────┘

Relational Tables:
Persons(PersonID, Name, PassportNo)
                       ^^^^^^^^^^^ Foreign Key
Passports(PassportNo, IssueDate, ExpiryDate)
```

**Method 2: Merge Tables** (If both have total participation)
```sql
PersonPassport(PersonID, Name, PassportNo, IssueDate, ExpiryDate)
```

---

**B. One-to-Many (1:N) Relationship**

**Rule:** Add foreign key in the "Many" side

**Example:**
```
ER Model:
┌────────────┐         ┌──────────┐
│ DEPARTMENT │─(1:N)─│ EMPLOYEE │
└────────────┘         └──────────┘

Relational Tables:
Departments(DeptID, DeptName, Location)
Employees(EmpID, Name, Salary, DeptID)
                                ^^^^^^ Foreign Key
```

**SQL:**
```sql
CREATE TABLE Departments (
    DeptID INT PRIMARY KEY,
    DeptName VARCHAR(100),
    Location VARCHAR(100)
);

CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    Salary DECIMAL(10,2),
    DeptID INT,
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
);
```

---

**C. Many-to-Many (M:N) Relationship**

**Rule:** Create a new junction/bridge table
- Contains foreign keys from both entities
- Primary key = combination of both foreign keys

**Example:**
```
ER Model:
┌─────────┐            ┌────────┐
│ STUDENT │─(M:N)─◇────│ COURSE │
└─────────┘  ENROLLS   └────────┘
                │
            ○ Grade
            ○ EnrollDate

Relational Tables:
Students(StudentID, Name, Email)
Courses(CourseID, CourseName, Credits)
Enrollments(StudentID, CourseID, Grade, EnrollDate)
            ^^^^^^^^^^  ^^^^^^^^ Primary Key
            FK to Students    FK to Courses
```

**SQL:**
```sql
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(100),
    Email VARCHAR(100)
);

CREATE TABLE Courses (
    CourseID VARCHAR(10) PRIMARY KEY,
    CourseName VARCHAR(100),
    Credits INT
);

CREATE TABLE Enrollments (
    StudentID INT,
    CourseID VARCHAR(10),
    Grade CHAR(2),
    EnrollDate DATE,
    PRIMARY KEY (StudentID, CourseID),
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID),
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)
);
```

---

##### Step 4: Convert Multi-valued Attributes

**Rule:** Create separate table for multi-valued attribute
- Include primary key of main entity
- Add attribute as column

**Example:**
```
ER Model:
┌─────────┐
│ EMPLOYEE│
└─────────┘
  ○ EmpID
  ○ Name
  ⦿ Skills (Multi-valued)

Relational Tables:
Employees(EmpID, Name)
EmployeeSkills(EmpID, Skill)
               ^^^^   ^^^^^ Together form Primary Key
```

**SQL:**
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100)
);

CREATE TABLE EmployeeSkills (
    EmpID INT,
    Skill VARCHAR(100),
    PRIMARY KEY (EmpID, Skill),
    FOREIGN KEY (EmpID) REFERENCES Employees(EmpID)
);

-- Data:
-- Employees: (101, 'John')
-- EmployeeSkills: (101, 'Java'), (101, 'Python'), (101, 'SQL')
```

---

##### Step 5: Convert Composite Attributes

**Option 1: Flatten (Store as separate columns)**
```
ER Model:
○ Name (Composite)
  ├─ FirstName
  ├─ MiddleName
  └─ LastName

Relational Table:
Persons(PersonID, FirstName, MiddleName, LastName)
```

**Option 2: Concatenate (Store as single column)**
```sql
Persons(PersonID, FullName)
-- Store: "John William Doe"
```

---

##### Step 6: Handle Derived Attributes

**Rule:** Usually DO NOT store derived attributes
- Calculate when needed

**Example:**
```
ER Model:
┌─────────┐
│ EMPLOYEE│
└─────────┘
  ○ EmpID
  ○ Salary
  ○ Bonus
  ⊙ TotalSalary (Derived = Salary + Bonus)

Relational Table:
Employees(EmpID, Salary, Bonus)
-- Don't store TotalSalary

-- Calculate when needed:
SELECT EmpID, Salary, Bonus, (Salary + Bonus) AS TotalSalary
FROM Employees;
```

---

#### Complete ER to Relational Example

**Scenario: Library Management System**

**ER Diagram:**
```
┌────────┐                ┌────────┐               ┌─────────┐
│ MEMBER │─(M:N)─◇ BORROWS◇─(M:N)─│  BOOK  │─(M:1)─│ AUTHOR  │
└────────┘       │                 └────────┘       └─────────┘
  ○ MemberID     │ ○ BorrowDate      ○ ISBN           ○ AuthorID
  ○ Name         │ ○ ReturnDate      ○ Title          ○ Name
  ○ Phone        │ ○ Fine            ○ Year           ○ Country
  ⦿ Email                            ○ Pages
```

**Relational Schema:**

```sql
-- Step 1: Strong Entities
CREATE TABLE Members (
    MemberID INT PRIMARY KEY,
    Name VARCHAR(100),
    Phone VARCHAR(15)
);

CREATE TABLE Authors (
    AuthorID INT PRIMARY KEY,
    Name VARCHAR(100),
    Country VARCHAR(50)
);

CREATE TABLE Books (
    ISBN VARCHAR(20) PRIMARY KEY,
    Title VARCHAR(200),
    Year INT,
    Pages INT,
    AuthorID INT,
    FOREIGN KEY (AuthorID) REFERENCES Authors(AuthorID)
);

-- Step 2: Multi-valued Attribute (Email)
CREATE TABLE MemberEmails (
    MemberID INT,
    Email VARCHAR(100),
    PRIMARY KEY (MemberID, Email),
    FOREIGN KEY (MemberID) REFERENCES Members(MemberID)
);

-- Step 3: M:N Relationship (BORROWS)
CREATE TABLE Borrowings (
    MemberID INT,
    ISBN VARCHAR(20),
    BorrowDate DATE,
    ReturnDate DATE,
    Fine DECIMAL(8,2),
    PRIMARY KEY (MemberID, ISBN, BorrowDate),
    FOREIGN KEY (MemberID) REFERENCES Members(MemberID),
    FOREIGN KEY (ISBN) REFERENCES Books(ISBN)
);
```

---

#### ER Design Best Practices

**1. Entity Naming**
- Use singular nouns (Student, not Students)
- Be descriptive and specific
- Consistent naming convention

**2. Relationship Naming**
- Use verbs (WORKS_FOR, ENROLLS_IN)
- Clearly express the association
- Read naturally: "Student ENROLLS_IN Course"

**3. Attribute Naming**
- Use camelCase or snake_case consistently
- Avoid abbreviations unless standard
- Include units if necessary (PriceInUSD)

**4. Primary Key Selection**
- Choose immutable attributes
- Prefer single-column keys when possible
- Consider surrogate keys (auto-increment IDs)

**5. Relationship Cardinality**
- Always specify cardinality (1:1, 1:N, M:N)
- Indicate participation (total/partial)
- Consider real-world constraints

---

#### Common ER Design Patterns

**Pattern 1: Lookup Tables (Reference Data)**
```
┌─────────┐
│ COUNTRY │  (Small, rarely changes)
└─────────┘
  ○ CountryCode (PK)
  ○ CountryName
  ○ Population
```

**Pattern 2: Hierarchical Data (Self-Referencing)**
```
┌──────────┐
│ EMPLOYEE │───(MANAGES)───┐
└──────────┘               │
  ○ EmpID                  │
  ○ Name                   │
  ○ ManagerID ─────────────┘
    (FK to EmpID)
```

**Pattern 3: Temporal Data (History Tracking)**
```
┌─────────────┐
│ PRICE_HISTORY│
└─────────────┘
  ○ ProductID (FK)
  ○ EffectiveDate
  ○ Price
  ○ EndDate
```

**Pattern 4: Type-Subtype (Generalization/Specialization)**
```
      ┌─────────┐
      │ PERSON  │
      └─────────┘
      ○ PersonID
      ○ Name
         △
         │ (IS-A)
    ┌────┴────┐
    │         │
┌────────┐ ┌────────┐
│STUDENT │ │EMPLOYEE│
└────────┘ └────────┘
○ Major    ○ Salary
```

---

#### ER Modeling Tools

**Popular Tools:**
1. **Draw.io** - Free, web-based
2. **Lucidchart** - Cloud-based diagramming
3. **MySQL Workbench** - Database design tool
4. **ERDPlus** - Online ER diagram tool
5. **Microsoft Visio** - Professional diagramming
6. **dbdiagram.io** - Quick database design

---

#### ER Diagram Practice Exercise

**Scenario: Hospital Management System**

**Requirements:**
- Patients have: PatientID, Name, DOB, Phone, Multiple Addresses
- Doctors have: DoctorID, Name, Specialization
- Appointments: A patient can have many appointments with doctors
- Appointments track: Date, Time, Diagnosis, Prescription
- Doctors work in departments
- Each department has many doctors, but each doctor works in one department

**Your Task:** Draw ER diagram and convert to relational schema

<details>
<summary>Click to see solution</summary>

**ER Diagram:**
```
┌─────────┐              ┌─────────┐              ┌────────────┐
│ PATIENT │─(M:N)─◇ APPOINTMENT◇─(M:N)─│ DOCTOR  │─(N:1)─│ DEPARTMENT │
└─────────┘       │                     └─────────┘       └────────────┘
  ○ PatientID     │ ○ Date                ○ DoctorID       ○ DeptID
  ○ Name          │ ○ Time                ○ Name           ○ DeptName
  ○ DOB           │ ○ Diagnosis           ○ Specialization ○ Location
  ○ Phone         │ ○ Prescription
  ⦿ Addresses
```

**Relational Schema:**
```sql
CREATE TABLE Departments (
    DeptID INT PRIMARY KEY,
    DeptName VARCHAR(100),
    Location VARCHAR(100)
);

CREATE TABLE Doctors (
    DoctorID INT PRIMARY KEY,
    Name VARCHAR(100),
    Specialization VARCHAR(100),
    DeptID INT,
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
);

CREATE TABLE Patients (
    PatientID INT PRIMARY KEY,
    Name VARCHAR(100),
    DOB DATE,
    Phone VARCHAR(15)
);

CREATE TABLE PatientAddresses (
    PatientID INT,
    Address VARCHAR(200),
    PRIMARY KEY (PatientID, Address),
    FOREIGN KEY (PatientID) REFERENCES Patients(PatientID)
);

CREATE TABLE Appointments (
    AppointmentID INT PRIMARY KEY,
    PatientID INT,
    DoctorID INT,
    Date DATE,
    Time TIME,
    Diagnosis TEXT,
    Prescription TEXT,
    FOREIGN KEY (PatientID) REFERENCES Patients(PatientID),
    FOREIGN KEY (DoctorID) REFERENCES Doctors(DoctorID)
);
```
</details>

---

#### Key Takeaways: ER Model

1. **ER Model is conceptual** - Focuses on what data to store, not how
2. **Foundation for database design** - First step before creating tables
3. **Communication tool** - Bridge between stakeholders and developers
4. **Visual representation** - Easy to understand and discuss
5. **Systematic conversion** - Clear rules to convert to relational model
6. **Avoid over-complexity** - Keep it simple and understandable

**Remember:**
- Entities → Tables
- Attributes → Columns
- Relationships → Foreign Keys (or junction tables for M:N)
- Multi-valued → Separate table
- Derived → Don't store, calculate when needed

---

### Extended ER (EER) Model

**Definition**: Enhanced Entity-Relationship Model - extends basic ER model with additional concepts to model complex databases more accurately

**Why Extended ER?**
- Basic ER model is insufficient for complex applications
- Need to represent hierarchies and inheritance
- Reduce redundancy in design
- Better represent real-world semantics

---

#### EER Concepts Overview

1. **Generalization** - Bottom-up approach
2. **Specialization** - Top-down approach
3. **Aggregation** - Treating relationships as entities
4. **Inheritance** - Properties passed from superclass to subclass
5. **Disjoint vs Overlapping constraints**
6. **Total vs Partial participation**

---

### 1. Specialization

**Definition**: Top-down design process where a higher-level entity (superclass) is divided into lower-level entity subclasses based on distinguishing characteristics

**Process**: Superclass → Subclasses (divide)

**Concept**: "IS-A" relationship
- Employee IS-A Person
- Car IS-A Vehicle
- SavingsAccount IS-A Account

**Symbol**: 
```
        ┌─────────┐
        │ PERSON  │ ← Superclass (Parent)
        └────┬────┘
             │
          ⊂ d ⊃  ← Specialization symbol
         ╱   │   ╲
        ╱    │    ╲
   ┌────┐ ┌─────┐ ┌───────┐
   │EMP │ │STUD │ │CUST  │ ← Subclasses (Children)
   └────┘ └─────┘ └───────┘
```

**Why Use Specialization?**
- Some entities have unique attributes not shared by all
- Different subtypes have different behaviors/relationships
- Avoid NULL values for attributes that don't apply to all

---

#### Example 1: University Person Hierarchy

**Scenario**: University has different types of people - Students, Faculty, Staff

**Superclass: PERSON**
- Common Attributes: PersonID, Name, DOB, Address, Phone

**Subclasses:**

**STUDENT** (specialized from PERSON)
- Unique Attributes: StudentID, Major, GPA, AdvisorID
- Unique Relationships: ENROLLS_IN (Courses)

**FACULTY** (specialized from PERSON)
- Unique Attributes: FacultyID, Department, Rank, Salary
- Unique Relationships: TEACHES (Courses)

**STAFF** (specialized from PERSON)
- Unique Attributes: StaffID, JobTitle, Department, HireDate

**ER Diagram:**
```
              ┌────────────┐
              │   PERSON   │
              └────────────┘
              ○ PersonID (PK)
              ○ Name
              ○ DOB
              ○ Address
              ○ Phone
                    │
                    │ ISA
                ⊂ d/t ⊃
             ╱      │      ╲
            ╱       │       ╲
    ┌──────────┐ ┌──────────┐ ┌──────────┐
    │ STUDENT  │ │ FACULTY  │ │  STAFF   │
    └──────────┘ └──────────┘ └──────────┘
    ○ StudentID  ○ FacultyID  ○ StaffID
    ○ Major      ○ Department ○ JobTitle
    ○ GPA        ○ Rank       ○ Department
    ○ AdvisorID  ○ Salary     ○ HireDate
```

**Implementation in SQL:**

**Method 1: Single Table (All attributes in one)**
```sql
CREATE TABLE Persons (
    PersonID INT PRIMARY KEY,
    Name VARCHAR(100),
    DOB DATE,
    Address VARCHAR(200),
    Phone VARCHAR(15),
    PersonType VARCHAR(20), -- 'Student', 'Faculty', 'Staff'
    
    -- Student-specific (NULL for Faculty/Staff)
    StudentID VARCHAR(20),
    Major VARCHAR(50),
    GPA DECIMAL(3,2),
    AdvisorID INT,
    
    -- Faculty-specific (NULL for Student/Staff)
    FacultyID VARCHAR(20),
    Department VARCHAR(50),
    Rank VARCHAR(30),
    Salary DECIMAL(10,2),
    
    -- Staff-specific (NULL for Student/Faculty)
    StaffID VARCHAR(20),
    JobTitle VARCHAR(50),
    StaffDepartment VARCHAR(50),
    HireDate DATE
);
```
**Pros**: Single table, simple queries
**Cons**: Many NULL values, wastes space

---

**Method 2: Separate Tables (One per subclass, repeat common attributes)**
```sql
CREATE TABLE Students (
    PersonID INT PRIMARY KEY,
    Name VARCHAR(100),
    DOB DATE,
    Address VARCHAR(200),
    Phone VARCHAR(15),
    StudentID VARCHAR(20),
    Major VARCHAR(50),
    GPA DECIMAL(3,2),
    AdvisorID INT
);

CREATE TABLE Faculty (
    PersonID INT PRIMARY KEY,
    Name VARCHAR(100),
    DOB DATE,
    Address VARCHAR(200),
    Phone VARCHAR(15),
    FacultyID VARCHAR(20),
    Department VARCHAR(50),
    Rank VARCHAR(30),
    Salary DECIMAL(10,2)
);

CREATE TABLE Staff (
    PersonID INT PRIMARY KEY,
    Name VARCHAR(100),
    DOB DATE,
    Address VARCHAR(200),
    Phone VARCHAR(15),
    StaffID VARCHAR(20),
    JobTitle VARCHAR(50),
    Department VARCHAR(50),
    HireDate DATE
);
```
**Pros**: No NULL values
**Cons**: Redundant attributes, harder to query all persons

---

**Method 3: Superclass + Subclass Tables (Most Common - Best Practice)**
```sql
-- Superclass table
CREATE TABLE Persons (
    PersonID INT PRIMARY KEY,
    Name VARCHAR(100),
    DOB DATE,
    Address VARCHAR(200),
    Phone VARCHAR(15),
    PersonType VARCHAR(20) -- Discriminator
);

-- Subclass tables (only unique attributes)
CREATE TABLE Students (
    PersonID INT PRIMARY KEY,
    StudentID VARCHAR(20),
    Major VARCHAR(50),
    GPA DECIMAL(3,2),
    AdvisorID INT,
    FOREIGN KEY (PersonID) REFERENCES Persons(PersonID)
);

CREATE TABLE Faculty (
    PersonID INT PRIMARY KEY,
    FacultyID VARCHAR(20),
    Department VARCHAR(50),
    Rank VARCHAR(30),
    Salary DECIMAL(10,2),
    FOREIGN KEY (PersonID) REFERENCES Persons(PersonID)
);

CREATE TABLE Staff (
    PersonID INT PRIMARY KEY,
    StaffID VARCHAR(20),
    JobTitle VARCHAR(50),
    Department VARCHAR(50),
    HireDate DATE,
    FOREIGN KEY (PersonID) REFERENCES Persons(PersonID)
);

-- Insert example
-- Step 1: Insert into superclass
INSERT INTO Persons VALUES (1, 'John Doe', '2000-05-15', '123 Main St', '555-0100', 'Student');

-- Step 2: Insert into subclass
INSERT INTO Students VALUES (1, 'S001', 'Computer Science', 3.75, NULL);

-- Query: Get all student info
SELECT p.*, s.*
FROM Persons p
JOIN Students s ON p.PersonID = s.PersonID;

-- Query: Get all persons (students, faculty, staff)
SELECT PersonID, Name, PersonType FROM Persons;
```
**Pros**: No redundancy, no NULLs, clear structure
**Cons**: Requires JOINs for complete info

---

#### Example 2: Vehicle Specialization

**Scenario**: Vehicle rental company has different types of vehicles

```
              ┌────────────┐
              │  VEHICLE   │
              └────────────┘
              ○ VehicleID (PK)
              ○ Brand
              ○ Model
              ○ Year
              ○ Color
              ○ RentalRate
                    │
                    │ ISA
                ⊂ d/t ⊃
             ╱      │      ╲
            ╱       │       ╲
    ┌──────────┐ ┌──────────┐ ┌──────────┐
    │   CAR    │ │  TRUCK   │ │   BUS    │
    └──────────┘ └──────────┘ └──────────┘
    ○ NumDoors   ○ CargoCapacity ○ NumSeats
    ○ TrunkSize  ○ MaxWeight     ○ ACAvailable
```

**SQL Implementation:**
```sql
CREATE TABLE Vehicles (
    VehicleID INT PRIMARY KEY,
    Brand VARCHAR(50),
    Model VARCHAR(50),
    Year INT,
    Color VARCHAR(20),
    RentalRate DECIMAL(8,2),
    VehicleType VARCHAR(20) -- 'Car', 'Truck', 'Bus'
);

CREATE TABLE Cars (
    VehicleID INT PRIMARY KEY,
    NumDoors INT,
    TrunkSize VARCHAR(20),
    FOREIGN KEY (VehicleID) REFERENCES Vehicles(VehicleID)
);

CREATE TABLE Trucks (
    VehicleID INT PRIMARY KEY,
    CargoCapacity INT, -- in cubic feet
    MaxWeight INT, -- in pounds
    FOREIGN KEY (VehicleID) REFERENCES Vehicles(VehicleID)
);

CREATE TABLE Buses (
    VehicleID INT PRIMARY KEY,
    NumSeats INT,
    ACAvailable BOOLEAN,
    FOREIGN KEY (VehicleID) REFERENCES Vehicles(VehicleID)
);
```

---

#### Example 3: Account Specialization (Banking)

```
              ┌────────────┐
              │  ACCOUNT   │
              └────────────┘
              ○ AccountNo (PK)
              ○ Balance
              ○ OpenDate
              ○ CustomerID (FK)
                    │
                    │ ISA
                ⊂ d/p ⊃
             ╱           ╲
            ╱             ╲
    ┌────────────┐   ┌────────────┐
    │  SAVINGS   │   │  CHECKING  │
    └────────────┘   └────────────┘
    ○ InterestRate   ○ OverdraftLimit
    ○ MinBalance     ○ MonthlyFee
```

**SQL:**
```sql
CREATE TABLE Accounts (
    AccountNo VARCHAR(20) PRIMARY KEY,
    Balance DECIMAL(12,2),
    OpenDate DATE,
    CustomerID INT,
    AccountType VARCHAR(20), -- 'Savings', 'Checking'
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
);

CREATE TABLE SavingsAccounts (
    AccountNo VARCHAR(20) PRIMARY KEY,
    InterestRate DECIMAL(4,2),
    MinBalance DECIMAL(10,2),
    FOREIGN KEY (AccountNo) REFERENCES Accounts(AccountNo)
);

CREATE TABLE CheckingAccounts (
    AccountNo VARCHAR(20) PRIMARY KEY,
    OverdraftLimit DECIMAL(10,2),
    MonthlyFee DECIMAL(6,2),
    FOREIGN KEY (AccountNo) REFERENCES Accounts(AccountNo)
);
```

---

### 2. Generalization

**Definition**: Bottom-up design process where multiple lower-level entity sets (subclasses) are combined into a higher-level entity set (superclass) based on common features

**Process**: Subclasses → Superclass (combine/merge)

**Opposite of Specialization**
- Specialization: Top-down (divide)
- Generalization: Bottom-up (combine)

**Symbol**: Same as specialization (the diagram is the result, not the process)

---

#### Example 1: Generalizing Person from Subclasses

**Scenario**: We have separate entities for Employee, Student, Customer

**Initial Design (Separate Entities):**
```
┌──────────┐   ┌──────────┐   ┌──────────┐
│ EMPLOYEE │   │ STUDENT  │   │ CUSTOMER │
└──────────┘   └──────────┘   └──────────┘
○ Name         ○ Name         ○ Name
○ DOB          ○ DOB          ○ DOB
○ Address      ○ Address      ○ Address
○ Phone        ○ Phone        ○ Phone
○ EmpID        ○ StudentID    ○ CustomerID
○ Salary       ○ Major        ○ CreditLimit
```

**Problem**: Lots of duplicate attributes (Name, DOB, Address, Phone)

**Solution**: Generalize into PERSON superclass

**Generalized Design:**
```
              ┌────────────┐
              │   PERSON   │ ← Generalized superclass
              └────────────┘
              ○ PersonID (PK)
              ○ Name
              ○ DOB
              ○ Address
              ○ Phone
                    │
                ⊂   ⊃
             ╱   │   ╲
    ┌──────────┐ ┌──────────┐ ┌──────────┐
    │ EMPLOYEE │ │ STUDENT  │ │ CUSTOMER │
    └──────────┘ └──────────┘ └──────────┘
    ○ EmpID      ○ StudentID  ○ CustomerID
    ○ Salary     ○ Major      ○ CreditLimit
```

**Benefits:**
- ✅ Reduced redundancy
- ✅ Common attributes in one place
- ✅ Easier maintenance
- ✅ Consistent data

---

#### Example 2: Generalizing Shape

**Scenario**: Different shapes with common properties

**Before Generalization:**
```
┌──────────┐   ┌──────────┐   ┌──────────┐
│ CIRCLE   │   │ RECTANGLE│   │ TRIANGLE │
└──────────┘   └──────────┘   └──────────┘
○ Color        ○ Color        ○ Color
○ Position     ○ Position     ○ Position
○ LineWidth    ○ LineWidth    ○ LineWidth
○ Radius       ○ Length       ○ Base
               ○ Width        ○ Height
```

**After Generalization:**
```
              ┌────────────┐
              │   SHAPE    │
              └────────────┘
              ○ ShapeID (PK)
              ○ Color
              ○ Position
              ○ LineWidth
                    │
                ⊂   ⊃
             ╱   │   ╲
    ┌──────────┐ ┌──────────┐ ┌──────────┐
    │ CIRCLE   │ │ RECTANGLE│ │ TRIANGLE │
    └──────────┘ └──────────┘ └──────────┘
    ○ Radius     ○ Length     ○ Base
                 ○ Width      ○ Height
```

---

### 3. Constraints in Specialization/Generalization

#### A. Disjoint vs Overlapping Constraint

**Disjoint Constraint (Exclusive) - Symbol: d**
- An entity can belong to AT MOST ONE subclass
- Subclasses are mutually exclusive
- Example: A person can be either Employee OR Student OR Customer (not multiple)

**Notation:**
```
        ┌─────────┐
        │ PERSON  │
        └────┬────┘
             │
          ⊂ d ⊃  ← 'd' means disjoint
         ╱   │   ╲
    ┌────┐ ┌────┐ ┌────┐
    │EMP │ │STUD│ │CUST│
    └────┘ └────┘ └────┘
```

**Implementation:**
```sql
-- Use single discriminator column
CREATE TABLE Persons (
    PersonID INT PRIMARY KEY,
    Name VARCHAR(100),
    PersonType VARCHAR(20), -- Only ONE value: 'Employee', 'Student', or 'Customer'
    CHECK (PersonType IN ('Employee', 'Student', 'Customer'))
);
```

---

**Overlapping Constraint (Non-exclusive) - Symbol: o**
- An entity can belong to MULTIPLE subclasses simultaneously
- Subclasses are NOT mutually exclusive
- Example: A person can be both Employee AND Student

**Notation:**
```
        ┌─────────┐
        │ PERSON  │
        └────┬────┘
             │
          ⊂ o ⊃  ← 'o' means overlapping
         ╱   │   ╲
    ┌────┐ ┌────┐ ┌────┐
    │EMP │ │STUD│ │CUST│
    └────┘ └────┘ └────┘
```

**Real-World Example:**
- John is an Employee (works as TA) AND Student (pursuing PhD)
- Mary is an Employee (professor) AND Customer (buys books from university store)

**Implementation:**
```sql
-- Method 1: Multiple boolean flags
CREATE TABLE Persons (
    PersonID INT PRIMARY KEY,
    Name VARCHAR(100),
    IsEmployee BOOLEAN DEFAULT FALSE,
    IsStudent BOOLEAN DEFAULT FALSE,
    IsCustomer BOOLEAN DEFAULT FALSE
);

-- Method 2: Separate linking (most flexible)
CREATE TABLE Persons (
    PersonID INT PRIMARY KEY,
    Name VARCHAR(100),
    DOB DATE
);

CREATE TABLE Employees (
    PersonID INT PRIMARY KEY,
    EmpID VARCHAR(20),
    Salary DECIMAL(10,2),
    FOREIGN KEY (PersonID) REFERENCES Persons(PersonID)
);

CREATE TABLE Students (
    PersonID INT PRIMARY KEY,
    StudentID VARCHAR(20),
    Major VARCHAR(50),
    FOREIGN KEY (PersonID) REFERENCES Persons(PersonID)
);

-- John can exist in both Employees AND Students tables
INSERT INTO Persons VALUES (1, 'John Doe', '1995-03-10');
INSERT INTO Employees VALUES (1, 'E100', 30000);
INSERT INTO Students VALUES (1, 'S500', 'PhD CS');
```

---

#### B. Total vs Partial Constraint

**Total Participation (Mandatory) - Symbol: t or double line**
- Every entity in superclass MUST belong to at least one subclass
- No entity exists only in superclass
- Example: Every Account must be either Savings OR Checking

**Notation:**
```
        ┌─────────┐
        │ ACCOUNT │
        └────┬────┘
             ║
          ⊂ t ⊃  ← 't' means total (or use double line)
         ╱   │   ╲
    ┌────────┐ ┌─────────┐
    │SAVINGS │ │CHECKING │
    └────────┘ └─────────┘
```

**Meaning**: Every account MUST be specialized (no generic accounts)

**Implementation:**
```sql
-- Ensure every Account has a corresponding entry in subclass
CREATE TABLE Accounts (
    AccountNo VARCHAR(20) PRIMARY KEY,
    Balance DECIMAL(12,2),
    AccountType VARCHAR(20) NOT NULL, -- NOT NULL ensures total
    CHECK (AccountType IN ('Savings', 'Checking'))
);

-- Trigger to enforce total participation
CREATE TRIGGER enforce_total_specialization
AFTER INSERT ON Accounts
FOR EACH ROW
BEGIN
    IF NEW.AccountType = 'Savings' AND 
       NOT EXISTS (SELECT 1 FROM SavingsAccounts WHERE AccountNo = NEW.AccountNo)
    THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Savings account must exist in SavingsAccounts table';
    END IF;
END;
```

---

**Partial Participation (Optional) - Symbol: p or single line**
- NOT every entity in superclass needs to belong to a subclass
- Some entities can exist only in superclass
- Example: A Vehicle can be Car, Truck, Bus, OR just a generic vehicle

**Notation:**
```
        ┌─────────┐
        │ VEHICLE │
        └────┬────┘
             │
          ⊂ p ⊃  ← 'p' means partial
         ╱   │   ╲
    ┌─────┐ ┌──────┐ ┌─────┐
    │ CAR │ │TRUCK │ │ BUS │
    └─────┘ └──────┘ └─────┘
```

**Meaning**: Some vehicles might not fall into Car, Truck, or Bus (e.g., Motorcycle)

**Implementation:**
```sql
CREATE TABLE Vehicles (
    VehicleID INT PRIMARY KEY,
    Brand VARCHAR(50),
    Model VARCHAR(50),
    VehicleType VARCHAR(20) -- Can be NULL (partial participation)
);

-- VehicleType can be NULL or not match any subclass
```

---

#### Constraint Combinations

| Combination | Symbol | Meaning | Example |
|-------------|--------|---------|---------|
| **Disjoint, Total** | d, t | Must be in exactly ONE subclass | Account: Savings XOR Checking |
| **Disjoint, Partial** | d, p | Can be in at most ONE subclass or none | Vehicle: Car XOR Truck XOR Bus OR none |
| **Overlapping, Total** | o, t | Must be in at least ONE subclass, can be in multiple | Person: Employee AND/OR Student |
| **Overlapping, Partial** | o, p | Can be in multiple subclasses or none | Person: Can be Employee, Student, both, or neither |

---

### 4. Aggregation

**Definition**: Treating a relationship as a higher-level entity to participate in other relationships

**When Needed**: When a relationship itself needs to participate in another relationship

**Problem Scenario:**
```
EMPLOYEE ─── WORKS_ON ─── PROJECT

Now we want to track: Which MANAGER supervises which (Employee, Project) pair?
```

**Solution with Aggregation:**
```
                    ┌─────────────────────────┐
                    │                         │
┌──────────┐        │    ┌─────────┐         │        ┌─────────┐
│ EMPLOYEE │────────┼───│ WORKS_ON│─────────┼───────│ PROJECT │
└──────────┘        │    └─────────┘         │        └─────────┘
                    │                         │
                    └───────────┬─────────────┘
                                │ ← Aggregation (treat relationship as entity)
                                │
                          ┌───────────┐
                          │ SUPERVISES│
                          └───────────┘
                                │
                                │
                          ┌──────────┐
                          │ MANAGER  │
                          └──────────┘
```

**Explanation:**
- WORKS_ON (Employee-Project relationship) is treated as an entity
- MANAGER supervises the entire (Employee, Project) assignment
- Cannot be modeled without aggregation

---

#### Example: Project Management System

**Scenario**: 
- Employees work on projects
- Managers supervise specific (employee, project) assignments
- Each assignment has evaluation score given by manager

**ER Diagram:**
```
┌──────────┐                           ┌─────────┐
│ EMPLOYEE │                           │ PROJECT │
└──────────┘                           └─────────┘
○ EmpID                                ○ ProjectID
○ Name                                 ○ ProjectName
     │                                      │
     │          ┌──────────┐               │
     └──────────│WORKS_ON  │───────────────┘
                └──────────┘
                ○ StartDate
                ○ HoursPerWeek
                      │
      ┌───────────────┴───────────────┐ ← Aggregation
      │    Assignment Relationship    │
      └───────────┬───────────────────┘
                  │
            ┌──────────┐
            │SUPERVISES│
            └──────────┘
            ○ EvaluationScore
            ○ SupervisionDate
                  │
            ┌──────────┐
            │ MANAGER  │
            └──────────┘
            ○ ManagerID
            ○ Name
```

**SQL Implementation:**
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    Department VARCHAR(50)
);

CREATE TABLE Projects (
    ProjectID INT PRIMARY KEY,
    ProjectName VARCHAR(100),
    Budget DECIMAL(12,2)
);

CREATE TABLE Managers (
    ManagerID INT PRIMARY KEY,
    Name VARCHAR(100),
    Department VARCHAR(50)
);

-- Base relationship (what we're aggregating)
CREATE TABLE Assignments (
    EmpID INT,
    ProjectID INT,
    StartDate DATE,
    HoursPerWeek INT,
    PRIMARY KEY (EmpID, ProjectID),
    FOREIGN KEY (EmpID) REFERENCES Employees(EmpID),
    FOREIGN KEY (ProjectID) REFERENCES Projects(ProjectID)
);

-- Relationship involving the aggregation
CREATE TABLE Supervisions (
    ManagerID INT,
    EmpID INT,
    ProjectID INT,
    EvaluationScore INT,
    SupervisionDate DATE,
    Comments TEXT,
    PRIMARY KEY (ManagerID, EmpID, ProjectID),
    FOREIGN KEY (ManagerID) REFERENCES Managers(ManagerID),
    FOREIGN KEY (EmpID, ProjectID) REFERENCES Assignments(EmpID, ProjectID)
    -- This FK references the entire relationship (aggregation)
);

-- Sample data
INSERT INTO Employees VALUES (1, 'Alice', 'IT');
INSERT INTO Projects VALUES (101, 'Website Redesign', 50000);
INSERT INTO Managers VALUES (5, 'Bob', 'IT');

INSERT INTO Assignments VALUES (1, 101, '2025-01-01', 20);
INSERT INTO Supervisions VALUES (5, 1, 101, 85, '2025-02-01', 'Good progress');

-- Query: Get all assignments supervised by a manager
SELECT m.Name AS Manager, e.Name AS Employee, p.ProjectName, s.EvaluationScore
FROM Supervisions s
JOIN Managers m ON s.ManagerID = m.ManagerID
JOIN Employees e ON s.EmpID = e.EmpID
JOIN Projects p ON s.ProjectID = p.ProjectID;
```

---

#### Example 2: Course Registration with Approval

**Scenario:**
- Students enroll in courses
- Advisors approve specific (student, course) enrollments

```
STUDENT ─── ENROLLS ─── COURSE
              │
              │ (Aggregation)
              │
         ┌─────────┐
         │APPROVES │
         └─────────┘
              │
         ┌─────────┐
         │ ADVISOR │
         └─────────┘
```

**SQL:**
```sql
CREATE TABLE Enrollments (
    StudentID INT,
    CourseID VARCHAR(10),
    EnrollDate DATE,
    PRIMARY KEY (StudentID, CourseID),
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID),
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)
);

CREATE TABLE Approvals (
    AdvisorID INT,
    StudentID INT,
    CourseID VARCHAR(10),
    ApprovalDate DATE,
    Status VARCHAR(20), -- 'Approved', 'Rejected', 'Pending'
    PRIMARY KEY (AdvisorID, StudentID, CourseID),
    FOREIGN KEY (AdvisorID) REFERENCES Advisors(AdvisorID),
    FOREIGN KEY (StudentID, CourseID) REFERENCES Enrollments(StudentID, CourseID)
);
```

---

### 5. Multiple Inheritance

**Definition**: A subclass inherits properties from multiple superclasses

**Example: Teaching Assistant**

```
    ┌──────────┐         ┌─────────┐
    │ EMPLOYEE │         │ STUDENT │
    └──────────┘         └─────────┘
    ○ EmpID              ○ StudentID
    ○ Salary             ○ Major
         ╲                  ╱
          ╲                ╱
           ╲              ╱
            ╲            ╱
         ┌────────────────┐
         │TEACHING_ASSISTANT│
         └────────────────┘
         (Inherits from both Employee and Student)
```

**Implementation:**
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    Salary DECIMAL(10,2)
);

CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(100),
    Major VARCHAR(50),
    GPA DECIMAL(3,2)
);

CREATE TABLE TeachingAssistants (
    TAID INT PRIMARY KEY,
    EmpID INT,
    StudentID INT,
    CourseID VARCHAR(10),
    OfficeHours VARCHAR(100),
    FOREIGN KEY (EmpID) REFERENCES Employees(EmpID),
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID)
);

-- John is both an employee and a student
INSERT INTO Employees VALUES (100, 'John Doe', 25000);
INSERT INTO Students VALUES (500, 'John Doe', 'Computer Science', 3.85);
INSERT INTO TeachingAssistants VALUES (1, 100, 500, 'CS101', 'Mon 2-4pm');
```

---

### Extended ER Diagram Symbols Summary

| Concept | Symbol | Description |
|---------|--------|-------------|
| **Specialization/Generalization** | ⊂ ⊃ or ∪ | IS-A hierarchy |
| **Disjoint** | d | Entity in at most one subclass |
| **Overlapping** | o | Entity can be in multiple subclasses |
| **Total** | t or ═══ | Every superclass entity must be in subclass |
| **Partial** | p or ─── | Superclass entity may not be in any subclass |
| **Aggregation** | Dotted box around relationship | Treat relationship as entity |

---

### Complete Example: University EER Diagram

```
                    ┌──────────┐
                    │  PERSON  │
                    └──────────┘
                    ○ PersonID (PK)
                    ○ Name
                    ○ DOB
                    ○ Address
                          │
                      ⊂ o/p ⊃  (Overlapping, Partial)
                   ╱      │      ╲
          ┌─────────┐  ┌────────┐  ┌─────────┐
          │ STUDENT │  │FACULTY │  │  STAFF  │
          └─────────┘  └────────┘  └─────────┘
          ○ StudentID  ○ FacultyID ○ StaffID
          ○ Major      ○ Rank      ○ JobTitle
               │            │
               │            │
          ENROLLS      TEACHES
               │            │
          ┌────────┐        │
          │ COURSE │────────┘
          └────────┘
          ○ CourseID
          ○ CourseName
                │
                │ (Aggregation)
                │
           ┌─────────┐
           │ ASSIGNS │
           └─────────┘
                │
           ┌──────────┐
           │DEPARTMENT│
           └──────────┘
```

---

### Comparison: Basic ER vs Extended ER

| Feature | Basic ER | Extended ER |
|---------|----------|-------------|
| **Entities** | Yes | Yes |
| **Attributes** | Yes | Yes |
| **Relationships** | Yes | Yes |
| **Generalization** | No | Yes |
| **Specialization** | No | Yes |
| **Inheritance** | No | Yes |
| **Aggregation** | No | Yes |
| **Constraints** | Basic | Disjoint/Overlapping, Total/Partial |
| **Complexity** | Simple | Can handle complex scenarios |
| **Use Case** | Simple databases | Enterprise-level systems |

---

### When to Use Extended ER Features

**Use Specialization/Generalization when:**
- ✅ Entities share many common attributes
- ✅ Need to represent subtypes with unique properties
- ✅ Want to reduce redundancy
- ✅ Have clear IS-A relationships

**Use Aggregation when:**
- ✅ A relationship needs to participate in another relationship
- ✅ Need to add attributes to relationship results
- ✅ Model complex ternary or higher relationships

**Use Multiple Inheritance when:**
- ✅ Entity naturally belongs to multiple categories
- ✅ Inherits properties from multiple sources
- ⚠️ Use carefully (can be complex to implement)

---

### Key Takeaways: Extended ER

1. **Specialization** = Top-down (divide entity into specialized subclasses)
2. **Generalization** = Bottom-up (combine entities into general superclass)
3. **Disjoint (d)** = Entity in at most ONE subclass
4. **Overlapping (o)** = Entity can be in MULTIPLE subclasses
5. **Total (t)** = Every superclass entity MUST be in subclass
6. **Partial (p)** = Superclass entity MAY not be in any subclass
7. **Aggregation** = Treat relationship as entity for further relationships
8. **Inheritance** = Subclasses inherit superclass properties
9. **Implementation** = Superclass + Subclass tables (most common)
10. **Use when** = Complex hierarchies, overlapping categories, relationship dependencies

---

### 2. Relational Model

**Most widely used data model** (Oracle, MySQL, PostgreSQL, SQL Server)

#### Key Concepts

**Relation (Table):**
- Data organized in two-dimensional tables
- Each table represents an entity or relationship
- Tables consist of rows and columns

**Tuple (Row/Record):**
- Single entry in a table
- Represents one instance of an entity
- Example: One student's complete record

**Attribute (Column/Field):**
- Property of the entity
- Has a name and data type
- Example: Name, Age, Email

**Domain:**
- Set of allowed values for an attribute
- Example: Age domain = {0, 1, 2, ..., 120}
- Example: Grade domain = {'A', 'B', 'C', 'D', 'F'}

---

#### Relational Model Structure

**Example: Students Table**

```
┌───────────┬──────────────┬───────────────────┬────────┬──────┐
│ StudentID │    Name      │      Email        │ DeptID │ GPA  │
├───────────┼──────────────┼───────────────────┼────────┼──────┤
│   101     │ John Doe     │ john@uni.edu      │   1    │ 3.75 │ ← Tuple (Row)
│   102     │ Jane Smith   │ jane@uni.edu      │   2    │ 3.90 │
│   103     │ Bob Wilson   │ bob@uni.edu       │   1    │ 3.50 │
└───────────┴──────────────┴───────────────────┴────────┴──────┘
     ↑           ↑                ↑               ↑        ↑
  Attribute  Attribute        Attribute      Attribute Attribute
  (Column)   (Column)         (Column)       (Column)  (Column)
  
  ← Relation/Table Name: Students
  ← Degree (Number of Attributes): 5
  ← Cardinality (Number of Tuples): 3
```

---

#### Properties of Relations

1. **No Duplicate Tuples**: Each row is unique
2. **Atomic Values**: Each cell contains single, indivisible value
3. **No Row Order**: Tuples are not ordered
4. **No Column Order**: Attributes are identified by name, not position
5. **Each Attribute Has Unique Name** within a relation
6. **All Values in a Column Are of Same Type**

---

#### Relational Model Keys (Detailed)

**Definition**: A key is an attribute or set of attributes that uniquely identifies a tuple (row) in a relation (table) or establishes relationships between tables.

**Purpose of Keys:**
- ✅ Uniquely identify records
- ✅ Establish relationships between tables
- ✅ Ensure data integrity
- ✅ Enforce constraints
- ✅ Optimize query performance
- ✅ Prevent duplicate records

---

##### 1. Primary Key (PK)

**Definition**: A column or set of columns that uniquely identifies each row in a table

**Characteristics:**
- ✅ Must be **UNIQUE** (no duplicates)
- ✅ Must be **NOT NULL** (every row must have a value)
- ✅ Only **ONE** primary key per table
- ✅ Cannot be modified frequently (should be stable)
- ✅ Should be minimal (fewest columns necessary)

**Example 1: Single Column Primary Key**
```sql
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,        -- Primary Key
    Name VARCHAR(100),
    Email VARCHAR(100),
    Major VARCHAR(50)
);

-- Sample Data:
-- StudentID | Name      | Email           | Major
-- 101       | John Doe  | john@uni.edu    | CS
-- 102       | Jane      | jane@uni.edu    | Math
-- 103       | Bob       | bob@uni.edu     | CS
```

**Example 2: Composite Primary Key** (Multiple columns)
```sql
CREATE TABLE Enrollments (
    StudentID INT,
    CourseID VARCHAR(10),
    EnrollDate DATE,
    Grade CHAR(2),
    PRIMARY KEY (StudentID, CourseID),  -- Composite Primary Key
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID),
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)
);

-- ✓ (101, CS101) is unique
-- ✓ (101, MATH201) is unique
-- ✗ Cannot insert another (101, CS101)
```

**Types of Primary Keys:**

**Natural Key**: Uses existing data attribute
```sql
CREATE TABLE Books (
    ISBN VARCHAR(13) PRIMARY KEY,  -- Natural key (real-world identifier)
    Title VARCHAR(200),
    Author VARCHAR(100)
);
```

**Surrogate Key**: Artificial identifier created for the table
```sql
CREATE TABLE Books (
    BookID INT AUTO_INCREMENT PRIMARY KEY,  -- Surrogate key (system-generated)
    ISBN VARCHAR(13),
    Title VARCHAR(200),
    Author VARCHAR(100)
);
```

**Best Practices:**
- ✅ Use INT or BIGINT for performance
- ✅ Consider auto-increment for simplicity
- ✅ Keep it simple (single column when possible)
- ✅ Choose immutable attributes (don't change over time)
- ❌ Avoid using email (can change)
- ❌ Avoid SSN/phone (privacy concerns, can change)

---

##### 2. Foreign Key (FK)

**Definition**: A column (or set of columns) that references the primary key of another table, establishing a relationship between tables

**Characteristics:**
- ✅ Creates relationships between tables (referential integrity)
- ✅ Can be **NULL** (unless specified NOT NULL)
- ✅ Can have **duplicate values**
- ✅ Multiple foreign keys allowed in a table
- ✅ Must reference an existing primary key value

**Example: One-to-Many Relationship**
```sql
-- Parent Table
CREATE TABLE Departments (
    DeptID INT PRIMARY KEY,
    DeptName VARCHAR(100),
    Location VARCHAR(100)
);

-- Child Table
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    Salary DECIMAL(10,2),
    DeptID INT,                    -- Foreign Key
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
);

-- Sample Data:
-- Departments:
-- DeptID | DeptName   | Location
-- 1      | IT         | Building A
-- 2      | HR         | Building B

-- Employees:
-- EmpID | Name  | Salary | DeptID (FK)
-- 101   | John  | 75000  | 1        ← References Dept 1
-- 102   | Jane  | 80000  | 1        ← References Dept 1
-- 103   | Bob   | 65000  | 2        ← References Dept 2
```

**Referential Integrity Actions:**

```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    DeptID INT,
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
        ON DELETE CASCADE           -- Delete employees when dept deleted
        ON UPDATE CASCADE           -- Update EmpID if DeptID changes
);
```

**ON DELETE/UPDATE Options:**

| Action | Behavior | Use Case |
|--------|----------|----------|
| **CASCADE** | Delete/update child rows when parent deleted/updated | Orders deleted when Customer deleted |
| **SET NULL** | Set FK to NULL when parent deleted/updated | Set DeptID to NULL when Dept deleted |
| **SET DEFAULT** | Set FK to default value | Set to "Unassigned" department |
| **RESTRICT** | Prevent deletion/update if children exist | Can't delete Dept if Employees exist |
| **NO ACTION** | Same as RESTRICT | Default behavior |

---

##### 3. Candidate Key

**Definition**: A set of attributes that can uniquely identify a tuple. A table can have multiple candidate keys, and one is chosen as the primary key.

**Characteristics:**
- ✅ Must be **UNIQUE**
- ✅ Must be **NOT NULL**
- ✅ **Minimal** (no redundant attributes)
- ✅ Multiple candidate keys possible per table
- ✅ One candidate key becomes the primary key

**Example:**
```sql
CREATE TABLE Employees (
    EmpID INT,              -- Candidate Key 1
    Email VARCHAR(100),     -- Candidate Key 2
    SSN VARCHAR(11),        -- Candidate Key 3
    Name VARCHAR(100),
    Phone VARCHAR(15)
);

-- All three can uniquely identify an employee:
-- EmpID: 101, 102, 103 (unique)
-- Email: john@company.com, jane@company.com (unique)
-- SSN: 123-45-6789, 987-65-4321 (unique)

-- Choose one as Primary Key (typically EmpID):
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,        -- Chosen as Primary Key
    Email VARCHAR(100) UNIQUE,    -- Alternate Key
    SSN VARCHAR(11) UNIQUE,       -- Alternate Key
    Name VARCHAR(100),
    Phone VARCHAR(15)
);
```

**Composite Candidate Key Example:**
```sql
CREATE TABLE FlightBookings (
    BookingID INT,                      -- Candidate Key 1
    PassengerName VARCHAR(100),
    FlightNumber VARCHAR(10),
    SeatNumber VARCHAR(5),
    -- (FlightNumber, SeatNumber)      -- Candidate Key 2 (composite)
    PRIMARY KEY (BookingID),
    UNIQUE (FlightNumber, SeatNumber)  -- Alternate key
);
```

---

##### 4. Alternate Key (Secondary Key)

**Definition**: Candidate keys that are NOT chosen as the primary key

**Characteristics:**
- ✅ All properties of candidate key
- ✅ Must be UNIQUE
- ✅ Can be used for lookups
- ✅ Implemented using UNIQUE constraint

**Example:**
```sql
CREATE TABLE Users (
    UserID INT PRIMARY KEY,           -- Primary Key
    Username VARCHAR(50) UNIQUE,      -- Alternate Key 1
    Email VARCHAR(100) UNIQUE,        -- Alternate Key 2
    Phone VARCHAR(15) UNIQUE,         -- Alternate Key 3
    Name VARCHAR(100)
);

-- Can query by any key:
SELECT * FROM Users WHERE UserID = 123;              -- Primary key
SELECT * FROM Users WHERE Username = 'john_doe';     -- Alternate key
SELECT * FROM Users WHERE Email = 'john@example.com'; -- Alternate key
```

---

##### 5. Super Key

**Definition**: A set of one or more attributes that can uniquely identify a tuple. May contain additional attributes beyond what's necessary.

**Characteristics:**
- ✅ Uniquely identifies tuples
- ❌ May contain redundant attributes (not minimal)
- ✅ Every candidate key is a super key
- ❌ Not every super key is a candidate key

**Example:**
```sql
-- Table: Students (StudentID, Email, Name, Phone)

-- Super Keys (all can uniquely identify):
{StudentID}                         -- Minimal (Candidate Key)
{Email}                             -- Minimal (Candidate Key)
{StudentID, Name}                   -- NOT minimal (Name is redundant)
{StudentID, Email}                  -- NOT minimal (both unique individually)
{StudentID, Name, Phone}            -- NOT minimal (extra attributes)
{Email, Name}                       -- NOT minimal
{StudentID, Email, Name, Phone}     -- NOT minimal (all attributes)

-- Candidate Keys (minimal super keys):
{StudentID}
{Email}
```

**Visual Hierarchy:**
```
┌─────────────────────────────────────┐
│         All Super Keys              │
│                                     │
│  ┌───────────────────────────────┐  │
│  │    Candidate Keys             │  │
│  │                               │  │
│  │  ┌─────────────────────────┐  │  │
│  │  │    Primary Key          │  │  │
│  │  │     (One chosen)        │  │  │
│  │  └─────────────────────────┘  │  │
│  │                               │  │
│  │  Alternate Keys               │  │
│  │  (Other candidate keys)       │  │
│  └───────────────────────────────┘  │
│                                     │
│  Other Super Keys                   │
│  (With redundant attributes)        │
└─────────────────────────────────────┘
```

---

##### 6. Composite Key (Compound Key)

**Definition**: A primary key composed of two or more columns that together uniquely identify a record

**When to Use:**
- No single column can uniquely identify a record
- Represents many-to-many relationships
- Natural combinations form unique identifiers

**Example 1: Enrollment (Many-to-Many)**
```sql
CREATE TABLE Enrollments (
    StudentID INT,
    CourseID VARCHAR(10),
    EnrollDate DATE,
    Grade CHAR(2),
    PRIMARY KEY (StudentID, CourseID),  -- Composite Key
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID),
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)
);

-- Student 101 in CS101 ✓
-- Student 101 in MATH201 ✓
-- Student 101 in CS101 again ✗ (duplicate composite key)
```

**Example 2: Order Items**
```sql
CREATE TABLE OrderItems (
    OrderID INT,
    ProductID INT,
    Quantity INT,
    Price DECIMAL(10,2),
    PRIMARY KEY (OrderID, ProductID),   -- Composite Key
    FOREIGN KEY (OrderID) REFERENCES Orders(OrderID),
    FOREIGN KEY (ProductID) REFERENCES Products(ProductID)
);
```

**Example 3: Time Series Data**
```sql
CREATE TABLE SensorReadings (
    SensorID INT,
    Timestamp DATETIME,
    Temperature DECIMAL(5,2),
    Humidity DECIMAL(5,2),
    PRIMARY KEY (SensorID, Timestamp),  -- Composite Key
    FOREIGN KEY (SensorID) REFERENCES Sensors(SensorID)
);
```

---

##### 7. Unique Key

**Definition**: Ensures all values in a column (or combination of columns) are unique across the table

**Characteristics:**
- ✅ Must be UNIQUE
- ✅ Can be NULL (unlike primary key)
- ✅ Multiple NULL values allowed
- ✅ Multiple unique keys per table
- ✅ Can be used as alternate keys

**Example:**
```sql
CREATE TABLE Users (
    UserID INT PRIMARY KEY,
    Username VARCHAR(50) UNIQUE,      -- Unique Key 1
    Email VARCHAR(100) UNIQUE,        -- Unique Key 2
    Phone VARCHAR(15) UNIQUE,         -- Unique Key 3
    Name VARCHAR(100)
);

-- Valid Data:
-- UserID | Username  | Email            | Phone       | Name
-- 1      | john_doe  | john@email.com   | 555-0001    | John
-- 2      | jane_doe  | jane@email.com   | 555-0002    | Jane
-- 3      | bob_smith | bob@email.com    | NULL        | Bob
-- 4      | alice     | alice@email.com  | NULL        | Alice

-- ✓ Multiple NULL phones allowed (NULL != NULL in SQL)
-- ✗ Cannot insert another 'john_doe' username
```

**Comparison: Primary Key vs Unique Key**

| Feature | Primary Key | Unique Key |
|---------|-------------|------------|
| **Uniqueness** | Yes | Yes |
| **NULL values** | Not allowed | Allowed |
| **Number per table** | Only 1 | Multiple |
| **Auto-indexed** | Yes | Yes |
| **Can be FK reference** | Yes | Yes (less common) |
| **Purpose** | Main identifier | Alternate identifier |

---

##### 8. Surrogate Key

**Definition**: An artificial key created solely to uniquely identify records (not derived from application data)

**Characteristics:**
- ✅ System-generated (auto-increment, UUID)
- ✅ No business meaning
- ✅ Never changes
- ✅ Guaranteed unique
- ✅ Simple (usually single column)

**Example with Auto-Increment:**
```sql
CREATE TABLE Customers (
    CustomerID INT AUTO_INCREMENT PRIMARY KEY,  -- Surrogate key
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    Email VARCHAR(100),
    Phone VARCHAR(15)
);

-- CustomerID automatically assigned: 1, 2, 3, ...
```

**Example with UUID:**
```sql
CREATE TABLE Orders (
    OrderID VARCHAR(36) PRIMARY KEY DEFAULT (UUID()),  -- Surrogate key (UUID)
    CustomerID INT,
    OrderDate DATETIME,
    TotalAmount DECIMAL(10,2),
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
);

-- OrderID: '550e8400-e29b-41d4-a716-446655440000'
```

**Advantages:**
- ✅ Simple, small, efficient
- ✅ Never changes (stable)
- ✅ No privacy concerns
- ✅ Easy to reference

**Disadvantages:**
- ❌ No business meaning
- ❌ Need joins to get meaningful data
- ❌ Extra column overhead

---

##### 9. Natural Key

**Definition**: A key derived from actual data attributes that naturally exist in the business domain

**Characteristics:**
- ✅ Has business meaning
- ✅ Already exists in data
- ✅ Recognizable by users
- ❌ May change over time
- ❌ May be complex (multiple columns)

**Examples:**

**ISBN for Books:**
```sql
CREATE TABLE Books (
    ISBN VARCHAR(13) PRIMARY KEY,     -- Natural key
    Title VARCHAR(200),
    Author VARCHAR(100),
    PublishYear INT
);
```

**Email for Users:**
```sql
CREATE TABLE Users (
    Email VARCHAR(100) PRIMARY KEY,   -- Natural key
    Name VARCHAR(100),
    JoinDate DATE
);
```

**Social Security Number:**
```sql
CREATE TABLE Citizens (
    SSN VARCHAR(11) PRIMARY KEY,      -- Natural key
    Name VARCHAR(100),
    DOB DATE,
    Address VARCHAR(200)
);
```

**Best Practice:** Use surrogate key as primary key, natural key as unique key
```sql
CREATE TABLE Users (
    UserID INT AUTO_INCREMENT PRIMARY KEY,  -- Surrogate (PK)
    Email VARCHAR(100) UNIQUE,              -- Natural (Unique)
    Name VARCHAR(100)
);
```

---

#### Key Selection Guidelines

**Choosing Primary Key:**

| Scenario | Recommended Key | Example |
|----------|----------------|---------|
| **Simple entity** | Surrogate key (auto-increment) | `UserID INT AUTO_INCREMENT` |
| **Natural unique identifier exists** | Natural key (if stable) | `ISBN VARCHAR(13)` |
| **Many-to-many junction table** | Composite key | `(StudentID, CourseID)` |
| **Distributed system** | UUID | `UUID VARCHAR(36)` |
| **Temporal data** | Composite with timestamp | `(SensorID, Timestamp)` |

**Decision Tree:**
```
Does a natural unique identifier exist?
├─ Yes
│  ├─ Is it stable (never changes)?
│  │  ├─ Yes → Use Natural Key
│  │  └─ No → Use Surrogate Key + Natural as Unique
│  └─ Is it complex (multiple columns)?
│     ├─ Yes → Use Surrogate Key
│     └─ No → Consider Natural Key
└─ No → Use Surrogate Key
```

---

#### Summary Table: All Key Types

| Key Type | Unique? | NULL? | Count per Table | Purpose |
|----------|---------|-------|----------------|---------|
| **Primary Key** | ✅ Yes | ❌ No | 1 | Main identifier |
| **Foreign Key** | ❌ No | ✅ Yes* | Many | Relationship |
| **Candidate Key** | ✅ Yes | ❌ No | Many | Potential PK |
| **Alternate Key** | ✅ Yes | ❌ No | Many | Non-chosen candidates |
| **Super Key** | ✅ Yes | ❌ No | Many | Any unique set |
| **Composite Key** | ✅ Yes | ❌ No | Many | Multi-column PK |
| **Unique Key** | ✅ Yes | ✅ Yes | Many | Alternate identifier |
| **Surrogate Key** | ✅ Yes | ❌ No | 1 | Artificial PK |
| **Natural Key** | ✅ Yes | ❌ No | 1 | Business identifier |

*Can be NOT NULL if specified

---

#### Real-World Example: E-Commerce Database

```sql
-- Products (Surrogate + Natural)
CREATE TABLE Products (
    ProductID INT AUTO_INCREMENT PRIMARY KEY,  -- Surrogate
    SKU VARCHAR(50) UNIQUE,                    -- Natural (Alternate)
    ProductName VARCHAR(100),
    Price DECIMAL(10,2)
);

-- Customers (Surrogate + Natural)
CREATE TABLE Customers (
    CustomerID INT AUTO_INCREMENT PRIMARY KEY, -- Surrogate
    Email VARCHAR(100) UNIQUE,                 -- Natural (Alternate)
    Name VARCHAR(100),
    Phone VARCHAR(15)
);

-- Orders (Surrogate + FK)
CREATE TABLE Orders (
    OrderID INT AUTO_INCREMENT PRIMARY KEY,    -- Surrogate
    CustomerID INT NOT NULL,                   -- Foreign Key
    OrderDate DATETIME,
    TotalAmount DECIMAL(10,2),
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
        ON DELETE RESTRICT                     -- Can't delete customer with orders
);

-- OrderItems (Composite + FK)
CREATE TABLE OrderItems (
    OrderID INT,
    ProductID INT,
    Quantity INT,
    Price DECIMAL(10,2),
    PRIMARY KEY (OrderID, ProductID),          -- Composite Key
    FOREIGN KEY (OrderID) REFERENCES Orders(OrderID)
        ON DELETE CASCADE,                     -- Delete items when order deleted
    FOREIGN KEY (ProductID) REFERENCES Products(ProductID)
        ON DELETE RESTRICT                     -- Can't delete product in orders
);
```

---

#### Key Takeaways

1. **Primary Key**: Main unique identifier, NOT NULL, only one per table
2. **Foreign Key**: Links tables, creates relationships, enforential integrity
3. **Candidate Key**: All potential primary keys (unique + not null + minimal)
4. **Surrogate Key**: Artificial ID (auto-increment, UUID) - recommended for most cases
5. **Natural Key**: Real-world identifier - use as alternate key, not primary
6. **Composite Key**: Multiple columns form primary key - common in junction tables
7. **Unique Key**: Like primary key but allows NULL - use for alternate identifiers
8. **Super Key**: Any unique combination - includes candidate keys and more
9. **Alternate Key**: Candidate keys not chosen as primary key

**Best Practice Structure:**
```sql
CREATE TABLE EntityName (
    ID INT AUTO_INCREMENT PRIMARY KEY,         -- Surrogate (PK)
    NaturalIdentifier VARCHAR(50) UNIQUE,     -- Natural (Alternate)
    OtherAttribute VARCHAR(100),
    ForeignKeyID INT NOT NULL,                -- Foreign Key
    FOREIGN KEY (ForeignKeyID) REFERENCES OtherTable(ID)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);
```

---

#### Database Constraints (Detailed)

**Definition**: Constraints are rules enforced on data columns in a table to maintain accuracy, integrity, and reliability of the data in the database.

**Purpose:**
- ✅ Ensure data accuracy and consistency
- ✅ Enforce business rules at database level
- ✅ Prevent invalid data entry
- ✅ Maintain relationships between tables
- ✅ Improve data quality

---

### Types of Constraints

#### 1. NOT NULL Constraint

**Definition**: Ensures that a column cannot have NULL values

**Purpose:** Mandatory fields must always have a value

**Syntax:**
```sql
CREATE TABLE Employees (
    EmpID INT NOT NULL,
    Name VARCHAR(100) NOT NULL,
    Email VARCHAR(100) NOT NULL,
    Phone VARCHAR(15),           -- Can be NULL
    Salary DECIMAL(10,2) NOT NULL
);
```

**Example:**
```sql
-- Valid Insert:
INSERT INTO Employees VALUES (101, 'John Doe', 'john@email.com', '555-0001', 75000);
INSERT INTO Employees VALUES (102, 'Jane', 'jane@email.com', NULL, 80000);  -- Phone can be NULL

-- Invalid Insert:
INSERT INTO Employees VALUES (103, NULL, 'bob@email.com', '555-0002', 70000);
-- ERROR: Name cannot be NULL

INSERT INTO Employees VALUES (104, 'Alice', NULL, '555-0003', 65000);
-- ERROR: Email cannot be NULL
```

**Adding NOT NULL to Existing Column:**
```sql
-- First, update NULL values
UPDATE Employees SET Email = 'unknown@company.com' WHERE Email IS NULL;

-- Then add NOT NULL constraint
ALTER TABLE Employees
MODIFY Email VARCHAR(100) NOT NULL;
```

**Use Cases:**
- ✅ Employee must have a name
- ✅ Product must have a price
- ✅ Order must have an order date
- ✅ Student must have an ID

---

#### 2. UNIQUE Constraint

**Definition**: Ensures that all values in a column (or combination of columns) are distinct

**Purpose:** Prevent duplicate values, enforce uniqueness

**Syntax:**
```sql
CREATE TABLE Users (
    UserID INT PRIMARY KEY,
    Username VARCHAR(50) UNIQUE,     -- Single column unique
    Email VARCHAR(100) UNIQUE,
    Phone VARCHAR(15) UNIQUE,
    Name VARCHAR(100)
);
```

**Example:**
```sql
-- Valid Inserts:
INSERT INTO Users VALUES (1, 'john_doe', 'john@email.com', '555-0001', 'John');
INSERT INTO Users VALUES (2, 'jane_doe', 'jane@email.com', '555-0002', 'Jane');
INSERT INTO Users VALUES (3, 'bob', 'bob@email.com', NULL, 'Bob');  -- NULL allowed

-- Invalid Inserts:
INSERT INTO Users VALUES (4, 'john_doe', 'new@email.com', '555-0003', 'Johnny');
-- ERROR: Username 'john_doe' already exists

INSERT INTO Users VALUES (5, 'alice', 'john@email.com', '555-0004', 'Alice');
-- ERROR: Email 'john@email.com' already exists
```

**Composite UNIQUE Constraint:**
```sql
CREATE TABLE CourseEnrollments (
    EnrollmentID INT PRIMARY KEY,
    StudentID INT,
    CourseID VARCHAR(10),
    Semester VARCHAR(20),
    UNIQUE (StudentID, CourseID, Semester)  -- Combination must be unique
);

-- Valid:
INSERT INTO CourseEnrollments VALUES (1, 101, 'CS101', 'Fall 2025');
INSERT INTO CourseEnrollments VALUES (2, 101, 'CS102', 'Fall 2025');  -- Different course
INSERT INTO CourseEnrollments VALUES (3, 101, 'CS101', 'Spring 2026'); -- Different semester

-- Invalid:
INSERT INTO CourseEnrollments VALUES (4, 101, 'CS101', 'Fall 2025');
-- ERROR: Student 101 already enrolled in CS101 for Fall 2025
```

**Adding UNIQUE to Existing Table:**
```sql
ALTER TABLE Users
ADD CONSTRAINT uk_email UNIQUE (Email);

-- Named constraint (better for management)
ALTER TABLE Users
ADD CONSTRAINT uk_username UNIQUE (Username);
```

**Dropping UNIQUE Constraint:**
```sql
ALTER TABLE Users
DROP CONSTRAINT uk_email;

-- Or in MySQL:
ALTER TABLE Users
DROP INDEX uk_email;
```

**UNIQUE vs PRIMARY KEY:**

| Feature | UNIQUE | PRIMARY KEY |
|---------|--------|-------------|
| **Allows NULL** | Yes (multiple NULLs) | No |
| **Number per table** | Multiple | Only 1 |
| **Creates index** | Yes | Yes |
| **Purpose** | Alternate keys | Main identifier |

**Use Cases:**
- ✅ Email address (no duplicates)
- ✅ Username (unique login)
- ✅ Phone number
- ✅ SSN, passport number
- ✅ Product SKU

---

#### 3. PRIMARY KEY Constraint

**Definition**: Uniquely identifies each record in a table. Combination of UNIQUE + NOT NULL

**Characteristics:**
- ✅ Must be UNIQUE
- ✅ Must be NOT NULL
- ✅ Only ONE per table
- ✅ Automatically creates an index
- ✅ Can be referenced by foreign keys

**Syntax:**
```sql
-- Method 1: Column-level
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(100),
    Email VARCHAR(100)
);

-- Method 2: Table-level
CREATE TABLE Students (
    StudentID INT,
    Name VARCHAR(100),
    Email VARCHAR(100),
    PRIMARY KEY (StudentID)
);

-- Method 3: Named constraint
CREATE TABLE Students (
    StudentID INT,
    Name VARCHAR(100),
    PRIMARY KEY pk_student (StudentID)
);
```

**Composite Primary Key:**
```sql
CREATE TABLE Enrollments (
    StudentID INT,
    CourseID VARCHAR(10),
    EnrollDate DATE,
    Grade CHAR(2),
    PRIMARY KEY (StudentID, CourseID)
);
```

**Adding PRIMARY KEY to Existing Table:**
```sql
ALTER TABLE Students
ADD PRIMARY KEY (StudentID);

-- Or with name:
ALTER TABLE Students
ADD CONSTRAINT pk_student PRIMARY KEY (StudentID);
```

**Example:**
```sql
CREATE TABLE Products (
    ProductID INT PRIMARY KEY,
    ProductName VARCHAR(100),
    Price DECIMAL(10,2)
);

-- Valid:
INSERT INTO Products VALUES (1, 'Laptop', 999.99);
INSERT INTO Products VALUES (2, 'Mouse', 29.99);

-- Invalid - Duplicate PK:
INSERT INTO Products VALUES (1, 'Keyboard', 79.99);
-- ERROR: ProductID 1 already exists

-- Invalid - NULL PK:
INSERT INTO Products VALUES (NULL, 'Monitor', 299.99);
-- ERROR: Primary key cannot be NULL
```

**Use Cases:**
- ✅ Student ID, Employee ID
- ✅ Order number, Invoice number
- ✅ Product code
- ✅ Any unique identifier

---

#### 4. FOREIGN KEY Constraint

**Definition**: Links two tables together, establishing a parent-child relationship

**Purpose:** Maintain referential integrity between tables

**Syntax:**
```sql
CREATE TABLE Departments (
    DeptID INT PRIMARY KEY,
    DeptName VARCHAR(100)
);

CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    DeptID INT,
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
);
```

**With Referential Actions:**
```sql
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT,
    OrderDate DATE,
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);
```

**Composite Foreign Key:**
```sql
CREATE TABLE CourseGrades (
    StudentID INT,
    CourseID VARCHAR(10),
    Semester VARCHAR(20),
    Grade CHAR(2),
    FOREIGN KEY (StudentID, CourseID, Semester) 
        REFERENCES Enrollments(StudentID, CourseID, Semester)
);
```

**Example:**
```sql
-- Parent table
INSERT INTO Departments VALUES (1, 'IT');
INSERT INTO Departments VALUES (2, 'HR');

-- Valid child inserts:
INSERT INTO Employees VALUES (101, 'John', 1);   -- DeptID 1 exists
INSERT INTO Employees VALUES (102, 'Jane', 2);   -- DeptID 2 exists
INSERT INTO Employees VALUES (103, 'Bob', NULL); -- NULL allowed

-- Invalid child insert:
INSERT INTO Employees VALUES (104, 'Alice', 5);  -- DeptID 5 doesn't exist
-- ERROR: Foreign key constraint violation
```

*See "Referential Integrity Constraints" section below for detailed ON DELETE/UPDATE actions*

---

#### 5. CHECK Constraint

**Definition**: Ensures that values in a column satisfy a specific condition

**Purpose:** Enforce domain integrity, validate data ranges and patterns

**Syntax:**
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    Age INT CHECK (Age >= 18 AND Age <= 65),
    Salary DECIMAL(10,2) CHECK (Salary > 0),
    Email VARCHAR(100) CHECK (Email LIKE '%@%.%')
);
```

**Examples:**

**1. Range Check:**
```sql
CREATE TABLE Products (
    ProductID INT PRIMARY KEY,
    ProductName VARCHAR(100),
    Price DECIMAL(10,2) CHECK (Price > 0),
    Discount INT CHECK (Discount >= 0 AND Discount <= 100),
    Stock INT CHECK (Stock >= 0)
);

-- Valid:
INSERT INTO Products VALUES (1, 'Laptop', 999.99, 10, 50);

-- Invalid - Negative price:
INSERT INTO Products VALUES (2, 'Mouse', -29.99, 5, 100);
-- ERROR: Price must be > 0

-- Invalid - Discount > 100:
INSERT INTO Products VALUES (3, 'Keyboard', 79.99, 150, 20);
-- ERROR: Discount must be between 0 and 100
```

**2. Pattern Check:**
```sql
CREATE TABLE Users (
    UserID INT PRIMARY KEY,
    Username VARCHAR(50) CHECK (LENGTH(Username) >= 3),
    Email VARCHAR(100) CHECK (Email LIKE '%@%.%'),
    Phone VARCHAR(15) CHECK (Phone REGEXP '^[0-9]{10}$'),
    Status VARCHAR(20) CHECK (Status IN ('Active', 'Inactive', 'Suspended'))
);

-- Valid:
INSERT INTO Users VALUES (1, 'john_doe', 'john@email.com', '5551234567', 'Active');

-- Invalid - Username too short:
INSERT INTO Users VALUES (2, 'ab', 'ab@email.com', '5559876543', 'Active');
-- ERROR: Username must be at least 3 characters

-- Invalid - Invalid status:
INSERT INTO Users VALUES (3, 'alice', 'alice@email.com', '5555555555', 'Banned');
-- ERROR: Status must be Active, Inactive, or Suspended
```

**3. Date/Time Check:**
```sql
CREATE TABLE Events (
    EventID INT PRIMARY KEY,
    EventName VARCHAR(100),
    StartDate DATE,
    EndDate DATE,
    CHECK (EndDate >= StartDate),
    CHECK (StartDate >= CURRENT_DATE)
);

-- Valid:
INSERT INTO Events VALUES (1, 'Conference', '2025-12-01', '2025-12-03');

-- Invalid - End before start:
INSERT INTO Events VALUES (2, 'Meeting', '2025-12-10', '2025-12-05');
-- ERROR: EndDate must be >= StartDate

-- Invalid - Past date:
INSERT INTO Events VALUES (3, 'Workshop', '2025-01-01', '2025-01-05');
-- ERROR: StartDate must be in future
```

**4. Cross-Column Check:**
```sql
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    Quantity INT,
    UnitPrice DECIMAL(10,2),
    Discount DECIMAL(10,2),
    TotalPrice DECIMAL(10,2),
    CHECK (TotalPrice = (Quantity * UnitPrice) - Discount),
    CHECK (Discount < (Quantity * UnitPrice))
);
```

**5. Gender/Category Check:**
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    Gender CHAR(1) CHECK (Gender IN ('M', 'F', 'O')),
    Department VARCHAR(50) CHECK (Department IN ('IT', 'HR', 'Sales', 'Finance'))
);
```

**Named CHECK Constraint:**
```sql
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(100),
    GPA DECIMAL(3,2),
    CONSTRAINT chk_gpa CHECK (GPA >= 0.0 AND GPA <= 4.0)
);
```

**Adding CHECK to Existing Table:**
```sql
ALTER TABLE Employees
ADD CONSTRAINT chk_age CHECK (Age >= 18 AND Age <= 65);

ALTER TABLE Products
ADD CONSTRAINT chk_price CHECK (Price > 0);
```

**Dropping CHECK Constraint:**
```sql
ALTER TABLE Employees
DROP CONSTRAINT chk_age;

-- Or in MySQL:
ALTER TABLE Employees
DROP CHECK chk_age;
```

**Use Cases:**
- ✅ Age must be between 18 and 65
- ✅ Price must be positive
- ✅ Discount between 0-100%
- ✅ Email format validation
- ✅ Status must be from predefined list
- ✅ Date ranges (end date after start date)
- ✅ Gender/category values

---

#### 6. DEFAULT Constraint

**Definition**: Provides a default value for a column when no value is specified

**Purpose:** Ensure columns have meaningful values even when not explicitly provided

**Syntax:**
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    JoinDate DATE DEFAULT CURRENT_DATE,
    Status VARCHAR(20) DEFAULT 'Active',
    Department VARCHAR(50) DEFAULT 'General',
    Salary DECIMAL(10,2) DEFAULT 30000.00
);
```

**Examples:**

**1. Default Values:**
```sql
CREATE TABLE Products (
    ProductID INT PRIMARY KEY,
    ProductName VARCHAR(100),
    Price DECIMAL(10,2) DEFAULT 0.00,
    Stock INT DEFAULT 0,
    IsActive BOOLEAN DEFAULT TRUE,
    CreatedDate DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Insert without specifying default columns:
INSERT INTO Products (ProductID, ProductName) VALUES (1, 'Laptop');
-- Result: Price=0.00, Stock=0, IsActive=TRUE, CreatedDate=now

-- Insert with explicit values (overrides defaults):
INSERT INTO Products VALUES (2, 'Mouse', 29.99, 100, TRUE, '2025-11-01');
```

**2. Default Date/Time:**
```sql
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT,
    OrderDate DATE DEFAULT CURRENT_DATE,
    OrderTime TIME DEFAULT CURRENT_TIME,
    OrderTimestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
    Status VARCHAR(20) DEFAULT 'Pending'
);

INSERT INTO Orders (OrderID, CustomerID) VALUES (1, 101);
-- OrderDate, OrderTime, OrderTimestamp automatically set to current values
-- Status = 'Pending'
```

**3. Default with Expressions:**
```sql
CREATE TABLE Accounts (
    AccountID INT PRIMARY KEY,
    AccountNumber VARCHAR(20) DEFAULT CONCAT('ACC', LPAD(FLOOR(RAND() * 10000), 4, '0')),
    Balance DECIMAL(12,2) DEFAULT 0.00,
    CreatedDate DATE DEFAULT CURRENT_DATE,
    ExpiryDate DATE DEFAULT (CURRENT_DATE + INTERVAL 1 YEAR)
);
```

**4. Default NULL vs Explicit Default:**
```sql
CREATE TABLE Users (
    UserID INT PRIMARY KEY,
    Name VARCHAR(100),
    Email VARCHAR(100),              -- Default is NULL (implicit)
    Phone VARCHAR(15) DEFAULT NULL,  -- Default is NULL (explicit)
    Status VARCHAR(20) DEFAULT 'Active',
    LastLogin DATETIME               -- Will be NULL if not provided
);
```

**Adding DEFAULT to Existing Column:**
```sql
ALTER TABLE Employees
ALTER COLUMN Status SET DEFAULT 'Active';

-- Or in MySQL:
ALTER TABLE Employees
MODIFY Status VARCHAR(20) DEFAULT 'Active';
```

**Dropping DEFAULT:**
```sql
ALTER TABLE Employees
ALTER COLUMN Status DROP DEFAULT;

-- Or in MySQL:
ALTER TABLE Employees
MODIFY Status VARCHAR(20);
```

**Use Cases:**
- ✅ Order date defaults to today
- ✅ Status defaults to 'Active'
- ✅ Boolean flags default to FALSE
- ✅ Counters default to 0
- ✅ Timestamps for record creation
- ✅ Department defaults to 'General'

---

#### 7. Domain Constraint

**Definition**: Specifies the valid range of values for a column (data type and range)

**Purpose:** Ensure data values are from a permitted domain

**Implementation:**
Domain constraints are enforced through:
1. **Data Types** (INT, VARCHAR, DATE, etc.)
2. **CHECK Constraints**
3. **NOT NULL Constraints**
4. **UNIQUE Constraints**

**Examples:**

**1. Data Type as Domain:**
```sql
CREATE TABLE Students (
    StudentID INT,              -- Domain: Integer numbers
    Name VARCHAR(100),          -- Domain: Strings up to 100 chars
    DateOfBirth DATE,           -- Domain: Valid dates
    GPA DECIMAL(3,2),          -- Domain: Decimal with 3 digits, 2 after point
    IsEnrolled BOOLEAN         -- Domain: TRUE or FALSE
);

-- Invalid - Wrong data type:
INSERT INTO Students VALUES ('ABC', 'John', '2000-01-01', 3.75, TRUE);
-- ERROR: StudentID must be integer

INSERT INTO Students VALUES (101, 'Jane', 'January 1, 2000', 3.80, TRUE);
-- ERROR: Invalid date format
```

**2. Domain with CHECK:**
```sql
CREATE TABLE Employees (
    EmpID INT,
    Name VARCHAR(100),
    Age INT CHECK (Age BETWEEN 18 AND 65),       -- Domain: 18-65
    Salary DECIMAL(10,2) CHECK (Salary > 0),     -- Domain: Positive numbers
    Grade CHAR(1) CHECK (Grade IN ('A','B','C','D','F')),  -- Domain: A-F
    Email VARCHAR(100) CHECK (Email LIKE '%@%.%') -- Domain: Email format
);
```

**3. Enum-like Domain:**
```sql
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    Status VARCHAR(20) CHECK (Status IN ('Pending', 'Processing', 'Shipped', 'Delivered', 'Cancelled')),
    Priority VARCHAR(10) CHECK (Priority IN ('Low', 'Medium', 'High', 'Urgent'))
);
```

**4. Custom Domain (PostgreSQL):**
```sql
-- Create custom domain
CREATE DOMAIN email_address AS VARCHAR(100)
    CHECK (VALUE ~ '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}$');

CREATE DOMAIN positive_number AS INT
    CHECK (VALUE > 0);

-- Use domain
CREATE TABLE Users (
    UserID INT PRIMARY KEY,
    Email email_address,
    Age positive_number
);
```

**Use Cases:**
- ✅ Age must be 0-120
- ✅ Grade must be A, B, C, D, or F
- ✅ Price must be positive
- ✅ Email must match format
- ✅ Phone must be 10 digits
- ✅ Status must be from valid list

---

#### 8. Entity Integrity Constraint

**Definition**: Primary key must be unique and cannot be NULL

**Purpose:** Ensure each row is uniquely identifiable

**Rule:** `PRIMARY KEY = UNIQUE + NOT NULL`

**Example:**
```sql
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,  -- Entity Integrity enforced
    Name VARCHAR(100),
    Email VARCHAR(100)
);

-- Valid:
INSERT INTO Students VALUES (101, 'John', 'john@email.com');
INSERT INTO Students VALUES (102, 'Jane', 'jane@email.com');

-- Invalid - Duplicate PK:
INSERT INTO Students VALUES (101, 'Bob', 'bob@email.com');
-- ERROR: Violates entity integrity (StudentID 101 exists)

-- Invalid - NULL PK:
INSERT INTO Students VALUES (NULL, 'Alice', 'alice@email.com');
-- ERROR: Violates entity integrity (PK cannot be NULL)
```

**Composite Primary Key:**
```sql
CREATE TABLE Enrollments (
    StudentID INT,
    CourseID VARCHAR(10),
    Semester VARCHAR(20),
    Grade CHAR(2),
    PRIMARY KEY (StudentID, CourseID, Semester)
);

-- Valid:
INSERT INTO Enrollments VALUES (101, 'CS101', 'Fall 2025', 'A');

-- Invalid - NULL in part of composite key:
INSERT INTO Enrollments VALUES (101, NULL, 'Fall 2025', 'B');
-- ERROR: Part of primary key cannot be NULL

-- Invalid - Duplicate composite key:
INSERT INTO Enrollments VALUES (101, 'CS101', 'Fall 2025', 'B');
-- ERROR: Composite key (101, CS101, Fall 2025) already exists
```

---

#### 9. Key Constraint (UNIQUE + NOT NULL for Candidate Keys)

**Definition**: Ensures alternate keys (candidate keys not chosen as primary key) are unique

**Example:**
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,              -- Primary Key
    SSN VARCHAR(11) UNIQUE NOT NULL,    -- Candidate Key (alternate identifier)
    Email VARCHAR(100) UNIQUE NOT NULL, -- Candidate Key (alternate identifier)
    Name VARCHAR(100),
    Phone VARCHAR(15) UNIQUE            -- Can be NULL
);

-- Valid:
INSERT INTO Employees VALUES (101, '123-45-6789', 'john@email.com', 'John', '555-0001');

-- Invalid - Duplicate SSN:
INSERT INTO Employees VALUES (102, '123-45-6789', 'jane@email.com', 'Jane', '555-0002');
-- ERROR: SSN must be unique

-- Invalid - Duplicate Email:
INSERT INTO Employees VALUES (103, '987-65-4321', 'john@email.com', 'Bob', '555-0003');
-- ERROR: Email must be unique
```

---

### Constraint Comparison Table

| Constraint | Purpose | NULL Allowed? | Multiple per Table? | Syntax Example |
|------------|---------|---------------|---------------------|----------------|
| **NOT NULL** | Mandatory field | No | Yes | `Name VARCHAR(100) NOT NULL` |
| **UNIQUE** | No duplicates | Yes | Yes | `Email VARCHAR(100) UNIQUE` |
| **PRIMARY KEY** | Main identifier | No | 1 only | `StudentID INT PRIMARY KEY` |
| **FOREIGN KEY** | Link tables | Yes* | Yes | `FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)` |
| **CHECK** | Validate data | Yes | Yes | `Age INT CHECK (Age >= 18)` |
| **DEFAULT** | Default value | Depends | Yes | `Status VARCHAR(20) DEFAULT 'Active'` |
| **DOMAIN** | Valid range | Depends | Yes | `INT`, `VARCHAR`, CHECK constraints |

*Unless NOT NULL specified

---

### Constraint Management

#### Adding Constraints to Existing Tables:

```sql
-- Add NOT NULL
ALTER TABLE Employees
MODIFY Name VARCHAR(100) NOT NULL;

-- Add UNIQUE
ALTER TABLE Employees
ADD CONSTRAINT uk_email UNIQUE (Email);

-- Add PRIMARY KEY
ALTER TABLE Employees
ADD CONSTRAINT pk_emp PRIMARY KEY (EmpID);

-- Add FOREIGN KEY
ALTER TABLE Employees
ADD CONSTRAINT fk_dept FOREIGN KEY (DeptID) REFERENCES Departments(DeptID);

-- Add CHECK
ALTER TABLE Employees
ADD CONSTRAINT chk_age CHECK (Age >= 18);

-- Add DEFAULT
ALTER TABLE Employees
MODIFY Status VARCHAR(20) DEFAULT 'Active';
```

#### Dropping Constraints:

```sql
-- Drop UNIQUE
ALTER TABLE Employees
DROP CONSTRAINT uk_email;

-- Drop PRIMARY KEY
ALTER TABLE Employees
DROP PRIMARY KEY;

-- Drop FOREIGN KEY
ALTER TABLE Employees
DROP FOREIGN KEY fk_dept;

-- Drop CHECK
ALTER TABLE Employees
DROP CONSTRAINT chk_age;

-- Drop DEFAULT
ALTER TABLE Employees
ALTER COLUMN Status DROP DEFAULT;
```

#### Viewing Constraints:

```sql
-- MySQL
SHOW CREATE TABLE Employees;

SELECT CONSTRAINT_NAME, CONSTRAINT_TYPE, TABLE_NAME
FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS
WHERE TABLE_NAME = 'Employees';

-- PostgreSQL
\d Employees

-- SQL Server
sp_helpconstraint 'Employees';
```

---

### Real-World Example: Complete Table with All Constraints

```sql
CREATE TABLE Employees (
    -- PRIMARY KEY (Entity Integrity)
    EmpID INT AUTO_INCREMENT PRIMARY KEY,
    
    -- NOT NULL constraints
    Name VARCHAR(100) NOT NULL,
    Email VARCHAR(100) NOT NULL,
    
    -- UNIQUE constraints (Candidate Keys)
    SSN VARCHAR(11) UNIQUE NOT NULL,
    Username VARCHAR(50) UNIQUE NOT NULL,
    
    -- CHECK constraints (Domain)
    Age INT CHECK (Age >= 18 AND Age <= 65),
    Salary DECIMAL(10,2) CHECK (Salary > 0),
    Gender CHAR(1) CHECK (Gender IN ('M', 'F', 'O')),
    
    -- DEFAULT constraints
    JoinDate DATE DEFAULT CURRENT_DATE,
    Status VARCHAR(20) DEFAULT 'Active',
    Department VARCHAR(50) DEFAULT 'General',
    
    -- FOREIGN KEY (Referential Integrity)
    ManagerID INT,
    DeptID INT NOT NULL,
    
    FOREIGN KEY (ManagerID) REFERENCES Employees(EmpID)
        ON DELETE SET NULL
        ON UPDATE CASCADE,
    
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
        ON DELETE RESTRICT
        ON UPDATE CASCADE,
    
    -- Additional CHECK constraints
    CONSTRAINT chk_email CHECK (Email LIKE '%@%.%'),
    CONSTRAINT chk_salary_range CHECK (Salary BETWEEN 20000 AND 500000)
);
```

---

### Key Takeaways

1. **NOT NULL**: Column must have a value
2. **UNIQUE**: No duplicate values allowed
3. **PRIMARY KEY**: UNIQUE + NOT NULL, main identifier
4. **FOREIGN KEY**: Link tables, maintain relationships
5. **CHECK**: Validate data against conditions
6. **DEFAULT**: Provide value when none specified
7. **Domain**: Data type and valid range
8. **Entity Integrity**: Primary key must be unique and not null
9. **Referential Integrity**: Foreign key must match parent or be null

**Best Practices:**
- ✅ Name constraints explicitly (easier to manage)
- ✅ Use NOT NULL for mandatory fields
- ✅ Add CHECK constraints for business rules
- ✅ Use DEFAULT for common values
- ✅ Index foreign keys for performance
- ✅ Document constraint purposes
- ✅ Test constraints thoroughly

---

#### Detailed: Referential Integrity Constraints

**Definition**: Referential Integrity ensures that relationships between tables remain consistent. A foreign key value must either match a primary key value in the referenced table or be NULL.

**Purpose:**
- ✅ Maintain data consistency across related tables
- ✅ Prevent orphaned records (child without parent)
- ✅ Enforce business rules at database level
- ✅ Ensure data quality and reliability

---

##### Basic Concept

**Parent-Child Relationship:**
```
┌─────────────┐           ┌──────────────┐
│ PARENT      │           │ CHILD        │
│ (Referenced)│           │ (Referencing)│
├─────────────┤           ├──────────────┤
│ PK (ID)     │◄──────────│ FK (ParentID)│
└─────────────┘           └──────────────┘
    Primary Key           Foreign Key
    (Referenced)          (Must match PK or be NULL)
```

**Example:**
```sql
-- Parent Table (Departments)
CREATE TABLE Departments (
    DeptID INT PRIMARY KEY,
    DeptName VARCHAR(100),
    Location VARCHAR(100)
);

-- Child Table (Employees)
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    Salary DECIMAL(10,2),
    DeptID INT,                    -- Foreign Key
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
);

-- Sample Data:
INSERT INTO Departments VALUES (1, 'IT', 'Building A');
INSERT INTO Departments VALUES (2, 'HR', 'Building B');

-- Valid Inserts:
INSERT INTO Employees VALUES (101, 'John', 75000, 1);    -- ✓ DeptID 1 exists
INSERT INTO Employees VALUES (102, 'Jane', 80000, 2);    -- ✓ DeptID 2 exists
INSERT INTO Employees VALUES (103, 'Bob', 65000, NULL);  -- ✓ NULL allowed

-- Invalid Insert:
INSERT INTO Employees VALUES (104, 'Alice', 70000, 5);   -- ✗ DeptID 5 doesn't exist
-- ERROR: Foreign key constraint violation
```

---

##### Referential Actions (ON DELETE / ON UPDATE)

**When parent record is deleted or updated, what happens to child records?**

**Syntax:**
```sql
FOREIGN KEY (column) REFERENCES parent_table(column)
    ON DELETE action
    ON UPDATE action
```

---

##### 1. CASCADE

**Definition**: Changes in parent automatically CASCADE to children

**ON DELETE CASCADE:**
- Delete parent → Delete all children
- **Use Case**: Orders and OrderItems (delete order → delete all items)

**Example:**
```sql
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT,
    OrderDate DATE
);

CREATE TABLE OrderItems (
    OrderItemID INT PRIMARY KEY,
    OrderID INT,
    ProductID INT,
    Quantity INT,
    FOREIGN KEY (OrderID) REFERENCES Orders(OrderID)
        ON DELETE CASCADE  -- Delete items when order deleted
);

-- Test CASCADE:
INSERT INTO Orders VALUES (1, 101, '2025-11-01');
INSERT INTO OrderItems VALUES (1, 1, 501, 2);
INSERT INTO OrderItems VALUES (2, 1, 502, 1);

DELETE FROM Orders WHERE OrderID = 1;
-- Result: Order 1 deleted + OrderItems (1, 2) also deleted automatically
```

**ON UPDATE CASCADE:**
- Update parent PK → Update FK in children
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    ManagerID INT,
    FOREIGN KEY (ManagerID) REFERENCES Employees(EmpID)
        ON UPDATE CASCADE  -- Update ManagerID when EmpID changes
);

-- Update manager's EmpID:
UPDATE Employees SET EmpID = 999 WHERE EmpID = 5;
-- Result: All employees with ManagerID = 5 now have ManagerID = 999
```

**Use Cases:**
- ✅ Deleting customer → Delete all their orders
- ✅ Deleting category → Delete all products in category
- ✅ Deleting post → Delete all comments on post
- ⚠️ Be careful: Can delete large amounts of data unintentionally

---

##### 2. SET NULL

**Definition**: Set foreign key to NULL when parent is deleted/updated

**ON DELETE SET NULL:**
- Delete parent → Set FK to NULL in children
- **Use Case**: Employee leaves → Set ManagerID to NULL for subordinates

**Example:**
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    DeptID INT,
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
        ON DELETE SET NULL  -- Set DeptID to NULL when dept deleted
);

-- Test SET NULL:
INSERT INTO Departments VALUES (10, 'Research', 'Building C');
INSERT INTO Employees VALUES (201, 'Alice', 10);
INSERT INTO Employees VALUES (202, 'Bob', 10);

DELETE FROM Departments WHERE DeptID = 10;
-- Result: Department 10 deleted
-- Employees 201 and 202 now have DeptID = NULL (unassigned)
```

**ON UPDATE SET NULL:**
```sql
CREATE TABLE Products (
    ProductID INT PRIMARY KEY,
    CategoryID INT,
    FOREIGN KEY (CategoryID) REFERENCES Categories(CategoryID)
        ON UPDATE SET NULL
);

UPDATE Categories SET CategoryID = 999 WHERE CategoryID = 5;
-- All products with CategoryID = 5 now have CategoryID = NULL
```

**Use Cases:**
- ✅ Delete department → Employees become unassigned
- ✅ Delete manager → Employees have no manager
- ✅ Optional relationships where child can exist without parent
- ⚠️ FK column must allow NULL

---

##### 3. SET DEFAULT

**Definition**: Set foreign key to a default value when parent is deleted/updated

**Example:**
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    DeptID INT DEFAULT 1,  -- Default: General Department
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
        ON DELETE SET DEFAULT  -- Set to default dept when deleted
);

-- Departments:
-- 1 = 'General' (catch-all department)
-- 2 = 'IT'
-- 3 = 'HR'

DELETE FROM Departments WHERE DeptID = 2;
-- All IT employees (DeptID = 2) now assigned to General (DeptID = 1)
```

**Use Cases:**
- ✅ Default "Unassigned" category
- ✅ Default "Other" department
- ✅ Fallback values when parent deleted
- ⚠️ Default value must exist in parent table

---

##### 4. RESTRICT (or NO ACTION)

**Definition**: PREVENT deletion/update of parent if children exist

**ON DELETE RESTRICT:**
- Cannot delete parent if children exist
- **Use Case**: Can't delete customer if they have orders

**Example:**
```sql
CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY,
    Name VARCHAR(100),
    Email VARCHAR(100)
);

CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT,
    OrderDate DATE,
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
        ON DELETE RESTRICT  -- Prevent customer deletion if orders exist
);

-- Test RESTRICT:
INSERT INTO Customers VALUES (1, 'John Doe', 'john@email.com');
INSERT INTO Orders VALUES (101, 1, '2025-11-01');

DELETE FROM Customers WHERE CustomerID = 1;
-- ERROR: Cannot delete customer because orders exist
-- Must delete orders first, then customer
```

**ON UPDATE RESTRICT:**
```sql
CREATE TABLE Products (
    ProductID INT PRIMARY KEY,
    Name VARCHAR(100)
);

CREATE TABLE OrderItems (
    OrderItemID INT PRIMARY KEY,
    ProductID INT,
    FOREIGN KEY (ProductID) REFERENCES Products(ProductID)
        ON UPDATE RESTRICT  -- Can't change ProductID if in orders
);

UPDATE Products SET ProductID = 999 WHERE ProductID = 5;
-- ERROR: Cannot update ProductID because OrderItems reference it
```

**Use Cases:**
- ✅ Financial records (preserve history)
- ✅ Audit trails
- ✅ Historical data integrity
- ✅ Prevent accidental data loss

**NO ACTION vs RESTRICT:**
- Functionally similar in most databases
- **NO ACTION**: Check at end of transaction
- **RESTRICT**: Check immediately
- MySQL treats them the same

---

##### Comparison Table: Referential Actions

| Action | ON DELETE Behavior | ON UPDATE Behavior | Use Case | Risk |
|--------|-------------------|-------------------|----------|------|
| **CASCADE** | Delete children | Update children FK | Orders → OrderItems | High (mass deletion) |
| **SET NULL** | Set FK to NULL | Set FK to NULL | Optional relationships | Medium (orphaned records) |
| **SET DEFAULT** | Set FK to default | Set FK to default | Fallback category | Low (if default valid) |
| **RESTRICT** | Prevent deletion | Prevent update | Preserve history | None (safest) |
| **NO ACTION** | Prevent deletion | Prevent update | Same as RESTRICT | None (safest) |

---

##### Multiple Foreign Keys Example

**Scenario**: Orders table references both Customers and Employees (salesperson)

```sql
CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY,
    Name VARCHAR(100)
);

CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100)
);

CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT NOT NULL,
    SalespersonID INT,
    OrderDate DATE,
    
    -- Foreign Key 1: Customer (RESTRICT - keep order history)
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
        ON DELETE RESTRICT
        ON UPDATE CASCADE,
    
    -- Foreign Key 2: Salesperson (SET NULL - employee may leave)
    FOREIGN KEY (SalespersonID) REFERENCES Employees(EmpID)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);

-- Behavior:
-- 1. Cannot delete Customer if they have orders (RESTRICT)
-- 2. If Salesperson leaves, set SalespersonID to NULL (SET NULL)
-- 3. If CustomerID or EmpID updated, update Orders too (CASCADE)
```

---

##### Self-Referencing Foreign Key

**Scenario**: Employee table where employees have managers (also employees)

```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    ManagerID INT,
    FOREIGN KEY (ManagerID) REFERENCES Employees(EmpID)
        ON DELETE SET NULL  -- If manager deleted, subordinates have no manager
        ON UPDATE CASCADE   -- If manager EmpID changes, update ManagerID
);

-- Sample Data:
INSERT INTO Employees VALUES (1, 'CEO', NULL);           -- No manager
INSERT INTO Employees VALUES (2, 'VP Sales', 1);         -- Reports to CEO
INSERT INTO Employees VALUES (3, 'Sales Rep', 2);        -- Reports to VP

-- Hierarchy:
-- CEO (1)
--   └── VP Sales (2)
--         └── Sales Rep (3)

-- Delete VP Sales:
DELETE FROM Employees WHERE EmpID = 2;
-- Result: Sales Rep (3) now has ManagerID = NULL (no manager)
```

---

##### Composite Foreign Key

**Foreign key consisting of multiple columns**

```sql
CREATE TABLE Courses (
    CourseCode VARCHAR(10),
    Semester VARCHAR(20),
    CourseName VARCHAR(100),
    PRIMARY KEY (CourseCode, Semester)  -- Composite PK
);

CREATE TABLE Enrollments (
    StudentID INT,
    CourseCode VARCHAR(10),
    Semester VARCHAR(20),
    Grade CHAR(2),
    PRIMARY KEY (StudentID, CourseCode, Semester),
    
    -- Composite Foreign Key
    FOREIGN KEY (CourseCode, Semester) 
        REFERENCES Courses(CourseCode, Semester)
        ON DELETE CASCADE
);

-- Must reference the exact course in specific semester
INSERT INTO Courses VALUES ('CS101', 'Fall 2025', 'Intro to CS');
INSERT INTO Enrollments VALUES (101, 'CS101', 'Fall 2025', 'A');  -- ✓

INSERT INTO Enrollments VALUES (102, 'CS101', 'Spring 2026', 'B'); -- ✗
-- ERROR: ('CS101', 'Spring 2026') doesn't exist in Courses
```

---

##### Deferred Constraints (Advanced)

**Check constraint at transaction end, not immediately**

```sql
-- PostgreSQL example:
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    ManagerID INT,
    FOREIGN KEY (ManagerID) REFERENCES Employees(EmpID)
        DEFERRABLE INITIALLY DEFERRED  -- Check at COMMIT, not immediately
);

-- Allows circular references temporarily:
BEGIN TRANSACTION;
    INSERT INTO Employees VALUES (1, 'Alice', 2);  -- References 2 (not yet exists)
    INSERT INTO Employees VALUES (2, 'Bob', 1);    -- References 1 (now exists)
COMMIT;  -- Constraint checked here, both exist now ✓
```

---

##### Checking Referential Integrity

**Query to find orphaned records (referential integrity violations):**

```sql
-- Find employees in non-existent departments:
SELECT e.EmpID, e.Name, e.DeptID
FROM Employees e
LEFT JOIN Departments d ON e.DeptID = d.DeptID
WHERE e.DeptID IS NOT NULL AND d.DeptID IS NULL;

-- Find orders with non-existent customers:
SELECT o.OrderID, o.CustomerID
FROM Orders o
LEFT JOIN Customers c ON o.CustomerID = c.CustomerID
WHERE c.CustomerID IS NULL;
```

**Fix orphaned records:**
```sql
-- Option 1: Delete orphaned records
DELETE FROM Employees 
WHERE DeptID NOT IN (SELECT DeptID FROM Departments);

-- Option 2: Set to NULL
UPDATE Employees 
SET DeptID = NULL
WHERE DeptID NOT IN (SELECT DeptID FROM Departments);

-- Option 3: Set to default
UPDATE Employees 
SET DeptID = 1  -- General department
WHERE DeptID NOT IN (SELECT DeptID FROM Departments);
```

---

##### Best Practices

**1. Choose Appropriate Action:**
```
CASCADE      → Use for dependent data (OrderItems depend on Order)
SET NULL     → Use for optional relationships (Manager can be empty)
SET DEFAULT  → Use when fallback category exists
RESTRICT     → Use for historical/audit data (preserve integrity)
```

**2. Document Your Choices:**
```sql
-- Good: Clear comment explaining why
FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
    ON DELETE RESTRICT  -- Preserve employee history, must reassign first
    ON UPDATE CASCADE   -- Keep in sync if dept ID changes
```

**3. Be Consistent:**
- Use same action for similar relationships across schema
- Document exceptions

**4. Test Thoroughly:**
```sql
-- Test deletion scenarios
-- Test update scenarios
-- Test NULL handling
-- Test constraint violations
```

**5. Consider Performance:**
- CASCADE can trigger many deletes (slow)
- Use indexes on foreign key columns
```sql
CREATE INDEX idx_emp_dept ON Employees(DeptID);
```

---

##### Common Real-World Patterns

**Pattern 1: E-commerce Orders**
```sql
-- Customer → Orders: RESTRICT (preserve history)
-- Orders → OrderItems: CASCADE (delete items with order)
-- Products → OrderItems: RESTRICT (can't delete product in orders)

CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT,
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
        ON DELETE RESTRICT  -- Keep order history
);

CREATE TABLE OrderItems (
    OrderID INT,
    ProductID INT,
    FOREIGN KEY (OrderID) REFERENCES Orders(OrderID)
        ON DELETE CASCADE,  -- Delete items with order
    FOREIGN KEY (ProductID) REFERENCES Products(ProductID)
        ON DELETE RESTRICT  -- Can't delete product
);
```

**Pattern 2: Blog System**
```sql
-- Users → Posts: SET NULL (preserve posts if user deleted)
-- Posts → Comments: CASCADE (delete comments with post)

CREATE TABLE Posts (
    PostID INT PRIMARY KEY,
    UserID INT,
    FOREIGN KEY (UserID) REFERENCES Users(UserID)
        ON DELETE SET NULL  -- Preserve post, show as "Deleted User"
);

CREATE TABLE Comments (
    CommentID INT PRIMARY KEY,
    PostID INT,
    FOREIGN KEY (PostID) REFERENCES Posts(PostID)
        ON DELETE CASCADE  -- Delete comments when post deleted
);
```

**Pattern 3: Employee Management**
```sql
-- Department → Employees: RESTRICT (reassign employees first)
-- Manager → Employees: SET NULL (employees can have no manager)

CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    DeptID INT,
    ManagerID INT,
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
        ON DELETE RESTRICT,  -- Can't delete dept with employees
    FOREIGN KEY (ManagerID) REFERENCES Employees(EmpID)
        ON DELETE SET NULL   -- Manager leaves, subordinates unassigned
);
```

---

##### Summary: Referential Integrity

**Key Points:**
1. **Foreign Key** must match Primary Key in referenced table or be NULL
2. **CASCADE**: Changes propagate to children (use carefully!)
3. **SET NULL**: Children lose reference (FK becomes NULL)
4. **SET DEFAULT**: Children get default value
5. **RESTRICT/NO ACTION**: Prevent parent changes if children exist (safest)
6. **Choose wisely**: Based on business requirements and data relationships
7. **Index FKs**: For performance
8. **Test thoroughly**: Especially CASCADE operations

**Decision Matrix:**

| Relationship | Should Delete Parent? | Action |
|--------------|----------------------|--------|
| Orders → Items | Delete items too | CASCADE |
| Customer → Orders | Keep order history | RESTRICT |
| Manager → Employees | Employees can have no manager | SET NULL |
| Category → Products | Move to "Other" category | SET DEFAULT |
| Post → Comments | Delete comments too | CASCADE |
| Department → Employees | Must reassign first | RESTRICT |

---

#### Advantages of Relational Model
- ✅ Simple and easy to understand
- ✅ Data independence (structure changes don't affect applications)
- ✅ Powerful query language (SQL)
- ✅ Data integrity through constraints
- ✅ Flexibility in adding/modifying structure
- ✅ Mature technology with wide support

#### Disadvantages of Relational Model
- ❌ Performance issues with very large datasets
- ❌ Fixed schema (not flexible for dynamic data)
- ❌ Impedance mismatch with object-oriented programming
- ❌ Not suitable for hierarchical data

---

### 3. Hierarchical Model

**Structure:** Tree-like structure (parent-child relationships)

**Characteristics:**
- Data organized in tree structure
- Each record has one parent (except root)
- One-to-many relationships
- No many-to-many relationships directly

**Example:**
```
                    Company (Root)
                       │
        ┌──────────────┼──────────────┐
        │              │              │
    Department A   Department B   Department C
        │              │              │
    ┌───┴───┐      ┌───┴───┐      ┌───┴───┐
  Emp1   Emp2    Emp3   Emp4    Emp5   Emp6
```

**Advantages:**
- ✅ Fast access (following parent-child pointers)
- ✅ Data integrity (parent-child relationship enforced)
- ✅ Efficient for 1:N relationships

**Disadvantages:**
- ❌ Rigid structure (hard to modify)
- ❌ Data redundancy (same data repeated)
- ❌ Complex queries
- ❌ No many-to-many relationships
- ❌ Obsolete (rarely used today)

**Example System:** IBM's IMS (Information Management System)

---

### 4. Network Model

**Structure:** Graph structure (allows multiple parents)

**Characteristics:**
- Records connected through links (pointers)
- Supports many-to-many relationships
- More flexible than hierarchical model
- Complex to design and maintain

**Example:**
```
    Student 1 ────→ Course A
        │             ↑
        │             │
        ↓             │
    Course B ←──── Student 2
        ↓             ↓
    Student 3     Course C
```

**Advantages:**
- ✅ Supports many-to-many relationships
- ✅ Fast access (direct pointers)
- ✅ More flexible than hierarchical

**Disadvantages:**
- ❌ Complex structure
- ❌ Difficult to design and maintain
- ❌ No standard query language
- ❌ Obsolete (rarely used today)

**Example System:** IDMS (Integrated Database Management System)

---

### 5. Object-Oriented Model

**Structure:** Data stored as objects (like OOP)

**Characteristics:**
- Data represented as objects with attributes and methods
- Supports inheritance, encapsulation, polymorphism
- Complex data types supported
- Seamless integration with OOP languages

**Example:**
```python
class Student:
    def __init__(self, student_id, name, courses):
        self.student_id = student_id
        self.name = name
        self.courses = []  # List of Course objects
    
    def enroll(self, course):
        self.courses.append(course)
    
    def calculate_gpa(self):
        # Method to calculate GPA
        pass

class Course:
    def __init__(self, course_id, name, credits):
        self.course_id = course_id
        self.name = name
        self.credits = credits
```

**Advantages:**
- ✅ Natural for OOP programmers
- ✅ Supports complex data types
- ✅ Encapsulation (data + behavior together)
- ✅ Inheritance and reusability

**Disadvantages:**
- ❌ Limited adoption
- ❌ Lack of standard query language
- ❌ Complex for simple applications

**Examples:** ObjectDB, db4o, Versant

---

### 6. NoSQL Models (Modern Approaches)

#### Document Model
- Data stored as documents (JSON, XML)
- Example: MongoDB

```json
{
  "StudentID": 101,
  "Name": "John Doe",
  "Email": "john@uni.edu",
  "Courses": [
    {"CourseID": "CS101", "Grade": "A"},
    {"CourseID": "MATH201", "Grade": "B+"}
  ]
}
```

#### Key-Value Model
- Simple key-value pairs
- Example: Redis, DynamoDB

```
StudentID:101 → {"Name": "John Doe", "Email": "john@uni.edu"}
StudentID:102 → {"Name": "Jane Smith", "Email": "jane@uni.edu"}
```

#### Column-Family Model
- Data stored in column families
- Example: Cassandra, HBase

#### Graph Model
- Nodes and edges represent entities and relationships
- Example: Neo4j

---

### Comparison of Data Models

| Model | Structure | Relationships | Flexibility | Use Case |
|-------|-----------|---------------|-------------|----------|
| **Hierarchical** | Tree | 1:N only | Rigid | Legacy systems |
| **Network** | Graph | M:N | Moderate | Legacy systems |
| **Relational** | Tables | All types | High | Most applications |
| **Object-Oriented** | Objects | All types | High | OOP integration |
| **NoSQL** | Various | Flexible | Very High | Big data, scalability |

---

### Data Model Selection Criteria

**Use Relational Model when:**
- ✅ Structured data with clear relationships
- ✅ ACID properties required
- ✅ Complex queries needed
- ✅ Data integrity is critical

**Use NoSQL when:**
- ✅ Unstructured or semi-structured data
- ✅ Massive scalability needed
- ✅ High write/read throughput
- ✅ Flexible schema required

**Use Object-Oriented when:**
- ✅ Complex object structures
- ✅ Tight OOP language integration
- ✅ Encapsulation needed

---

## Relational Database Concepts

### Key Terminology
- **Relation/Table**: Collection of related data entries
- **Tuple/Row**: A single record in a table
- **Attribute/Column**: A field in a table
- **Domain**: Set of allowable values for an attribute
- **Degree**: Number of attributes in a relation
- **Cardinality**: Number of tuples in a relation

### Keys
1. **Super Key**: Set of attributes that uniquely identifies tuples
2. **Candidate Key**: Minimal super key (no redundant attributes)
3. **Primary Key**: Selected candidate key to uniquely identify tuples
4. **Foreign Key**: Attribute that references primary key of another table
5. **Composite Key**: Primary key made up of multiple attributes
6. **Alternate Key**: Candidate keys not chosen as primary key

### Integrity Constraints
- **Entity Integrity**: Primary key cannot be NULL
- **Referential Integrity**: Foreign key must match primary key in referenced table or be NULL
- **Domain Integrity**: Values must be from specified domain
- **Key Integrity**: Keys must be unique

---

## SQL Basics

### What is SQL?

**SQL (Structured Query Language)**
- Standard language for managing relational databases
- Used to create, modify, and query databases
- Pronounced as "S-Q-L" or "Sequel"
- Case-insensitive (SELECT = select = SeLeCt)
- ANSI/ISO standard

**SQL Commands are Divided into 5 Categories:**

```
┌────────────────────────────────────────────────────┐
│                    SQL COMMANDS                    │
├──────────┬──────────┬──────────┬──────────┬────────┤
│   DDL    │   DML    │   DQL    │   DCL    │  TCL   │
│ (Define) │(Manipulate)│ (Query) │(Control) │(Trans) │
├──────────┼──────────┼──────────┼──────────┼────────┤
│ CREATE   │  INSERT  │  SELECT  │  GRANT   │ COMMIT │
│ ALTER    │  UPDATE  │          │  REVOKE  │ROLLBACK│
│ DROP     │  DELETE  │          │          │SAVEPOINT│
│ TRUNCATE │          │          │          │        │
│ RENAME   │          │          │          │        │
└──────────┴──────────┴──────────┴──────────┴────────┘
```

---

### 1. DDL (Data Definition Language)

**Purpose:** Define and modify database structure/schema

**Key Characteristics:**
- Changes are **auto-committed** (permanent immediately)
- Cannot be rolled back
- Affects schema, not data

---

#### DDL Commands

**1. CREATE** - Create new database objects

```sql
-- Create Database
CREATE DATABASE university;
CREATE DATABASE IF NOT EXISTS university;

-- Create Table
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(100) NOT NULL,
    Email VARCHAR(100) UNIQUE,
    DateOfBirth DATE,
    DeptID INT,
    GPA DECIMAL(3,2) CHECK (GPA >= 0.0 AND GPA <= 4.0),
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
);

-- Create Index
CREATE INDEX idx_student_name ON Students(Name);
CREATE UNIQUE INDEX idx_student_email ON Students(Email);

-- Create View
CREATE VIEW StudentView AS
SELECT StudentID, Name, Email FROM Students;
```

**2. ALTER** - Modify existing database objects

```sql
-- Add Column
ALTER TABLE Students ADD PhoneNumber VARCHAR(15);
ALTER TABLE Students ADD COLUMN Address VARCHAR(200);

-- Drop Column
ALTER TABLE Students DROP COLUMN PhoneNumber;

-- Modify Column (Change datatype)
ALTER TABLE Students MODIFY COLUMN Name VARCHAR(150);
ALTER TABLE Students ALTER COLUMN GPA DECIMAL(4,2);

-- Rename Column
ALTER TABLE Students RENAME COLUMN Name TO FullName;
ALTER TABLE Students CHANGE Name FullName VARCHAR(100);

-- Add Constraint
ALTER TABLE Students ADD CONSTRAINT chk_gpa CHECK (GPA >= 0.0);
ALTER TABLE Students ADD PRIMARY KEY (StudentID);
ALTER TABLE Students ADD FOREIGN KEY (DeptID) REFERENCES Departments(DeptID);

-- Drop Constraint
ALTER TABLE Students DROP CONSTRAINT chk_gpa;
ALTER TABLE Students DROP PRIMARY KEY;
```

**3. DROP** - Delete database objects (structure + data)

```sql
-- Drop Table (permanently delete)
DROP TABLE Students;
DROP TABLE IF EXISTS Students;

-- Drop Database
DROP DATABASE university;

-- Drop Index
DROP INDEX idx_student_name;

-- Drop View
DROP VIEW StudentView;
```

**4. TRUNCATE** - Remove all records from table (keep structure)

```sql
-- Remove all data, keep table structure
TRUNCATE TABLE Students;

-- Difference from DELETE:
-- TRUNCATE: Faster, cannot rollback, resets auto-increment
-- DELETE: Slower, can rollback, maintains auto-increment
```

**5. RENAME** - Rename database objects

```sql
-- Rename Table
RENAME TABLE Students TO StudentRecords;
ALTER TABLE Students RENAME TO StudentRecords;

-- Rename Column (covered in ALTER)
```

---

### 2. DML (Data Manipulation Language)

**Purpose:** Manipulate data within tables (CRUD operations)

**Key Characteristics:**
- Changes are **NOT auto-committed** (can be rolled back)
- Affects data, not schema
- Requires explicit COMMIT to make permanent

---

#### DML Commands

**1. INSERT** - Add new records

```sql
-- Insert Single Row
INSERT INTO Students (StudentID, Name, Email, GPA)
VALUES (101, 'John Doe', 'john@uni.edu', 3.75);

-- Insert Multiple Rows
INSERT INTO Students (StudentID, Name, Email, GPA)
VALUES 
    (102, 'Jane Smith', 'jane@uni.edu', 3.90),
    (103, 'Bob Wilson', 'bob@uni.edu', 3.50),
    (104, 'Alice Brown', 'alice@uni.edu', 3.85);

-- Insert from Another Table
INSERT INTO StudentBackup
SELECT * FROM Students WHERE GPA > 3.5;

-- Insert with DEFAULT values
INSERT INTO Students (StudentID, Name) 
VALUES (105, 'Charlie');  -- Other columns get DEFAULT or NULL
```

**2. UPDATE** - Modify existing records

```sql
-- Update Single Column
UPDATE Students
SET GPA = 3.80
WHERE StudentID = 101;

-- Update Multiple Columns
UPDATE Students
SET Email = 'newemail@uni.edu', GPA = 3.95
WHERE StudentID = 102;

-- Update with Calculation
UPDATE Students
SET GPA = GPA + 0.1
WHERE GPA < 3.0;

-- Update All Rows (DANGEROUS!)
UPDATE Students
SET DeptID = 1;  -- Sets all students to DeptID 1

-- Update with Subquery
UPDATE Students
SET DeptID = (SELECT DeptID FROM Departments WHERE DeptName = 'Computer Science')
WHERE StudentID = 101;
```

**3. DELETE** - Remove records

```sql
-- Delete Specific Rows
DELETE FROM Students
WHERE StudentID = 101;

-- Delete with Condition
DELETE FROM Students
WHERE GPA < 2.0;

-- Delete All Rows (keeps structure)
DELETE FROM Students;  -- DANGEROUS! Deletes everything

-- Delete with Subquery
DELETE FROM Students
WHERE DeptID IN (SELECT DeptID FROM Departments WHERE DeptName = 'Closed');
```

---

### 3. DQL (Data Query Language)

**Purpose:** Retrieve data from database

**Key Characteristics:**
- Only SELECT statement
- Does not modify data
- Most frequently used SQL command

---

#### DQL Commands

**SELECT** - Retrieve data

```sql
-- Basic SELECT
SELECT * FROM Students;  -- Select all columns
SELECT Name, Email FROM Students;  -- Select specific columns

-- WHERE Clause (Filtering)
SELECT * FROM Students WHERE GPA > 3.5;
SELECT * FROM Students WHERE Name = 'John Doe';
SELECT * FROM Students WHERE GPA BETWEEN 3.0 AND 4.0;
SELECT * FROM Students WHERE DeptID IN (1, 2, 3);
SELECT * FROM Students WHERE Name LIKE 'J%';  -- Names starting with J
SELECT * FROM Students WHERE Email IS NULL;
SELECT * FROM Students WHERE GPA > 3.0 AND DeptID = 1;

-- ORDER BY (Sorting)
SELECT * FROM Students ORDER BY GPA DESC;
SELECT * FROM Students ORDER BY Name ASC;
SELECT * FROM Students ORDER BY DeptID, GPA DESC;

-- DISTINCT (Remove duplicates)
SELECT DISTINCT DeptID FROM Students;
SELECT DISTINCT DeptID, GPA FROM Students;

-- LIMIT / TOP (Limit results)
SELECT * FROM Students LIMIT 10;  -- MySQL
SELECT TOP 10 * FROM Students;    -- SQL Server
SELECT * FROM Students FETCH FIRST 10 ROWS ONLY;  -- Standard SQL

-- OFFSET (Skip rows)
SELECT * FROM Students LIMIT 10 OFFSET 20;  -- Skip 20, get next 10

-- Aggregate Functions
SELECT COUNT(*) FROM Students;
SELECT COUNT(DISTINCT DeptID) FROM Students;
SELECT AVG(GPA) FROM Students;
SELECT MAX(GPA) FROM Students;
SELECT MIN(GPA) FROM Students;
SELECT SUM(Credits) FROM Courses;

-- GROUP BY
SELECT DeptID, AVG(GPA) AS AvgGPA
FROM Students
GROUP BY DeptID;

SELECT DeptID, COUNT(*) AS StudentCount
FROM Students
GROUP BY DeptID
HAVING COUNT(*) > 10;  -- Filter groups

-- Joins
-- INNER JOIN
SELECT S.Name, D.DeptName
FROM Students S
INNER JOIN Departments D ON S.DeptID = D.DeptID;

-- LEFT JOIN
SELECT S.Name, D.DeptName
FROM Students S
LEFT JOIN Departments D ON S.DeptID = D.DeptID;

-- RIGHT JOIN
SELECT S.Name, D.DeptName
FROM Students S
RIGHT JOIN Departments D ON S.DeptID = D.DeptID;

-- FULL OUTER JOIN
SELECT S.Name, D.DeptName
FROM Students S
FULL OUTER JOIN Departments D ON S.DeptID = D.DeptID;

-- CROSS JOIN (Cartesian Product)
SELECT S.Name, C.CourseName
FROM Students S
CROSS JOIN Courses C;

-- Self Join
SELECT E1.Name AS Employee, E2.Name AS Manager
FROM Employees E1
JOIN Employees E2 ON E1.ManagerID = E2.EmployeeID;

-- Subqueries
SELECT Name FROM Students
WHERE GPA > (SELECT AVG(GPA) FROM Students);

SELECT Name FROM Students
WHERE DeptID IN (SELECT DeptID FROM Departments WHERE Budget > 100000);

-- UNION (Combine results)
SELECT Name FROM Students
UNION
SELECT Name FROM Faculty;

-- UNION ALL (Include duplicates)
SELECT Name FROM Students
UNION ALL
SELECT Name FROM Faculty;
```

---

### 4. DCL (Data Control Language)

**Purpose:** Control access to database (security)

**Key Characteristics:**
- Manages user permissions
- Used by Database Administrator (DBA)
- Implements security policies

---

#### DCL Commands

**1. GRANT** - Give permissions to users

```sql
-- Grant SELECT permission on a table
GRANT SELECT ON Students TO user1;

-- Grant multiple permissions
GRANT SELECT, INSERT, UPDATE ON Students TO user1;

-- Grant all permissions
GRANT ALL PRIVILEGES ON Students TO user1;

-- Grant permission on database
GRANT ALL PRIVILEGES ON DATABASE university TO user1;

-- Grant with GRANT OPTION (user can grant to others)
GRANT SELECT ON Students TO user1 WITH GRANT OPTION;

-- Grant to multiple users
GRANT SELECT ON Students TO user1, user2, user3;

-- Grant specific columns
GRANT SELECT (Name, Email) ON Students TO user1;
GRANT UPDATE (GPA) ON Students TO advisor_role;

-- Grant execution permission on stored procedure
GRANT EXECUTE ON PROCEDURE UpdateGPA TO user1;
```

**2. REVOKE** - Remove permissions from users

```sql
-- Revoke SELECT permission
REVOKE SELECT ON Students FROM user1;

-- Revoke multiple permissions
REVOKE SELECT, INSERT, UPDATE ON Students FROM user1;

-- Revoke all permissions
REVOKE ALL PRIVILEGES ON Students FROM user1;

-- Revoke with CASCADE (remove permissions user granted to others)
REVOKE SELECT ON Students FROM user1 CASCADE;

-- Revoke GRANT OPTION only
REVOKE GRANT OPTION FOR SELECT ON Students FROM user1;
```

---

### 5. TCL (Transaction Control Language)

**Purpose:** Manage transactions in database

**Key Characteristics:**
- Controls transaction execution
- Ensures data consistency
- Works with DML statements

---

#### TCL Commands

**1. COMMIT** - Save all changes permanently

```sql
-- Start transaction
BEGIN TRANSACTION;

-- Perform operations
INSERT INTO Students VALUES (101, 'John Doe', 'john@uni.edu', 3.75);
UPDATE Students SET GPA = 3.80 WHERE StudentID = 102;

-- Save changes permanently
COMMIT;

-- After COMMIT, changes cannot be rolled back
```

**2. ROLLBACK** - Undo changes since last COMMIT

```sql
-- Start transaction
BEGIN TRANSACTION;

-- Perform operations
DELETE FROM Students WHERE StudentID = 101;
UPDATE Students SET GPA = 0.0;  -- Mistake!

-- Undo all changes
ROLLBACK;

-- Database returns to state before BEGIN TRANSACTION
```

**3. SAVEPOINT** - Create checkpoint within transaction

```sql
-- Start transaction
BEGIN TRANSACTION;

-- First set of operations
INSERT INTO Students VALUES (101, 'John', 'john@uni.edu', 3.75);
SAVEPOINT sp1;

-- Second set of operations
INSERT INTO Students VALUES (102, 'Jane', 'jane@uni.edu', 3.90);
SAVEPOINT sp2;

-- Third set of operations
INSERT INTO Students VALUES (103, 'Bob', 'bob@uni.edu', 3.50);

-- Rollback to sp2 (undo only Bob's insert)
ROLLBACK TO SAVEPOINT sp2;

-- Rollback to sp1 (undo both Jane and Bob)
ROLLBACK TO SAVEPOINT sp1;

-- Commit remaining changes
COMMIT;
```

**4. SET TRANSACTION** - Set transaction properties

```sql
-- Set isolation level
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

-- Set as read-only
SET TRANSACTION READ ONLY;

-- Set as read-write
SET TRANSACTION READ WRITE;
```

---

### Comparison of SQL Sublanguages

| Category | Purpose | Auto-Commit | Can Rollback | Examples |
|----------|---------|-------------|--------------|----------|
| **DDL** | Define structure | ✅ Yes | ❌ No | CREATE, ALTER, DROP |
| **DML** | Manipulate data | ❌ No | ✅ Yes | INSERT, UPDATE, DELETE |
| **DQL** | Query data | N/A | N/A | SELECT |
| **DCL** | Control access | Varies | Varies | GRANT, REVOKE |
| **TCL** | Control transactions | ❌ No | N/A | COMMIT, ROLLBACK |

---

### Transaction Example: Bank Transfer

```sql
-- Transfer $500 from Account A to Account B

BEGIN TRANSACTION;

-- Step 1: Deduct from Account A
UPDATE Accounts 
SET Balance = Balance - 500 
WHERE AccountID = 'A001';

-- Check if sufficient balance
IF (SELECT Balance FROM Accounts WHERE AccountID = 'A001') < 0 THEN
    ROLLBACK;  -- Insufficient funds, undo
    PRINT 'Insufficient funds';
ELSE
    -- Step 2: Add to Account B
    UPDATE Accounts 
    SET Balance = Balance + 500 
    WHERE AccountID = 'B001';
    
    -- Step 3: Record transaction
    INSERT INTO TransactionLog VALUES ('Transfer', 500, NOW());
    
    COMMIT;  -- All successful, make permanent
    PRINT 'Transfer successful';
END IF;
```

---

### Best Practices

**DDL Best Practices:**
- ✅ Always backup before DROP or ALTER
- ✅ Use IF EXISTS / IF NOT EXISTS
- ✅ Test on development database first
- ⚠️ DDL cannot be rolled back!

**DML Best Practices:**
- ✅ Always use WHERE clause (except when intentional)
- ✅ Test SELECT before UPDATE/DELETE
- ✅ Use transactions for multiple related operations
- ✅ COMMIT or ROLLBACK explicitly

**DQL Best Practices:**
- ✅ Select only needed columns (avoid SELECT *)
- ✅ Use indexes on WHERE/JOIN columns
- ✅ Use LIMIT for large result sets
- ✅ Optimize complex queries

**DCL Best Practices:**
- ✅ Follow principle of least privilege
- ✅ Grant only necessary permissions
- ✅ Review permissions regularly
- ✅ Revoke when no longer needed

**TCL Best Practices:**
- ✅ Always COMMIT or ROLLBACK transactions
- ✅ Keep transactions short
- ✅ Use SAVEPOINT for complex operations
- ✅ Handle errors with ROLLBACK

---

## Normalization

### What is Normalization?

**Definition**: Normalization is the process of organizing data in a database to reduce redundancy and improve data integrity by decomposing tables into smaller, well-structured tables.

**Purpose:**
- ✅ **Eliminate data redundancy** (avoid storing same data multiple times)
- ✅ **Ensure data dependencies make sense** (logical relationships)
- ✅ **Improve data integrity** (consistency and accuracy)
- ✅ **Reduce anomalies** (insertion, update, deletion problems)
- ✅ **Optimize database design** (efficient storage)
- ✅ **Simplify queries** (well-organized structure)

**Key Concept**: Breaking down complex tables into simpler, related tables

---

### Why Normalize?

#### Problems with Unnormalized Data:

**Example: Unnormalized Student-Course Table**
```
StudentCourses Table:
┌────────┬────────┬─────────┬─────────┬──────────┬──────────┐
│StudentID│Name   │Dept     │Courses  │Instructor│InstrEmail│
├────────┼────────┼─────────┼─────────┼──────────┼──────────┤
│ 101    │ John   │ CS      │CS101,CS102│Dr.Smith, Dr.Jones│smith@u.edu,jones@u.edu│
│ 102    │ Jane   │ Math    │MATH201  │Dr.Brown  │brown@u.edu│
│ 103    │ Bob    │ CS      │CS101    │Dr.Smith  │smith@u.edu│
└────────┴────────┴─────────┴─────────┴──────────┴──────────┘
```

**Problems:**
1. **Redundancy**: Dr.Smith's email appears multiple times
2. **Update Anomaly**: Change Dr.Smith's email → must update multiple rows
3. **Insertion Anomaly**: Can't add new instructor without a student
4. **Deletion Anomaly**: Delete last student → lose instructor information
5. **Multi-valued attributes**: Courses stored as comma-separated (not atomic)

---

### Functional Dependencies

**Definition**: A relationship between attributes where one attribute (or set) uniquely determines another

**Notation**: `X → Y` (read as "X determines Y" or "Y is functionally dependent on X")

**Example:**
```
StudentID → Name, Dept, Email
- If you know StudentID, you can determine Name, Dept, Email

CourseID → CourseName, Credits, Instructor
- If you know CourseID, you can determine CourseName, Credits, Instructor

{StudentID, CourseID} → Grade
- The combination determines the grade
```

**Types:**

**1. Full Functional Dependency:**
- Y is fully dependent on X (entire X, not part of X)
- Example: `{StudentID, CourseID} → Grade`
- Grade depends on BOTH StudentID AND CourseID

**2. Partial Functional Dependency:**
- Y depends on part of X (only some attributes)
- Example: `{StudentID, CourseID} → StudentName`
- StudentName depends only on StudentID (part of composite key)

**3. Transitive Dependency:**
- X → Y and Y → Z, therefore X → Z
- Example: `StudentID → DeptID` and `DeptID → DeptName`, therefore `StudentID → DeptName`

---

### Normal Forms (Step-by-Step)

**Hierarchy:**
```
Unnormalized
    ↓
  1NF (First Normal Form)
    ↓
  2NF (Second Normal Form)
    ↓
  3NF (Third Normal Form)
    ↓
  BCNF (Boyce-Codd Normal Form)
    ↓
  4NF (Fourth Normal Form)
    ↓
  5NF (Fifth Normal Form)
```

Each form builds on the previous one. A table in 3NF is automatically in 2NF and 1NF.

---

### 1st Normal Form (1NF)

**Rules:**
1. ✅ Each column contains **atomic** (indivisible) values
2. ✅ Each column contains values of a **single type**
3. ✅ Each column has a **unique name**
4. ✅ Order of rows/columns doesn't matter
5. ✅ No repeating groups or arrays

**Violation Example (NOT in 1NF):**
```sql
-- BAD: Multiple values in single column
CREATE TABLE Students (
    StudentID INT,
    Name VARCHAR(100),
    Phones VARCHAR(200),        -- '555-0001, 555-0002, 555-0003'
    Courses VARCHAR(200)        -- 'CS101, MATH201, PHYS101'
);

-- Sample Data:
StudentID | Name | Phones                    | Courses
101       | John | 555-0001, 555-0002       | CS101, MATH201
102       | Jane | 555-0003                 | CS102
```

**Problems:**
- ❌ Can't easily search for specific phone number
- ❌ Hard to add/remove individual phone/course
- ❌ Can't enforce constraints
- ❌ Queries are complex

**Converted to 1NF (GOOD):**

**Method 1: Separate rows for multi-valued attributes**
```sql
CREATE TABLE Students (
    StudentID INT,
    Name VARCHAR(100),
    PRIMARY KEY (StudentID)
);

CREATE TABLE StudentPhones (
    StudentID INT,
    Phone VARCHAR(15),
    PRIMARY KEY (StudentID, Phone),
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID)
);

CREATE TABLE StudentCourses (
    StudentID INT,
    CourseID VARCHAR(10),
    PRIMARY KEY (StudentID, CourseID),
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID)
);

-- Sample Data:
-- Students:
101 | John
102 | Jane

-- StudentPhones:
101 | 555-0001
101 | 555-0002
102 | 555-0003

-- StudentCourses:
101 | CS101
101 | MATH201
102 | CS102
```

**Method 2: Flatten with repeated data**
```sql
-- Alternative (less optimal):
CREATE TABLE StudentData (
    StudentID INT,
    Name VARCHAR(100),
    Phone VARCHAR(15),
    CourseID VARCHAR(10),
    PRIMARY KEY (StudentID, Phone, CourseID)
);

-- Sample Data:
101 | John | 555-0001 | CS101
101 | John | 555-0001 | MATH201
101 | John | 555-0002 | CS101
101 | John | 555-0002 | MATH201
102 | Jane | 555-0003 | CS102
```

**Benefits of 1NF:**
- ✅ Easy to query specific values
- ✅ Can apply constraints
- ✅ Indexing possible
- ✅ Standard database operations work

---

### 2nd Normal Form (2NF)

**Rules:**
1. ✅ Must be in **1NF**
2. ✅ No **partial dependencies** (non-prime attributes must depend on entire candidate key)
3. ✅ Applies to tables with **composite primary keys**

**Key Concept:** All non-key attributes must depend on the ENTIRE primary key, not just part of it.

**Violation Example (NOT in 2NF):**
```sql
-- Composite Primary Key: (StudentID, CourseID)
CREATE TABLE Enrollments (
    StudentID INT,
    CourseID VARCHAR(10),
    StudentName VARCHAR(100),    -- Depends only on StudentID (partial)
    StudentMajor VARCHAR(50),    -- Depends only on StudentID (partial)
    CourseName VARCHAR(100),     -- Depends only on CourseID (partial)
    Instructor VARCHAR(100),     -- Depends only on CourseID (partial)
    Grade CHAR(2),               -- Depends on BOTH (full dependency)
    PRIMARY KEY (StudentID, CourseID)
);

-- Sample Data:
StudentID | CourseID | StudentName | StudentMajor | CourseName  | Instructor | Grade
101       | CS101    | John        | CS           | Intro to CS | Dr.Smith   | A
101       | MATH201  | John        | CS           | Calculus    | Dr.Jones   | B+
102       | CS101    | Jane        | Math         | Intro to CS | Dr.Smith   | A-
```

**Functional Dependencies:**
```
StudentID → StudentName, StudentMajor  (Partial - only part of PK)
CourseID → CourseName, Instructor      (Partial - only part of PK)
{StudentID, CourseID} → Grade          (Full - depends on entire PK)
```

**Problems:**
- ❌ **Update Anomaly**: Change John's major → update multiple rows
- ❌ **Insertion Anomaly**: Can't add course info without enrollment
- ❌ **Deletion Anomaly**: Delete last enrollment → lose course info
- ❌ **Redundancy**: StudentName, CourseName repeated

**Converted to 2NF (GOOD):**
```sql
-- Separate tables for each entity
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    StudentName VARCHAR(100),
    StudentMajor VARCHAR(50)
);

CREATE TABLE Courses (
    CourseID VARCHAR(10) PRIMARY KEY,
    CourseName VARCHAR(100),
    Instructor VARCHAR(100)
);

CREATE TABLE Enrollments (
    StudentID INT,
    CourseID VARCHAR(10),
    Grade CHAR(2),
    PRIMARY KEY (StudentID, CourseID),
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID),
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)
);

-- Sample Data:
-- Students:
101 | John | CS
102 | Jane | Math

-- Courses:
CS101   | Intro to CS | Dr.Smith
MATH201 | Calculus    | Dr.Jones

-- Enrollments:
101 | CS101   | A
101 | MATH201 | B+
102 | CS101   | A-
```

**Benefits of 2NF:**
- ✅ No partial dependencies
- ✅ Reduced redundancy
- ✅ No update/insertion/deletion anomalies related to partial dependencies
- ✅ Each table represents one entity

---

### 3rd Normal Form (3NF)

**Rules:**
1. ✅ Must be in **2NF**
2. ✅ No **transitive dependencies** (non-key attributes don't depend on other non-key attributes)
3. ✅ Every non-prime attribute must depend directly on the primary key

**Key Concept:** Non-key attributes should depend ONLY on the primary key, not on other non-key attributes.

**Violation Example (NOT in 3NF):**
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    DeptID INT,              -- Non-key attribute
    DeptName VARCHAR(100),   -- Depends on DeptID (transitive dependency)
    DeptLocation VARCHAR(100) -- Depends on DeptID (transitive dependency)
);

-- Sample Data:
EmpID | Name  | DeptID | DeptName | DeptLocation
101   | John  | 1      | IT       | Building A
102   | Jane  | 1      | IT       | Building A
103   | Bob   | 2      | HR       | Building B
104   | Alice | 2      | HR       | Building B
```

**Functional Dependencies:**
```
EmpID → Name, DeptID               (Direct)
DeptID → DeptName, DeptLocation    (Direct)
EmpID → DeptName, DeptLocation     (Transitive via DeptID)
```

**Transitive Dependency:** `EmpID → DeptID → DeptName`

**Problems:**
- ❌ **Update Anomaly**: Change IT location → update multiple rows
- ❌ **Insertion Anomaly**: Can't add department without employee
- ❌ **Deletion Anomaly**: Delete last employee → lose department info
- ❌ **Redundancy**: DeptName and DeptLocation repeated

**Converted to 3NF (GOOD):**
```sql
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(100),
    DeptID INT,
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
);

CREATE TABLE Departments (
    DeptID INT PRIMARY KEY,
    DeptName VARCHAR(100),
    DeptLocation VARCHAR(100)
);

-- Sample Data:
-- Employees:
101 | John  | 1
102 | Jane  | 1
103 | Bob   | 2
104 | Alice | 2

-- Departments:
1 | IT | Building A
2 | HR | Building B
```

**Benefits of 3NF:**
- ✅ No transitive dependencies
- ✅ Each table represents one entity concept
- ✅ No redundancy of non-key attributes
- ✅ No anomalies

**3NF is generally considered "good enough" for most practical applications.**

---

### Boyce-Codd Normal Form (BCNF)

**Rules:**
1. ✅ Must be in **3NF**
2. ✅ For every functional dependency X → Y, **X must be a superkey**
3. ✅ Stricter version of 3NF

**Key Concept:** Left side of every functional dependency must be a candidate key.

**Difference from 3NF:** BCNF doesn't allow dependencies where the determinant is not a candidate key, even if the dependency is not transitive.

**Violation Example (3NF but NOT in BCNF):**
```sql
-- CourseInstructor table
CREATE TABLE CourseInstructor (
    StudentID INT,
    CourseID VARCHAR(10),
    Instructor VARCHAR(100),
    PRIMARY KEY (StudentID, CourseID)
);

-- Constraint: Each instructor teaches only ONE course
-- But a course can have multiple instructors

-- Sample Data:
StudentID | CourseID | Instructor
101       | CS101    | Dr.Smith
101       | CS102    | Dr.Jones
102       | CS101    | Dr.Smith
102       | MATH201  | Dr.Brown
```

**Functional Dependencies:**
```
{StudentID, CourseID} → Instructor     (PK determines Instructor) ✓
Instructor → CourseID                  (Each instructor teaches one course) ✗
                                       (Instructor is NOT a superkey)
```

**Problem:** `Instructor → CourseID` violates BCNF because Instructor is not a superkey.

**Converted to BCNF (GOOD):**
```sql
CREATE TABLE InstructorCourse (
    Instructor VARCHAR(100) PRIMARY KEY,
    CourseID VARCHAR(10),
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)
);

CREATE TABLE StudentEnrollment (
    StudentID INT,
    Instructor VARCHAR(100),
    PRIMARY KEY (StudentID, Instructor),
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID),
    FOREIGN KEY (Instructor) REFERENCES InstructorCourse(Instructor)
);

-- Sample Data:
-- InstructorCourse:
Dr.Smith | CS101
Dr.Jones | CS102
Dr.Brown | MATH201

-- StudentEnrollment:
101 | Dr.Smith
101 | Dr.Jones
102 | Dr.Smith
102 | Dr.Brown
```

**Benefits of BCNF:**
- ✅ Handles anomalies that 3NF might miss
- ✅ Every determinant is a candidate key
- ✅ Strongest normal form for most practical purposes

**Note:** Most tables in 3NF are also in BCNF. BCNF matters in special cases.

---

### 4th Normal Form (4NF)

**Rules:**
1. ✅ Must be in **BCNF**
2. ✅ No **multi-valued dependencies** (MVD)
3. ✅ Table should not have multiple independent multi-valued facts about an entity

**Key Concept:** A table should not store two or more independent multi-valued facts about an entity.

**Violation Example (NOT in 4NF):**
```sql
-- Student has multiple phones AND multiple skills (independent)
CREATE TABLE StudentInfo (
    StudentID INT,
    Phone VARCHAR(15),
    Skill VARCHAR(50),
    PRIMARY KEY (StudentID, Phone, Skill)
);

-- Sample Data:
StudentID | Phone     | Skill
101       | 555-0001  | Java
101       | 555-0001  | Python
101       | 555-0002  | Java
101       | 555-0002  | Python    -- Cartesian product problem
102       | 555-0003  | C++
```

**Problem:** Phones and Skills are **independent** but stored together
- If Student 101 has 2 phones and 3 skills → 6 rows (2 × 3 Cartesian product)
- Adding a new phone → must duplicate with all skills

**Multi-Valued Dependencies:**
```
StudentID →→ Phone    (Student has multiple phones)
StudentID →→ Skill    (Student has multiple skills)
```

**Converted to 4NF (GOOD):**
```sql
CREATE TABLE StudentPhones (
    StudentID INT,
    Phone VARCHAR(15),
    PRIMARY KEY (StudentID, Phone),
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID)
);

CREATE TABLE StudentSkills (
    StudentID INT,
    Skill VARCHAR(50),
    PRIMARY KEY (StudentID, Skill),
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID)
);

-- Sample Data:
-- StudentPhones:
101 | 555-0001
101 | 555-0002
102 | 555-0003

-- StudentSkills:
101 | Java
101 | Python
102 | C++
```

**Benefits of 4NF:**
- ✅ Separates independent multi-valued facts
- ✅ Reduces redundancy from Cartesian products
- ✅ Easier to maintain independent attributes

---

### 5th Normal Form (5NF) / Project-Join Normal Form (PJNF)

**Rules:**
1. ✅ Must be in **4NF**
2. ✅ No **join dependencies**
3. ✅ Table cannot be further decomposed without loss of information

**Key Concept:** Complex concept rarely used in practice. Deals with decomposing tables that can be reconstructed by joining smaller tables.

**Use Case:** Extremely rare in real-world applications. Most databases don't need to go beyond BCNF or 4NF.

---

### Normalization Summary Table

| Normal Form | Key Requirement | Eliminates |
|-------------|----------------|------------|
| **1NF** | Atomic values, no repeating groups | Multi-valued attributes |
| **2NF** | 1NF + No partial dependencies | Partial dependencies on composite keys |
| **3NF** | 2NF + No transitive dependencies | Transitive dependencies |
| **BCNF** | 3NF + Every determinant is superkey | Anomalies in 3NF edge cases |
| **4NF** | BCNF + No multi-valued dependencies | Independent multi-valued facts |
| **5NF** | 4NF + No join dependencies | Complex join dependencies |

---

### Denormalization

**Definition:** Intentionally introducing redundancy to improve read performance

**When to Denormalize:**
- ✅ Read-heavy applications (more SELECT, fewer UPDATE/INSERT/DELETE)
- ✅ Reporting and analytics databases
- ✅ Data warehouses
- ✅ Performance critical queries
- ✅ Reduce number of JOINs

**Example:**
```sql
-- Normalized (3NF):
SELECT o.OrderID, c.Name, c.Email, o.TotalAmount
FROM Orders o
JOIN Customers c ON o.CustomerID = c.CustomerID;

-- Denormalized (store customer name in Orders):
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT,
    CustomerName VARCHAR(100),  -- Denormalized (redundant)
    CustomerEmail VARCHAR(100), -- Denormalized (redundant)
    TotalAmount DECIMAL(10,2)
);

-- Faster query (no JOIN):
SELECT OrderID, CustomerName, CustomerEmail, TotalAmount
FROM Orders;
```

**Trade-offs:**

| Aspect | Normalized | Denormalized |
|--------|-----------|--------------|
| **Storage** | Less (no redundancy) | More (redundancy) |
| **Read Speed** | Slower (JOINs) | Faster (no JOINs) |
| **Write Speed** | Faster | Slower (update multiple places) |
| **Data Integrity** | Easier | Harder (must sync) |
| **Consistency** | Guaranteed | Risk of inconsistency |
| **Maintenance** | Easier | Harder |

**Best Practice:** 
- Normalize by default (3NF)
- Denormalize selectively for performance when needed
- Use materialized views or caching instead when possible

---

### Real-World Example: E-Commerce Database Normalization

#### Unnormalized:
```
OrderTable:
OrderID | CustomerName | CustomerEmail | CustomerPhone | ProductName | ProductPrice | Quantity | TotalPrice
```

#### After 1NF (Atomic values):
```
Orders:
OrderID | CustomerID | OrderDate

OrderItems:
OrderID | ProductID | Quantity | Price

Customers:
CustomerID | Name | Email

CustomerPhones:
CustomerID | Phone
```

#### After 2NF (No partial dependencies):
```
Orders:
OrderID (PK) | CustomerID (FK) | OrderDate

OrderItems:
OrderID (PK, FK) | ProductID (PK, FK) | Quantity | Price

Customers:
CustomerID (PK) | Name | Email

Products:
ProductID (PK) | ProductName | Price

CustomerPhones:
CustomerID (FK) | Phone
```

#### After 3NF (No transitive dependencies):
```
Orders:
OrderID (PK) | CustomerID (FK) | OrderDate | ShippingAddressID (FK)

OrderItems:
OrderID (PK, FK) | ProductID (PK, FK) | Quantity | UnitPrice

Customers:
CustomerID (PK) | Name | Email

Products:
ProductID (PK) | ProductName | CategoryID (FK) | Price

Categories:
CategoryID (PK) | CategoryName | Description

Addresses:
AddressID (PK) | Street | City | State | ZipCode

CustomerPhones:
CustomerID (FK) | Phone
```

---

### Quick Decision Guide

**Choose Normal Form Based on:**

```
Simple Application (Blog, Todo App)
└─> Use 3NF (sufficient for most cases)

Enterprise Application (E-commerce, Banking)
└─> Use 3NF or BCNF

Data Warehouse / Reporting
└─> Consider denormalization (2NF or even 1NF with redundancy)

Real-time Analytics
└─> Heavy denormalization acceptable

Financial / Critical Data
└─> Strict 3NF or BCNF (data integrity crucial)
```

---

### Key Takeaways

1. **1NF**: Atomic values only (no arrays/lists in columns)
2. **2NF**: Eliminate partial dependencies (applies to composite keys)
3. **3NF**: Eliminate transitive dependencies (non-key → non-key)
4. **BCNF**: Every determinant is a superkey (stricter 3NF)
5. **4NF**: Eliminate multi-valued dependencies
6. **3NF is the sweet spot** for most applications
7. **Denormalize deliberately** when performance requires it
8. **Always start with normalization**, then optimize

**Best Practice:**
- Design in 3NF
- Test performance
- Denormalize specific tables/queries if needed
- Document denormalization decisions
- Use caching/indexes before denormalizing

---

## Transactions and Concurrency

### Transaction
- A logical unit of work that contains one or more SQL statements
- Must satisfy ACID properties

---

## ACID Properties

### What is ACID?

**ACID** is an acronym that stands for:
- **A**tomicity
- **C**onsistency
- **I**solation
- **D**urability

These are the four fundamental properties that guarantee reliable transaction processing in a database management system.

> **"ACID properties ensure that database transactions are processed reliably and maintain data integrity even in the face of errors, power failures, or concurrent access."**

---

### 1. Atomicity (All or Nothing)

#### Definition
**Atomicity** ensures that a transaction is treated as a single, indivisible unit of work. Either **all** operations in the transaction complete successfully, or **none** of them do.

> **"A transaction is atomic - it cannot be subdivided."**

#### Key Concepts
- ✅ **All or Nothing**: Complete success or complete failure
- ✅ **No Partial Completion**: Can't have half-done transactions
- ✅ **Rollback on Failure**: Automatic undo if anything goes wrong
- ✅ **Transaction Boundaries**: Clear start (BEGIN) and end (COMMIT/ROLLBACK)

#### Real-World Analogy
Imagine buying a coffee with your debit card:
- ☕ Deduct money from your account
- 💳 Add money to coffee shop's account
- 🧾 Record the transaction

If the power goes out after deducting from your account but before crediting the shop, atomicity ensures **both** operations are rolled back. You don't lose money, and the shop doesn't get paid - the transaction never happened.

#### Example 1: Bank Transfer

**Without Atomicity:**
```sql
-- This is DANGEROUS without transaction management!
UPDATE accounts SET balance = balance - 1000 WHERE account_id = 101;
-- ⚡ POWER FAILURE HERE! Second update never happens
UPDATE accounts SET balance = balance + 1000 WHERE account_id = 202;
```

**Result**: Account 101 loses $1000, but Account 202 never receives it! 💸 Money disappears!

**With Atomicity:**
```sql
START TRANSACTION;

UPDATE accounts SET balance = balance - 1000 WHERE account_id = 101;
UPDATE accounts SET balance = balance + 1000 WHERE account_id = 202;

-- If any error occurs, both updates are rolled back
COMMIT;
```

**Result**: Either both accounts are updated, or neither is. Money is conserved! ✅

#### Example 2: E-commerce Order

```sql
START TRANSACTION;

-- Step 1: Create order
INSERT INTO orders (customer_id, order_date, status, total_amount)
VALUES (5, NOW(), 'Pending', 299.99);

SET @order_id = LAST_INSERT_ID();

-- Step 2: Add order items
INSERT INTO order_items (order_id, product_id, quantity, price)
VALUES 
    (@order_id, 101, 2, 149.99),
    (@order_id, 205, 1, 49.99);

-- Step 3: Update inventory
UPDATE products SET stock_quantity = stock_quantity - 2 WHERE product_id = 101;
UPDATE products SET stock_quantity = stock_quantity - 1 WHERE product_id = 205;

-- Step 4: Process payment
INSERT INTO payments (order_id, amount, payment_method, status)
VALUES (@order_id, 299.99, 'Credit Card', 'Completed');

-- If ANY step fails, ALL steps are rolled back
COMMIT;
```

**Atomicity Guarantee**: 
- If payment fails → order not created, inventory not reduced ✅
- If inventory update fails → order not created, payment not processed ✅
- If anything fails → complete rollback to initial state ✅

#### Example 3: Rollback on Error

```sql
START TRANSACTION;

UPDATE employee SET salary = salary * 1.1 WHERE department = 'Sales';

-- Oops! Made a mistake, need to undo
ROLLBACK;

-- All changes are undone, salary unchanged ✅
```

#### How DBMS Implements Atomicity

1. **Transaction Log (Write-Ahead Log - WAL)**
   - Records all changes before applying them
   - Used for rollback and recovery
   
   ```
   [LOG] BEGIN TRANSACTION T1
   [LOG] UPDATE accounts SET balance = 4000 WHERE id = 101 (Old: 5000)
   [LOG] UPDATE accounts SET balance = 6000 WHERE id = 202 (Old: 5000)
   [LOG] COMMIT TRANSACTION T1
   ```

2. **Shadow Paging (Shadow Copy Scheme)**
   - Creates a copy of data pages
   - Changes made to copy
   - Original kept until commit
   - *See detailed section below on Shadow Paging*

3. **Undo/Redo Logs**
   - **Undo Log**: Information to reverse changes
   - **Redo Log**: Information to reapply changes
   - Used for crash recovery

#### Atomicity Commands

```sql
-- Start a transaction
START TRANSACTION;  -- or BEGIN;

-- Your SQL statements here
UPDATE ...
INSERT ...
DELETE ...

-- Commit if all successful
COMMIT;

-- Or rollback if there's an error
ROLLBACK;
```

#### Savepoints (Partial Rollback)

```sql
START TRANSACTION;

UPDATE accounts SET balance = balance - 100 WHERE account_id = 101;

SAVEPOINT sp1;

UPDATE accounts SET balance = balance + 100 WHERE account_id = 202;

-- Oops, wrong account! Rollback to savepoint
ROLLBACK TO SAVEPOINT sp1;

-- Now update the correct account
UPDATE accounts SET balance = balance + 100 WHERE account_id = 203;

COMMIT;
```

---

### 2. Consistency (Correctness)

#### Definition
**Consistency** ensures that a transaction brings the database from one **valid state** to another valid state, maintaining all defined rules, constraints, and integrity requirements.

> **"Database must remain in a consistent state before and after the transaction."**

#### Key Concepts
- ✅ **Integrity Constraints Maintained**: All rules are enforced
- ✅ **Valid State Transitions**: No invalid intermediate states visible
- ✅ **Business Rules Enforced**: Domain-specific rules are maintained
- ✅ **Referential Integrity**: Foreign key relationships preserved

#### Types of Consistency Rules

1. **Entity Integrity**: Primary keys cannot be NULL
2. **Referential Integrity**: Foreign keys must reference existing records
3. **Domain Constraints**: Values must be within allowed range
4. **User-Defined Constraints**: Custom business rules

#### Example 1: Account Balance Constraint

```sql
-- Constraint: Account balance cannot be negative
ALTER TABLE accounts 
ADD CONSTRAINT chk_balance CHECK (balance >= 0);

START TRANSACTION;

UPDATE accounts SET balance = balance - 1000 WHERE account_id = 101;
UPDATE accounts SET balance = balance + 1000 WHERE account_id = 202;

-- If first update would make balance negative, transaction fails
-- Database remains consistent ✅
COMMIT;
```

**Scenario:**
- Account 101 has balance: $500
- Try to transfer $1000 to Account 202
- ❌ Transaction **fails** because balance would be -$500
- ✅ Database remains **consistent** - no negative balances

#### Example 2: Referential Integrity

```sql
-- Orders must reference existing customers
START TRANSACTION;

INSERT INTO orders (order_id, customer_id, order_date, total)
VALUES (1001, 999, NOW(), 199.99);

-- If customer_id 999 doesn't exist in customers table:
-- ❌ Transaction FAILS
-- ✅ No orphaned orders - consistency maintained!

COMMIT;
```

#### Example 3: Business Rule Consistency

```sql
-- Business Rule: Total order amount must equal sum of items
START TRANSACTION;

INSERT INTO orders (order_id, customer_id, total_amount)
VALUES (1001, 5, 299.99);

INSERT INTO order_items (order_id, product_id, quantity, unit_price)
VALUES 
    (1001, 101, 2, 100.00),  -- 2 × $100 = $200
    (1001, 102, 1, 99.99);   -- 1 × $99.99 = $99.99
    -- Total: $299.99 ✅ Matches order total

-- Trigger or constraint validates total
COMMIT;
```

#### Example 4: Inventory Consistency

```sql
-- Ensure inventory never goes negative
CREATE TRIGGER check_inventory
BEFORE UPDATE ON products
FOR EACH ROW
BEGIN
    IF NEW.stock_quantity < 0 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Insufficient inventory';
    END IF;
END;

START TRANSACTION;

-- Product 101 has 5 items in stock
UPDATE products SET stock_quantity = stock_quantity - 10 
WHERE product_id = 101;

-- ❌ Trigger fires, transaction fails
-- ✅ Inventory remains consistent (still 5 items)
ROLLBACK;
```

#### Example 5: Sum Consistency (Double-Entry Bookkeeping)

```sql
-- Accounting rule: Debits must equal Credits
START TRANSACTION;

-- Debit entry
INSERT INTO journal_entries (account, type, amount, transaction_id)
VALUES ('Cash', 'DEBIT', 1000, 'T123');

-- Credit entry
INSERT INTO journal_entries (account, type, amount, transaction_id)
VALUES ('Revenue', 'CREDIT', 1000, 'T123');

-- Constraint: Sum of debits = Sum of credits for each transaction
-- Check constraint validates this
COMMIT;
```

#### How DBMS Implements Consistency

1. **Constraint Checking**
   ```sql
   -- DBMS automatically checks these before commit
   - PRIMARY KEY constraints
   - FOREIGN KEY constraints
   - UNIQUE constraints
   - CHECK constraints
   - NOT NULL constraints
   ```

2. **Triggers**
   ```sql
   -- Custom validation logic
   CREATE TRIGGER validate_transaction
   BEFORE INSERT ON transactions
   FOR EACH ROW
   BEGIN
       -- Validate business rules
   END;
   ```

3. **Transaction Validation**
   - DBMS validates all constraints at commit time
   - If any constraint violated → ROLLBACK
   - If all valid → COMMIT

#### Consistency Levels

| Level | Description | Example |
|-------|-------------|---------|
| **Entity** | Single table constraints | NOT NULL, CHECK |
| **Referential** | Cross-table relationships | FOREIGN KEY |
| **Business** | Application-specific rules | Account balance >= minimum |
| **Temporal** | Time-based consistency | Order date ≤ Ship date |

---

### 3. Isolation (Independence)

#### Definition
**Isolation** ensures that concurrent transactions execute independently without interfering with each other. The intermediate state of a transaction is invisible to other transactions.

> **"Transactions are isolated from each other - as if they're running sequentially, even when concurrent."**

#### Key Concepts
- ✅ **Concurrent Execution**: Multiple transactions run simultaneously
- ✅ **No Interference**: One transaction doesn't see uncommitted changes of another
- ✅ **Serializable Result**: Same result as if transactions ran one after another
- ✅ **Isolation Levels**: Trade-off between consistency and performance

#### The Problem: Concurrency Issues

Without proper isolation, concurrent transactions can cause:

**1. Dirty Read** - Reading uncommitted data
```sql
-- Transaction T1
START TRANSACTION;
UPDATE accounts SET balance = 5000 WHERE account_id = 101;
-- NOT YET COMMITTED

-- Transaction T2 (running concurrently)
SELECT balance FROM accounts WHERE account_id = 101;
-- Reads 5000 (uncommitted data) 🔴 DIRTY READ!

-- T1 rolls back
ROLLBACK;  -- Balance actually still original value!

-- T2 now has incorrect data!
```

**2. Non-Repeatable Read** - Same query, different results
```sql
-- Transaction T1
START TRANSACTION;
SELECT balance FROM accounts WHERE account_id = 101;
-- Reads: 1000

-- Transaction T2 (commits between T1's reads)
UPDATE accounts SET balance = 2000 WHERE account_id = 101;
COMMIT;

-- Transaction T1 reads again
SELECT balance FROM accounts WHERE account_id = 101;
-- Reads: 2000 🔴 DIFFERENT VALUE!
COMMIT;
```

**3. Phantom Read** - New rows appear
```sql
-- Transaction T1
START TRANSACTION;
SELECT COUNT(*) FROM orders WHERE customer_id = 5;
-- Returns: 10

-- Transaction T2
INSERT INTO orders (customer_id, ...) VALUES (5, ...);
COMMIT;

-- Transaction T1 reads again
SELECT COUNT(*) FROM orders WHERE customer_id = 5;
-- Returns: 11 🔴 PHANTOM ROW!
COMMIT;
```

**4. Lost Update** - Overwriting changes
```sql
-- Both read balance = 1000
-- Transaction T1
UPDATE accounts SET balance = balance + 100;  -- Wants 1100

-- Transaction T2  
UPDATE accounts SET balance = balance + 200;  -- Wants 1200

-- Final balance: 1200 🔴 T1's update LOST!
-- Should be: 1300
```

#### Isolation Levels

SQL standard defines four isolation levels:

| Level | Dirty Read | Non-Repeatable Read | Phantom Read | Performance |
|-------|------------|---------------------|--------------|-------------|
| **READ UNCOMMITTED** | ✗ Possible | ✗ Possible | ✗ Possible | 🚀 Fastest |
| **READ COMMITTED** | ✓ Prevented | ✗ Possible | ✗ Possible | 🏃 Fast |
| **REPEATABLE READ** | ✓ Prevented | ✓ Prevented | ✗ Possible | 🚶 Moderate |
| **SERIALIZABLE** | ✓ Prevented | ✓ Prevented | ✓ Prevented | 🐌 Slowest |

#### Example 1: READ UNCOMMITTED (Lowest)

```sql
-- Transaction T1
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
START TRANSACTION;

-- Can read uncommitted data from other transactions
SELECT * FROM accounts WHERE account_id = 101;
-- May see dirty data! 🔴

COMMIT;
```

**Use Case**: Reporting queries where approximate data is acceptable

#### Example 2: READ COMMITTED (Default)

```sql
-- Transaction T1
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
START TRANSACTION;

-- Only sees committed data
SELECT balance FROM accounts WHERE account_id = 101;
-- Reads: 1000 ✅

-- Another transaction updates and commits
-- T2: UPDATE accounts SET balance = 2000 WHERE account_id = 101; COMMIT;

-- T1 reads again
SELECT balance FROM accounts WHERE account_id = 101;
-- Reads: 2000 (different value - non-repeatable read)

COMMIT;
```

**Use Case**: Most common default level for general applications

#### Example 3: REPEATABLE READ

```sql
-- Transaction T1
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
START TRANSACTION;

SELECT balance FROM accounts WHERE account_id = 101;
-- Reads: 1000 ✅

-- Another transaction updates and commits
-- T2: UPDATE accounts SET balance = 2000 WHERE account_id = 101; COMMIT;

-- T1 reads again
SELECT balance FROM accounts WHERE account_id = 101;
-- Still reads: 1000 ✅ (repeatable)

COMMIT;
```

**Use Case**: Financial calculations requiring consistent reads

#### Example 4: SERIALIZABLE (Highest)

```sql
-- Transaction T1
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
START TRANSACTION;

SELECT * FROM orders WHERE customer_id = 5;
-- Returns 10 orders

-- Another transaction tries to insert
-- T2: INSERT INTO orders (customer_id, ...) VALUES (5, ...);
-- T2 BLOCKS until T1 completes! 🔒

SELECT * FROM orders WHERE customer_id = 5;
-- Still returns 10 orders ✅ (no phantoms)

COMMIT;
-- Now T2 can proceed
```

**Use Case**: Critical operations requiring absolute consistency

#### Locking Mechanisms

**1. Shared Lock (S-Lock / Read Lock)**
```sql
-- Multiple transactions can hold shared locks
-- Used for SELECT statements

SELECT * FROM accounts WHERE account_id = 101 LOCK IN SHARE MODE;
```

**2. Exclusive Lock (X-Lock / Write Lock)**
```sql
-- Only one transaction can hold exclusive lock
-- Blocks all other transactions

SELECT * FROM accounts WHERE account_id = 101 FOR UPDATE;
```

**3. Two-Phase Locking (2PL)**

**Growing Phase**: Acquire locks, don't release any
**Shrinking Phase**: Release locks, don't acquire any

```sql
START TRANSACTION;

-- Growing Phase: Acquire locks
SELECT balance FROM accounts WHERE id = 101 FOR UPDATE;  -- X-lock
SELECT balance FROM accounts WHERE id = 202 FOR UPDATE;  -- X-lock

-- Perform operations
UPDATE accounts SET balance = balance - 100 WHERE id = 101;
UPDATE accounts SET balance = balance + 100 WHERE id = 202;

-- Shrinking Phase: Release locks
COMMIT;  -- All locks released
```

#### Example: Preventing Lost Updates

```sql
-- Both transactions use locking
-- Transaction T1
START TRANSACTION;
SELECT balance FROM accounts WHERE account_id = 101 FOR UPDATE;  -- Gets lock
-- balance = 1000
UPDATE accounts SET balance = balance + 100;  -- 1100
COMMIT;  -- Releases lock

-- Transaction T2 (runs concurrently)
START TRANSACTION;
SELECT balance FROM accounts WHERE account_id = 101 FOR UPDATE;
-- ⏳ WAITS for T1 to release lock
-- Gets lock after T1 commits
-- balance = 1100 (sees T1's update)
UPDATE accounts SET balance = balance + 200;  -- 1300 ✅
COMMIT;

-- Final balance: 1300 ✅ No lost updates!
```

#### Deadlock Example

```sql
-- Transaction T1
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE account_id = 101;  -- Locks 101
-- Waiting...
UPDATE accounts SET balance = balance + 100 WHERE account_id = 202;  -- Needs lock on 202

-- Transaction T2 (running concurrently)
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE account_id = 202;  -- Locks 202
-- Waiting...
UPDATE accounts SET balance = balance + 100 WHERE account_id = 101;  -- Needs lock on 101

-- 🔒 DEADLOCK! T1 waits for T2, T2 waits for T1
-- DBMS detects deadlock and aborts one transaction
```

**Deadlock Prevention**: Always acquire locks in the same order!

---

### 4. Durability (Permanence)

#### Definition
**Durability** ensures that once a transaction is committed, its changes are **permanent** and will survive any subsequent system failures (crashes, power loss, etc.).

> **"Once committed, data is safe - even if the system crashes immediately after."**

#### Key Concepts
- ✅ **Permanent Changes**: Committed data survives crashes
- ✅ **Write-Ahead Logging**: Changes logged before applied
- ✅ **Recovery Mechanisms**: Can restore database after failure
- ✅ **Non-Volatile Storage**: Data persisted to disk

#### Example 1: Bank Transaction Durability

```sql
START TRANSACTION;

UPDATE accounts SET balance = balance - 1000 WHERE account_id = 101;
UPDATE accounts SET balance = balance + 1000 WHERE account_id = 202;

COMMIT;  -- ✅ Transaction committed

-- ⚡ POWER FAILURE HAPPENS HERE!
-- 💾 After restart, both account updates are still present
-- Durability guarantees the committed changes survived the crash!
```

#### Example 2: E-commerce Order

```sql
START TRANSACTION;

INSERT INTO orders (customer_id, order_date, total_amount)
VALUES (5, NOW(), 299.99);

INSERT INTO order_items (order_id, product_id, quantity)
VALUES (LAST_INSERT_ID(), 101, 2);

UPDATE products SET stock_quantity = stock_quantity - 2 
WHERE product_id = 101;

COMMIT;  -- ✅ Order is now permanent

-- 🔥 Server catches fire!
-- 💾 After recovery, the order still exists
-- Customer won't lose their order!
```

#### How DBMS Implements Durability

**1. Write-Ahead Logging (WAL)**

```
Before writing data to disk:
1. Write changes to transaction log
2. Flush log to non-volatile storage
3. Then write actual data to database files
```

**Log Entry Example:**
```
[2025-11-11 10:15:30] BEGIN TRANSACTION T1
[2025-11-11 10:15:31] UPDATE accounts SET balance = 4000 WHERE id = 101
[2025-11-11 10:15:31] OLD VALUE: 5000
[2025-11-11 10:15:32] UPDATE accounts SET balance = 6000 WHERE id = 202
[2025-11-11 10:15:32] OLD VALUE: 5000
[2025-11-11 10:15:33] COMMIT TRANSACTION T1
```

**2. Checkpointing**

Periodically, DBMS creates checkpoints:
- Flushes all changes from memory to disk
- Records checkpoint in log
- Reduces recovery time after crash

```
[CHECKPOINT START] 10:15:00
- All transactions before this point are on disk
- Recovery only needs to replay transactions after checkpoint
[CHECKPOINT END] 10:15:05
```

**3. Recovery Process After Crash**

```
1. Read transaction log
2. Identify committed transactions
3. REDO: Reapply committed transactions not yet on disk
4. UNDO: Rollback uncommitted transactions
5. Database restored to consistent state
```

#### Example 3: Recovery Scenario

```sql
-- Before crash:
Transaction T1: BEGIN → UPDATE → UPDATE → COMMIT ✅
Transaction T2: BEGIN → INSERT → INSERT → (CRASH!) ❌
Transaction T3: BEGIN → DELETE → COMMIT ✅

-- After restart, recovery process:
- T1: REDO (ensure changes are applied) ✅
- T2: UNDO (rollback incomplete transaction) 🔄
- T3: REDO (ensure changes are applied) ✅
```

#### Storage Layers for Durability

```
Application
    ↓
Database Buffer (Memory) ← Fast but volatile
    ↓
Write-Ahead Log (Disk) ← Ensures durability
    ↓
Database Files (Disk) ← Permanent storage
    ↓
Backup Storage ← Additional safety
```

#### Durability Trade-offs

**1. Synchronous Commit (Full Durability)**
```sql
-- Wait for data to be written to disk before returning success
SET synchronous_commit = ON;

START TRANSACTION;
UPDATE accounts SET balance = 5000 WHERE account_id = 101;
COMMIT;  -- Waits for disk write ✅ Durable but slower
```

**2. Asynchronous Commit (Better Performance)**
```sql
-- Return success immediately, write to disk later
SET synchronous_commit = OFF;

START TRANSACTION;
UPDATE accounts SET balance = 5000 WHERE account_id = 101;
COMMIT;  -- Returns immediately 🚀 Faster but risk of data loss
```

**3. Group Commit**
```sql
-- Batch multiple transaction commits
-- Write multiple transactions' logs in one disk operation
-- Balance between performance and durability
```

#### Durability Levels

| Level | Description | Use Case |
|-------|-------------|----------|
| **Full Durability** | Wait for disk flush | Financial transactions |
| **Delayed Durability** | Periodic flush | High-throughput logging |
| **Replicated Durability** | Multiple copies | Mission-critical systems |
| **Backup Durability** | Regular backups | Disaster recovery |

---

### ACID Properties Summary

| Property | Question | Ensures | Implementation |
|----------|----------|---------|----------------|
| **Atomicity** | All or nothing? | Complete or rollback | Transaction log, Undo/Redo |
| **Consistency** | Valid state? | Rules maintained | Constraints, Triggers |
| **Isolation** | Independent? | No interference | Locks, MVCC, Isolation levels |
| **Durability** | Permanent? | Survives crashes | WAL, Checkpoints, Backups |

### ACID in Action: Complete Example

```sql
-- Real-world money transfer with all ACID properties
DELIMITER //
CREATE PROCEDURE TransferMoney(
    IN from_account INT,
    IN to_account INT,
    IN amount DECIMAL(10,2)
)
BEGIN
    -- Error handler for ATOMICITY
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Transfer failed - rolled back';
    END;
    
    -- ISOLATION: Set appropriate level
    SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
    
    -- ATOMICITY: Start transaction
    START TRANSACTION;
    
    -- CONSISTENCY: Check constraints
    IF amount <= 0 THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Amount must be positive';
    END IF;
    
    IF NOT EXISTS(SELECT 1 FROM accounts WHERE account_id = from_account) THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Source account not found';
    END IF;
    
    IF NOT EXISTS(SELECT 1 FROM accounts WHERE account_id = to_account) THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Destination account not found';
    END IF;
    
    -- ISOLATION: Lock accounts for update
    SELECT balance FROM accounts 
    WHERE account_id = from_account FOR UPDATE;
    
    -- CONSISTENCY: Check sufficient balance
    IF (SELECT balance FROM accounts WHERE account_id = from_account) < amount THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Insufficient funds';
    END IF;
    
    -- ATOMICITY: Both operations or none
    UPDATE accounts SET balance = balance - amount 
    WHERE account_id = from_account;
    
    UPDATE accounts SET balance = balance + amount 
    WHERE account_id = to_account;
    
    -- Log the transfer
    INSERT INTO transaction_log (from_account, to_account, amount, timestamp)
    VALUES (from_account, to_account, amount, NOW());
    
    -- DURABILITY: Commit ensures permanence
    COMMIT;
    
    -- ✅ All ACID properties satisfied!
END //
DELIMITER ;

-- Usage
CALL TransferMoney(101, 202, 1000.00);
```

### Benefits of ACID Properties

1. **Data Integrity**: ✅ Database always in consistent state
2. **Reliability**: ✅ No partial updates or data loss
3. **Concurrent Access**: ✅ Multiple users safely access data
4. **Error Recovery**: ✅ Automatic rollback on failures
5. **Trust**: ✅ Critical applications rely on ACID guarantees

### ACID vs BASE

| ACID (Traditional RDBMS) | BASE (NoSQL Systems) |
|--------------------------|----------------------|
| **A**tomicity | **B**asically Available |
| **C**onsistency | **S**oft state |
| **I**solation | **E**ventual consistency |
| **D**urability | Higher scalability |
| Strong consistency | Weak consistency |
| Vertical scaling | Horizontal scaling |
| Examples: MySQL, PostgreSQL | Examples: MongoDB, Cassandra |

### When to Use ACID?

✅ **Use ACID when:**
- Financial transactions (banking, payments)
- Inventory management
- Booking systems (flights, hotels)
- Medical records
- Legal documents
- Any scenario where data integrity is critical

❌ **Consider alternatives when:**
- Social media feeds (eventual consistency OK)
- Analytics and logging (approximate data acceptable)
- Caching layers
- High-volume, low-value data
- Extreme scalability requirements

---

## How to Maintain Atomicity and Durability

### Overview

**Atomicity** and **Durability** are two critical ACID properties that require sophisticated mechanisms to maintain. Understanding how DBMS implements these properties is essential for database reliability.

```
┌──────────────────────────────────────────────────┐
│  ATOMICITY: All operations succeed or all fail   │
│  DURABILITY: Committed data survives crashes     │
└──────────────────────────────────────────────────┘
              ↓
    ┌─────────────────────┐
    │  Implementation     │
    │  Techniques         │
    └─────────────────────┘
              ↓
    ┌─────────┴─────────┐
    ↓                   ↓
[Atomicity]        [Durability]
    ↓                   ↓
- Log-based         - Write-Ahead
- Shadow Paging       Logging (WAL)
- Undo/Redo Logs    - Checkpointing
- Savepoints        - Replication
                    - Backups
```

---

## Maintaining Atomicity

### What Atomicity Requires

For a transaction to be atomic, the DBMS must:
1. ✅ Execute all operations or none
2. ✅ Rollback partial changes on failure
3. ✅ Maintain consistent state even during crashes
4. ✅ Ensure no intermediate states are visible

---

### Technique 1: Write-Ahead Logging (WAL) for Atomicity

**Concept**: Log all changes BEFORE applying them to the database. Use logs to rollback if needed.

#### How WAL Maintains Atomicity

**Step 1: Before Transaction Starts**
```
Database: Account 101 = $5000, Account 202 = $3000
Log File: Empty
```

**Step 2: Transaction Begins**
```sql
START TRANSACTION;
```

**Log Entry:**
```
[2025-11-11 10:00:00] <START T1>
```

**Step 3: First Operation**
```sql
UPDATE accounts SET balance = balance - 1000 WHERE account_id = 101;
```

**Log Entry (BEFORE applying change):**
```
[2025-11-11 10:00:01] <T1, Account 101, 5000, 4000>
                       ^    ^            ^     ^
                       |    |            |     New Value
                       |    |            Old Value
                       |    Record ID
                       Transaction ID
```

**Step 4: Apply Change**
```
Memory Buffer: Account 101 = $4000 (changed)
Disk: Account 101 = $5000 (unchanged yet)
```

**Step 5: Second Operation**
```sql
UPDATE accounts SET balance = balance + 1000 WHERE account_id = 202;
```

**Log Entry:**
```
[2025-11-11 10:00:02] <T1, Account 202, 3000, 4000>
```

**Step 6: Commit or Rollback**

**Option A: COMMIT**
```sql
COMMIT;
```

**Log Entry:**
```
[2025-11-11 10:00:03] <COMMIT T1>
```

**Actions:**
1. Write COMMIT record to log
2. Flush log to disk (force write)
3. Apply changes to database
4. Transaction complete ✅

**Option B: ROLLBACK**
```sql
ROLLBACK;
```

**Log Entry:**
```
[2025-11-11 10:00:03] <ABORT T1>
```

**Actions:**
1. Read log backwards
2. Find all operations of T1
3. Restore old values:
   - Account 101: 4000 → 5000 (restored)
   - Account 202: 4000 → 3000 (restored)
4. Transaction aborted ✅

#### Complete WAL Example

```sql
-- Transaction T1: Transfer $1000
START TRANSACTION;  -- Log: <START T1>

UPDATE accounts SET balance = balance - 1000 WHERE account_id = 101;
-- Log: <T1, accounts, account_id=101, old_balance=5000, new_balance=4000>

UPDATE accounts SET balance = balance + 1000 WHERE account_id = 202;
-- Log: <T1, accounts, account_id=202, old_balance=3000, new_balance=4000>

-- ⚡ Crash here! No COMMIT logged
-- After restart:
-- Recovery Manager reads log
-- Sees START T1 but no COMMIT T1
-- Performs UNDO: Rolls back all T1 operations
-- Atomicity maintained! ✅
```

**WAL Log Format:**

```
Transaction Log File:
┌─────────────────────────────────────────────────────────┐
│ LSN  | Type    | TransID | Table    | RecordID | Old | New│
├─────────────────────────────────────────────────────────┤
│ 100  | BEGIN   | T1      | -        | -        | -   | - │
│ 101  | UPDATE  | T1      | accounts | 101      | 5000|4000│
│ 102  | UPDATE  | T1      | accounts | 202      | 3000|4000│
│ 103  | COMMIT  | T1      | -        | -        | -   | - │
└─────────────────────────────────────────────────────────┘
LSN = Log Sequence Number (unique identifier)
```

---

### Technique 2: Undo Logs

**Purpose**: Store information needed to **reverse** operations (for atomicity)

#### Undo Log Structure

```
Before executing operation:
1. Write <START T> to log
2. Write <T, X, old_value> BEFORE changing X
3. Execute operation
4. Write <COMMIT T> or <ABORT T>
```

#### Undo Log Example

```sql
START TRANSACTION;  -- Write: <START T1>

-- Operation 1
UPDATE products SET price = 29.99 WHERE product_id = 50;
-- Before executing, write: <T1, products.price[50], 24.99>
-- Then execute: price changes to 29.99

-- Operation 2
DELETE FROM temp_orders WHERE order_id = 999;
-- Before executing, write: <T1, temp_orders[999], <entire_row_data>>
-- Then execute: row deleted

COMMIT;  -- Write: <COMMIT T1>
```

**If Rollback Needed:**
```python
# Pseudocode: Undo Process
def undo_transaction(transaction_id):
    log_entries = read_log_backwards(transaction_id)
    
    for entry in log_entries:
        if entry.type == "UPDATE":
            restore_value(entry.record, entry.old_value)
        elif entry.type == "DELETE":
            restore_row(entry.table, entry.old_row)
        elif entry.type == "INSERT":
            delete_row(entry.table, entry.record_id)
    
    write_log("<ABORT {}>".format(transaction_id))
```

#### Undo Log Rules

```
Rule 1: Write log record BEFORE making change
Rule 2: Log must be flushed to disk BEFORE changing database
Rule 3: Only committed transactions are permanent
Rule 4: Uncommitted transactions are undone during recovery
```

---

### Technique 3: Shadow Paging for Atomicity

**Concept**: Never modify original data; make changes to copies.

```
Original Database Pages (Shadow Pages)
        ↓
    [Protected - Never Modified]
        ↓
    Create Copies
        ↓
    Modify Copies
        ↓
    Commit: Switch Pointer ✅
    Rollback: Discard Copies 🔄
```

**Example:**
```sql
START TRANSACTION;

-- Original Page: Account 101 = 5000
-- Create Shadow Copy
-- Modify Shadow Copy: Account 101 = 4000

COMMIT;
-- Atomic pointer switch: Shadow copy becomes current
-- Old page can be discarded

-- OR --

ROLLBACK;
-- Discard shadow copy
-- Original page still current
-- No changes made ✅
```

**Atomicity Guarantee**: Either all pages switch (commit) or none do (rollback)

---

### Technique 4: Two-Phase Commit (2PC) for Distributed Atomicity

**Used when**: Transaction spans multiple databases or systems

#### Phases

**Phase 1: Prepare Phase**
```
Coordinator → All Participants: "Can you commit?"

Participant 1: "YES" (ready to commit)
Participant 2: "YES" (ready to commit)
Participant 3: "NO"  (error occurred)

If ANY participant says NO → ABORT
If ALL say YES → Proceed to Phase 2
```

**Phase 2: Commit Phase**
```
If all YES:
    Coordinator → All: "COMMIT"
    All participants commit

If any NO:
    Coordinator → All: "ABORT"
    All participants rollback
```

#### Example: Distributed Bank Transfer

```sql
-- Transfer $1000 from Bank A (Account 101) to Bank B (Account 202)

-- Coordinator starts 2PC
PREPARE TRANSACTION;

-- Phase 1: Prepare
Bank A: UPDATE accounts SET balance = balance - 1000 WHERE id = 101;
        → "YES, ready to commit"
        
Bank B: UPDATE accounts SET balance = balance + 1000 WHERE id = 202;
        → "YES, ready to commit"

-- Phase 2: Commit (all said YES)
COMMIT PREPARED;

Bank A: COMMIT ✅
Bank B: COMMIT ✅

-- Atomicity across both banks maintained! ✅
```

**If one fails:**
```sql
-- Phase 1: Prepare
Bank A: "YES, ready"
Bank B: "NO, constraint violation" ❌

-- Phase 2: Abort (one said NO)
ROLLBACK PREPARED;

Bank A: ROLLBACK 🔄
Bank B: ROLLBACK 🔄

-- Both banks rolled back - atomicity maintained! ✅
```

---

### Technique 5: Savepoints (Partial Atomicity)

**Purpose**: Allow partial rollback within a transaction

```sql
START TRANSACTION;

INSERT INTO orders (order_id, customer_id) VALUES (1001, 5);  -- ✅

SAVEPOINT after_order;

INSERT INTO order_items (order_id, product_id, quantity) 
VALUES (1001, 101, 2);  -- ✅

INSERT INTO order_items (order_id, product_id, quantity) 
VALUES (1001, 999, 1);  -- ❌ Error: Product 999 doesn't exist

-- Rollback to savepoint (keeps order, discards failed items)
ROLLBACK TO SAVEPOINT after_order;

-- Fix and retry
INSERT INTO order_items (order_id, product_id, quantity) 
VALUES (1001, 102, 1);  -- ✅

COMMIT;  -- Order and corrected items committed ✅
```

**Atomic Units:**
- Entire transaction is atomic
- Each savepoint creates a sub-atomic boundary
- Can rollback to any savepoint

---

## Maintaining Durability

### What Durability Requires

For committed data to be durable, the DBMS must:
1. ✅ Persist changes to non-volatile storage
2. ✅ Survive system crashes, power failures
3. ✅ Guarantee recovery after any failure
4. ✅ Ensure committed data is never lost

---

### Technique 1: Write-Ahead Logging (WAL) for Durability

**WAL Rule**: Log records must be written to stable storage BEFORE database changes.

```
┌────────────────────────────────────────┐
│  Transaction Changes                   │
└────────────────────────────────────────┘
              ↓
┌────────────────────────────────────────┐
│  1. Write to Transaction Log (Disk)    │ ← MUST happen first
└────────────────────────────────────────┘
              ↓
┌────────────────────────────────────────┐
│  2. Write to Database (Disk)           │ ← Can happen later
└────────────────────────────────────────┘
```

#### Why WAL Ensures Durability

```sql
START TRANSACTION;

UPDATE accounts SET balance = 5000 WHERE account_id = 101;

COMMIT;
-- Step 1: Write COMMIT to log (force to disk) ✅
-- Step 2: Return success to user
-- Step 3: Write data to database (can be delayed)
```

**Crash Scenario:**
```
1. Transaction commits
2. COMMIT logged to disk ✅
3. User sees "Success"
4. ⚡ CRASH before data written to database!

After restart:
- Recovery manager reads log
- Sees committed transaction T1
- REDO: Reapplies changes from log
- Durability maintained! ✅
```

#### WAL Implementation

```python
def commit_transaction(transaction):
    # Step 1: Write all log records to disk
    for log_entry in transaction.log_entries:
        write_to_log(log_entry)
    
    # Step 2: Write COMMIT record
    commit_record = create_commit_record(transaction.id)
    write_to_log(commit_record)
    
    # Step 3: FORCE log to disk (fsync)
    force_log_to_disk()  # Critical for durability!
    
    # Step 4: Return success
    # Data can be written to database later (lazy)
    return "SUCCESS"
```

---

### Technique 2: Force and No-Steal Policies

#### Buffer Management Policies

**FORCE Policy**: Write all modified pages to disk at commit
- ✅ Durability: Changes on disk before commit completes
- ❌ Performance: Slow, lots of disk I/O

**NO-FORCE Policy**: Don't force writes at commit (use WAL)
- ✅ Performance: Fast commits
- ✅ Durability: Guaranteed by log
- Most modern DBMS use NO-FORCE

**STEAL Policy**: Can write uncommitted changes to disk
- ✅ Performance: Better memory management
- ❌ Complexity: Need UNDO for atomicity

**NO-STEAL Policy**: Don't write uncommitted changes
- ✅ Simplicity: No UNDO needed
- ❌ Memory: Need large buffer pool

#### Combinations

| Policy | Atomicity | Durability | Performance | Used By |
|--------|-----------|------------|-------------|---------|
| **FORCE + NO-STEAL** | Easy (no UNDO) | Easy (on disk) | Poor | Simple systems |
| **NO-FORCE + STEAL** | Need UNDO | Need REDO | Best | Modern DBMS |
| **FORCE + STEAL** | Need UNDO | Easy | Moderate | Rare |
| **NO-FORCE + NO-STEAL** | Easy | Need REDO | Poor memory | Rare |

**Most Modern DBMS: NO-FORCE + STEAL**
```sql
-- Allows:
- Fast commits (NO-FORCE)
- Efficient memory use (STEAL)
- Requires: UNDO + REDO logs
```

---

### Technique 3: Redo Logs

**Purpose**: Store information needed to **reapply** committed transactions (for durability)

#### Redo Log Structure

```
After executing operation:
1. Write <T, X, new_value> to log
2. Write <COMMIT T> to log
3. Force log to disk
4. Can write to database later
```

#### Redo Log Example

```sql
START TRANSACTION;  -- Log: <START T1>

UPDATE products SET price = 29.99 WHERE product_id = 50;
-- Log: <T1, products.price[50], 29.99>

UPDATE products SET stock = 95 WHERE product_id = 50;
-- Log: <T1, products.stock[50], 95>

COMMIT;
-- Log: <COMMIT T1>
-- Force log to disk ✅
-- Return success (database write can be delayed)

-- ⚡ Crash before database write!

-- After restart:
-- Recovery: REDO T1 (reapply changes from log)
-- Durability maintained! ✅
```

#### REDO Process

```python
def redo_committed_transactions():
    log_entries = read_log_forward()
    committed_transactions = []
    
    # Find all committed transactions
    for entry in log_entries:
        if entry.type == "COMMIT":
            committed_transactions.append(entry.transaction_id)
    
    # Redo all operations of committed transactions
    for entry in log_entries:
        if entry.transaction_id in committed_transactions:
            if entry.type == "UPDATE":
                apply_update(entry.record, entry.new_value)
            elif entry.type == "INSERT":
                apply_insert(entry.table, entry.row_data)
            elif entry.type == "DELETE":
                apply_delete(entry.table, entry.record_id)
```

---

### Technique 4: Checkpointing

**Problem**: Logs grow indefinitely, recovery takes too long

**Solution**: Periodic checkpoints save database state

#### Checkpoint Process

```
1. Stop accepting new transactions
2. Complete all active transactions
3. Flush all modified pages to disk
4. Write checkpoint record to log
5. Resume accepting transactions
```

**Checkpoint Record:**
```
<CHECKPOINT [T1, T3, T5]>
     ^           ^
     |           Active transactions at checkpoint
     Checkpoint marker
```

#### Recovery with Checkpoints

```
Transaction Timeline:
T1: ────[start]────[commit]────────────
T2: ──────────[start]────[commit]──────
T3: ────────────────[start]──[CRASH]──
                         ↑
                    [CHECKPOINT]

Recovery Process:
1. Find most recent checkpoint
2. Only need to process transactions after checkpoint
3. T1: Before checkpoint, already on disk ✅ (skip)
4. T2: After checkpoint, committed → REDO ✅
5. T3: After checkpoint, uncommitted → UNDO 🔄

Fast recovery! Only process T2 and T3, not T1
```

#### Types of Checkpoints

**1. Consistent Checkpoint**
```sql
-- Stop all transactions
-- Flush all changes
-- Write checkpoint
-- Resume
-- Simple but blocks transactions during checkpoint
```

**2. Fuzzy Checkpoint**
```sql
-- Allow transactions to continue during checkpoint
-- Mark dirty pages
-- Gradually flush to disk
-- Non-blocking but more complex
-- Used by most modern DBMS
```

**3. Incremental Checkpoint**
```sql
-- Checkpoint only changed pages
-- Faster than full checkpoint
-- More frequent checkpoints possible
```

---

### Technique 5: Replication for Durability

**Concept**: Keep multiple copies of data on different servers

#### Synchronous Replication

```
Primary Database:
    ↓
[Update Record]
    ↓
Replicate to Replicas: Wait for confirmation
    ↓
Replica 1: [Write] → Acknowledge ✅
Replica 2: [Write] → Acknowledge ✅
    ↓
Primary: COMMIT (all replicas confirmed)
```

**Durability Guarantee**: Data on multiple servers before commit

```sql
-- Client updates record
UPDATE accounts SET balance = 5000 WHERE account_id = 101;

-- Primary database:
1. Writes to local log
2. Sends to Replica 1 → Waits for ACK
3. Sends to Replica 2 → Waits for ACK
4. Both ACK received → COMMIT ✅
5. Client sees success

-- ⚡ Primary server catches fire!
-- Data safe on Replica 1 and Replica 2 ✅
```

#### Asynchronous Replication

```
Primary Database:
    ↓
[Update Record]
    ↓
COMMIT immediately (don't wait for replicas)
    ↓
Asynchronously replicate to replicas
```

**Trade-off:**
- ✅ Better performance (no waiting)
- ❌ Weaker durability (can lose data if primary fails before replication)

---

### Technique 6: Backups for Long-Term Durability

#### Backup Types

**1. Full Backup**
```bash
# Complete database copy
mysqldump --all-databases > full_backup_2025-11-11.sql

# Restore
mysql < full_backup_2025-11-11.sql
```

**2. Incremental Backup**
```bash
# Only changes since last backup
mysqlbackup --incremental --incremental-base=full_backup

# Restore
1. Restore full backup
2. Apply incremental backups in order
```

**3. Point-in-Time Recovery**
```sql
-- Restore to specific time
-- Use: Full backup + Transaction logs

1. Restore full backup from 2025-11-10
2. Replay transaction logs from 2025-11-10 to 2025-11-11 09:30
3. Database restored to exact state at 09:30 ✅
```

---

### Technique 7: Storage-Level Durability

#### RAID (Redundant Array of Independent Disks)

**RAID 1: Mirroring**
```
Write to Disk 1: [Data] ✅
Write to Disk 2: [Data] ✅ (mirror)

If Disk 1 fails → Use Disk 2 ✅
Durability maintained!
```

**RAID 5: Parity**
```
Disk 1: [Data Block A]
Disk 2: [Data Block B]
Disk 3: [Parity: A XOR B]

If any disk fails → Reconstruct from parity ✅
```

#### Battery-Backed Write Cache

```
Server has battery backup
    ↓
Write to cache (confirmed as durable)
    ↓
⚡ Power failure
    ↓
Battery keeps cache alive
    ↓
Power restored
    ↓
Cache flushed to disk ✅
```

---

## Combined Atomicity + Durability: ARIES Algorithm

**ARIES** = Algorithms for Recovery and Isolation Exploiting Semantics

Used by most modern DBMS (DB2, SQL Server, PostgreSQL)

### ARIES Components

1. **Write-Ahead Logging**: Log before data
2. **Redo**: Repeat history during recovery
3. **Undo**: Rollback uncommitted transactions
4. **Checkpointing**: Reduce recovery time

### ARIES Recovery Process

```
After Crash:

Phase 1: ANALYSIS
- Read log from last checkpoint
- Identify which transactions committed
- Identify which transactions were active

Phase 2: REDO
- Replay ALL operations (committed + uncommitted)
- Restore database to state at crash time
- Ensures DURABILITY ✅

Phase 3: UNDO
- Rollback uncommitted transactions
- Ensures ATOMICITY ✅

Result: Consistent database state!
```

### ARIES Example

```
Transaction Log:
100: <START T1>
101: <T1, UPDATE, Account 101, old=5000, new=4000>
102: <START T2>
103: <T2, UPDATE, Account 202, old=3000, new=3500>
104: <COMMIT T1>
105: <T2, UPDATE, Account 203, old=2000, new=2500>
106: <CHECKPOINT [T2]>
107: <START T3>
108: <T3, INSERT, Order 999, ...>
[CRASH]

Recovery:

Analysis Phase:
- Last checkpoint: 106
- T1: Committed (before checkpoint) ✅
- T2: Active at checkpoint, no commit → Uncommitted ❌
- T3: Started after checkpoint, no commit → Uncommitted ❌

Redo Phase:
- Redo from checkpoint (106) forward:
  - Redo LSN 107: Start T3
  - Redo LSN 108: Insert Order 999
- All operations reapplied

Undo Phase:
- Undo T2: Reverse LSN 105, 103
  - Account 202: 3500 → 3000
  - Account 203: 2500 → 2000
- Undo T3: Reverse LSN 108
  - Delete Order 999

Final State:
- T1: Committed ✅ (DURABILITY)
- T2: Rolled back 🔄 (ATOMICITY)
- T3: Rolled back 🔄 (ATOMICITY)
```

---

## Best Practices for Maintaining Atomicity and Durability

### For Atomicity ✅

1. **Always Use Transactions**
```sql
-- ❌ BAD: No transaction
UPDATE accounts SET balance = balance - 100 WHERE id = 101;
UPDATE accounts SET balance = balance + 100 WHERE id = 202;

-- ✅ GOOD: Wrapped in transaction
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE id = 101;
UPDATE accounts SET balance = balance + 100 WHERE id = 202;
COMMIT;
```

2. **Handle Errors Properly**
```python
try:
    conn.execute("START TRANSACTION")
    conn.execute("UPDATE ...")
    conn.execute("UPDATE ...")
    conn.execute("COMMIT")
except Exception as e:
    conn.execute("ROLLBACK")  # Ensure atomicity
    raise e
```

3. **Use Savepoints for Complex Transactions**
```sql
START TRANSACTION;
-- Operation 1
SAVEPOINT sp1;
-- Operation 2 (might fail)
-- If fails: ROLLBACK TO sp1
-- If succeeds: Continue
COMMIT;
```

4. **Keep Transactions Short**
```sql
-- ❌ BAD: Long transaction
START TRANSACTION;
-- Complex calculations (30 seconds)
-- User input (waiting...)
-- Multiple operations
COMMIT;

-- ✅ GOOD: Short transaction
-- Do calculations outside transaction
START TRANSACTION;
-- Quick operations only
COMMIT;
```

### For Durability ✅

1. **Enable WAL**
```sql
-- PostgreSQL
ALTER SYSTEM SET wal_level = 'replica';

-- MySQL
SET GLOBAL sync_binlog = 1;
SET GLOBAL innodb_flush_log_at_trx_commit = 1;
```

2. **Configure Fsync**
```sql
-- Ensure logs flushed to disk
SET synchronous_commit = ON;  -- PostgreSQL
SET innodb_flush_log_at_trx_commit = 1;  -- MySQL
```

3. **Use Replication**
```sql
-- Primary-Replica setup
-- At least 2 copies of data
PRIMARY → REPLICA1
       → REPLICA2
```

4. **Regular Backups**
```bash
# Daily full backup
0 2 * * * /usr/bin/mysqldump --all-databases > /backup/daily.sql

# Hourly incremental
0 * * * * /usr/bin/mysqlbackup --incremental
```

5. **Use RAID for Storage**
```
RAID 1 (Mirroring) or RAID 10
- Survives single disk failure
- Better durability
```

6. **Monitor Disk Health**
```bash
# Check disk status
smartctl -H /dev/sda

# Monitor disk I/O
iostat -x 1
```

---

## Summary: Atomicity vs Durability Techniques

| Property | Technique | Purpose | When Applied |
|----------|-----------|---------|--------------|
| **Atomicity** | Undo Logs | Rollback changes | Before operations |
| **Atomicity** | Shadow Paging | Copy-on-write | During transaction |
| **Atomicity** | 2PC | Distributed atomicity | Distributed systems |
| **Atomicity** | Savepoints | Partial rollback | Within transaction |
| **Durability** | WAL | Survive crashes | At commit |
| **Durability** | Redo Logs | Reapply changes | After crash |
| **Durability** | Checkpointing | Fast recovery | Periodically |
| **Durability** | Replication | Multiple copies | Continuously |
| **Durability** | Backups | Long-term safety | Scheduled |
| **Both** | ARIES | Complete recovery | After any failure |

---

## Key Takeaways

### Atomicity Maintenance 🔄

1. **Log First**: Write to log before changing data
2. **Undo Capability**: Keep old values for rollback
3. **All or Nothing**: Either complete or rollback entire transaction
4. **Error Handling**: Always use try-catch with rollback
5. **Short Transactions**: Minimize atomicity window

### Durability Maintenance 💾

1. **Force Log to Disk**: Ensure commit logged before success
2. **Write-Ahead Logging**: Log before database changes
3. **Redundancy**: Multiple copies (replication, RAID)
4. **Checkpoints**: Periodic snapshots for fast recovery
5. **Backups**: Regular backups for disaster recovery

### Combined Strategy 🛡️

```
Transaction Execution:
1. BEGIN → Log: <START T>
2. Operations → Log: <T, operation, old, new>
3. COMMIT decision → Log: <COMMIT T>
4. Force log to disk → DURABILITY ✅
5. Return success
6. Later: Write to database
7. If crash before step 6 → REDO from log → DURABILITY ✅
8. If error at any point → UNDO from log → ATOMICITY ✅
```

**Remember:**
> "Atomicity ensures no partial updates; Durability ensures committed updates survive. WAL + ARIES provides both!"

---

### Transaction States

#### What are Transaction States?

A **transaction** goes through various states during its lifetime in a database system. Understanding these states is crucial for managing transactions and handling errors effectively.

---

#### Transaction State Diagram

```
                    BEGIN
                      ↓
                 ┌─────────┐
                 │  ACTIVE │ ← Transaction is executing
                 └─────────┘
                      ↓
        ┌─────────────┴──────────────┐
        ↓                            ↓
   [SUCCESS]                    [FAILURE]
        ↓                            ↓
┌──────────────────┐          ┌─────────┐
│ PARTIALLY        │          │ FAILED  │
│ COMMITTED        │          └─────────┘
└──────────────────┘                ↓
        ↓                       ROLLBACK
   [COMMIT]                          ↓
        ↓                      ┌─────────┐
┌──────────────┐               │ ABORTED │
│  COMMITTED   │               └─────────┘
└──────────────┘                     ↓
        ↓                      [TERMINATED]
  [TERMINATED]                       ↓
        ↓                           END
       END
```

---

#### The Five Transaction States

### 1. Active State

**Definition**: The initial state when a transaction begins execution. The transaction is actively performing read/write operations.

**Characteristics:**
- ✅ Transaction has started with `BEGIN` or `START TRANSACTION`
- ✅ SQL statements are being executed
- ✅ Read and write operations are in progress
- ✅ Changes are being made in the database buffer
- ❌ Changes NOT yet permanently saved to disk

**Example:**
```sql
START TRANSACTION;  -- Enters ACTIVE state
-- Transaction is now ACTIVE

UPDATE accounts SET balance = balance - 100 WHERE account_id = 101;
-- Still ACTIVE, executing operations

INSERT INTO transaction_log (account_id, amount, timestamp) 
VALUES (101, -100, NOW());
-- Still ACTIVE

-- Transaction remains in ACTIVE state until all operations complete
```

**What Happens:**
- Transaction reads data from database
- Modifications stored in memory buffer
- Locks acquired on required resources
- Transaction log entries created

**Duration**: From `BEGIN` until last statement executes

---

### 2. Partially Committed State

**Definition**: The transaction has executed its final operation but changes are not yet permanently written to the database. This is a **temporary state** between completing operations and final commit.

**Characteristics:**
- ✅ All operations completed successfully
- ✅ Final statement executed
- ✅ Changes in memory buffer
- ⏳ Waiting for final commit to disk
- ❌ Not yet permanent

**Example:**
```sql
START TRANSACTION;  -- → ACTIVE

UPDATE accounts SET balance = balance - 100 WHERE account_id = 101;
UPDATE accounts SET balance = balance + 100 WHERE account_id = 202;
-- All operations completed

-- → PARTIALLY COMMITTED state (internal)
-- DBMS preparing to commit

COMMIT;  -- → COMMITTED state
```

**What Happens:**
1. Last SQL statement finishes execution
2. System verifies all constraints
3. All data written to transaction log
4. Preparing to flush to permanent storage
5. Waiting for commit confirmation

**Critical Point**: 
- If system crashes here, recovery manager will check logs
- Can either REDO (if commit recorded) or UNDO (if not)

**Duration**: Very brief - milliseconds between last operation and commit

---

### 3. Committed State

**Definition**: The transaction has **successfully completed** and all changes are permanently saved to the database. This is a **final state**.

**Characteristics:**
- ✅ All operations executed successfully
- ✅ Changes permanently written to disk
- ✅ Transaction log marked as COMMITTED
- ✅ All locks released
- ✅ Changes visible to other transactions
- ✅ Cannot be rolled back

**Example:**
```sql
START TRANSACTION;  -- → ACTIVE

UPDATE accounts SET balance = balance - 1000 WHERE account_id = 101;
UPDATE accounts SET balance = balance + 1000 WHERE account_id = 202;

-- Verify changes before commit
SELECT balance FROM accounts WHERE account_id IN (101, 202);

COMMIT;  -- → COMMITTED state ✅

-- Transaction successfully completed!
-- Changes are now permanent and durable
```

**What Happens:**
1. COMMIT statement issued
2. All changes flushed to disk
3. Transaction log marked as COMMITTED
4. All acquired locks released
5. Transaction removed from active transaction table
6. Other transactions can now see these changes

**Durability Guarantee:**
```sql
COMMIT;  -- ✅ Success message

-- ⚡ Power failure immediately after!
-- 💾 Changes still persist after restart
-- Durability property ensures this!
```

**Duration**: Permanent end state - transaction lifecycle complete

---

### 4. Failed State

**Definition**: The transaction **cannot proceed** further due to an error, constraint violation, or system issue. This is an **intermediate failure state**.

**Characteristics:**
- ❌ Error occurred during execution
- ❌ Cannot continue normal execution
- ⏳ Waiting to be aborted
- 🔄 Will transition to ABORTED state
- 🔙 Rollback will be initiated

**Common Causes:**

**1. Constraint Violations:**
```sql
START TRANSACTION;  -- → ACTIVE

-- Account balance constraint: balance >= 0
UPDATE accounts SET balance = balance - 1000 WHERE account_id = 101;
-- If balance would become negative:
-- → FAILED state
-- ERROR: Check constraint violation

-- Transaction will be rolled back
```

**2. Deadlock Detection:**
```sql
-- Transaction T1
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE account_id = 101;  -- Lock 101
-- Waiting for lock on 202...
UPDATE accounts SET balance = balance + 100 WHERE account_id = 202;

-- Transaction T2 (concurrent)
START TRANSACTION;
UPDATE accounts SET balance = balance - 50 WHERE account_id = 202;  -- Lock 202
-- Waiting for lock on 101...
UPDATE accounts SET balance = balance + 50 WHERE account_id = 101;

-- ⚠️ DEADLOCK! One transaction → FAILED state
-- DBMS chooses one to abort
```

**3. Syntax or Runtime Errors:**
```sql
START TRANSACTION;  -- → ACTIVE

UPDATE accounts SET balance = balance - 100 WHERE account_id = 101;

-- Typo in column name
UPDATE accounts SET balence = balance + 100 WHERE account_id = 202;
-- → FAILED state
-- ERROR: Unknown column 'balence'

ROLLBACK;  -- → ABORTED
```

**4. Referential Integrity Violation:**
```sql
START TRANSACTION;  -- → ACTIVE

-- Try to insert order for non-existent customer
INSERT INTO orders (order_id, customer_id, total)
VALUES (1001, 9999, 299.99);
-- → FAILED state
-- ERROR: Foreign key constraint violation

ROLLBACK;  -- → ABORTED
```

**5. Insufficient Resources:**
```sql
START TRANSACTION;  -- → ACTIVE

-- Try to lock too many rows
SELECT * FROM large_table FOR UPDATE;
-- → FAILED state (if lock table full)
-- ERROR: Lock timeout or out of resources

ROLLBACK;  -- → ABORTED
```

**What Happens:**
1. Error detected during execution
2. Transaction marked as FAILED
3. No further operations allowed
4. System prepares to rollback
5. Automatically transitions to ABORTED

**Duration**: Brief - immediately moves to ABORTED state

---

### 5. Aborted State

**Definition**: The transaction has been **rolled back** and all partial changes have been undone. The database is restored to its state before the transaction began. This is a **final state**.

**Characteristics:**
- ✅ All changes rolled back
- ✅ Database restored to previous state
- ✅ All locks released
- ✅ Transaction marked as ABORTED in log
- 🔄 Can be restarted if desired
- ❌ All operations undone

**Ways to Reach Aborted State:**

**1. Explicit Rollback:**
```sql
START TRANSACTION;  -- → ACTIVE

UPDATE accounts SET balance = balance - 100 WHERE account_id = 101;
UPDATE accounts SET balance = balance + 100 WHERE account_id = 202;

-- User changes mind
ROLLBACK;  -- → ABORTED
-- All changes undone ✅
```

**2. Automatic Rollback on Error:**
```sql
START TRANSACTION;  -- → ACTIVE

UPDATE accounts SET balance = balance - 1000 WHERE account_id = 101;

-- This violates check constraint (balance >= 0)
-- → FAILED state
-- Automatic ROLLBACK → ABORTED state

-- No changes applied to database ✅
```

**3. System Failure:**
```sql
START TRANSACTION;  -- → ACTIVE

UPDATE accounts SET balance = balance - 100 WHERE account_id = 101;

-- ⚡ Power failure before COMMIT
-- After restart:
-- Recovery manager detects uncommitted transaction
-- → ABORTED state (rollback during recovery)
```

**4. Deadlock Resolution:**
```sql
-- Transaction T1
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE account_id = 101;
UPDATE accounts SET balance = balance + 100 WHERE account_id = 202;

-- ⚠️ Deadlock detected!
-- DBMS aborts T1 → ABORTED state
-- ERROR: Deadlock detected, transaction rolled back
```

**What Happens:**
1. ROLLBACK issued (explicit or automatic)
2. Undo log entries read
3. All changes reversed in reverse order
4. All acquired locks released
5. Transaction removed from active transaction table
6. Database restored to pre-transaction state

**After Abort Options:**
```sql
-- Option 1: Restart transaction
START TRANSACTION;
-- Try again with corrected logic
COMMIT;

-- Option 2: Abandon operation
-- Do nothing, transaction ended

-- Option 3: Try different approach
-- Modify logic and retry
```

---

#### Transaction State Transitions

| From State | To State | Trigger | Reversible? |
|------------|----------|---------|-------------|
| **Begin** → | **Active** | `START TRANSACTION` | ❌ |
| **Active** → | **Partially Committed** | Last operation completes | ❌ |
| **Active** → | **Failed** | Error occurs | ❌ |
| **Partially Committed** → | **Committed** | `COMMIT` successful | ❌ |
| **Partially Committed** → | **Failed** | Commit fails | ❌ |
| **Failed** → | **Aborted** | `ROLLBACK` executed | ❌ |
| **Committed** → | **End** | Transaction complete | ❌ |
| **Aborted** → | **End** | Rollback complete | ❌ |

**Note**: Once COMMITTED or ABORTED, transaction cannot change state!

---

#### Complete Transaction Lifecycle Examples

### Example 1: Successful Transaction (Happy Path)

```sql
-- 1. BEGIN
START TRANSACTION;  
-- State: ACTIVE ✅

-- 2. Execute operations
UPDATE accounts SET balance = balance - 500 WHERE account_id = 101;
-- State: ACTIVE ✅

UPDATE accounts SET balance = balance + 500 WHERE account_id = 202;
-- State: ACTIVE ✅

INSERT INTO transfer_log (from_account, to_account, amount, timestamp)
VALUES (101, 202, 500, NOW());
-- State: ACTIVE ✅

-- 3. All operations complete
-- State: PARTIALLY COMMITTED ⏳

-- 4. Issue commit
COMMIT;
-- State: COMMITTED ✅✅

-- 5. Transaction ends successfully
-- State: END
```

**State Flow**: `BEGIN → ACTIVE → PARTIALLY COMMITTED → COMMITTED → END`

---

### Example 2: Failed Transaction (Error Path)

```sql
-- 1. BEGIN
START TRANSACTION;
-- State: ACTIVE ✅

-- 2. Execute first operation
UPDATE accounts SET balance = balance - 1000 WHERE account_id = 101;
-- State: ACTIVE ✅

-- 3. Execute second operation (will fail)
UPDATE accounts SET balance = balance + 1000 WHERE account_id = 999;
-- account_id 999 doesn't exist!
-- State: FAILED ❌

-- 4. Automatic rollback
ROLLBACK;
-- State: ABORTED 🔄

-- 5. Transaction ends with rollback
-- State: END
-- Database unchanged ✅
```

**State Flow**: `BEGIN → ACTIVE → FAILED → ABORTED → END`

---

### Example 3: Explicit Rollback

```sql
-- 1. BEGIN
START TRANSACTION;
-- State: ACTIVE ✅

-- 2. Execute operations
DELETE FROM orders WHERE order_id = 1001;
-- State: ACTIVE ✅

UPDATE inventory SET quantity = quantity + 5 WHERE product_id = 50;
-- State: ACTIVE ✅

-- 3. User realizes mistake
-- State: ACTIVE ✅

-- 4. Explicit rollback
ROLLBACK;
-- State: ABORTED 🔄

-- 5. Transaction cancelled
-- State: END
-- All changes undone ✅
```

**State Flow**: `BEGIN → ACTIVE → ABORTED → END`

---

### Example 4: Complex Transaction with Savepoints

```sql
-- 1. BEGIN
START TRANSACTION;
-- State: ACTIVE ✅

-- 2. First operation
UPDATE accounts SET balance = balance - 100 WHERE account_id = 101;
-- State: ACTIVE ✅

SAVEPOINT sp1;  -- Create savepoint

-- 3. Second operation
UPDATE accounts SET balance = balance + 100 WHERE account_id = 202;
-- State: ACTIVE ✅

-- 4. Realize mistake in second operation
ROLLBACK TO SAVEPOINT sp1;  -- Partial rollback
-- State: Still ACTIVE ✅ (not ABORTED!)

-- 5. Correct operation
UPDATE accounts SET balance = balance + 100 WHERE account_id = 203;
-- State: ACTIVE ✅

-- 6. Complete transaction
COMMIT;
-- State: PARTIALLY COMMITTED → COMMITTED ✅

-- State: END
```

**State Flow**: `BEGIN → ACTIVE → (savepoint) → ACTIVE → COMMITTED → END`

---

#### Transaction State Monitoring

**Check Active Transactions:**
```sql
-- MySQL
SELECT * FROM information_schema.innodb_trx;

-- PostgreSQL
SELECT * FROM pg_stat_activity WHERE state = 'active';

-- SQL Server
SELECT * FROM sys.dm_tran_active_transactions;
```

**Transaction State Information:**
```sql
-- Example output:
+--------+--------+---------------------+----------+
| trx_id | state  | started             | duration |
+--------+--------+---------------------+----------+
| 1234   | ACTIVE | 2025-11-11 10:15:30 | 00:00:05 |
| 1235   | ACTIVE | 2025-11-11 10:15:32 | 00:00:03 |
+--------+--------+---------------------+----------+
```

---

#### Error Handling with Transaction States

**Example: Programmatic Error Handling (Python + MySQL)**

```python
import mysql.connector

def transfer_money(from_account, to_account, amount):
    conn = mysql.connector.connect(
        host="localhost", 
        user="root", 
        password="password",
        database="bank"
    )
    cursor = conn.cursor()
    
    try:
        # State: ACTIVE
        cursor.execute("START TRANSACTION")
        print("Transaction state: ACTIVE")
        
        # Debit from source
        cursor.execute(
            "UPDATE accounts SET balance = balance - %s WHERE account_id = %s",
            (amount, from_account)
        )
        print("First update: ACTIVE")
        
        # Credit to destination
        cursor.execute(
            "UPDATE accounts SET balance = balance + %s WHERE account_id = %s",
            (amount, to_account)
        )
        print("Second update: ACTIVE")
        
        # State: PARTIALLY COMMITTED
        print("All operations complete: PARTIALLY COMMITTED")
        
        # Commit transaction
        conn.commit()
        # State: COMMITTED
        print("Transaction state: COMMITTED ✅")
        
        return True
        
    except mysql.connector.Error as err:
        # State: FAILED → ABORTED
        print(f"Error: {err}")
        print("Transaction state: FAILED → ABORTED")
        conn.rollback()
        print("Rollback complete: ABORTED ❌")
        return False
        
    finally:
        cursor.close()
        conn.close()
        print("Transaction state: END")

# Usage
transfer_money(101, 202, 1000)
```

---

#### Transaction State Best Practices

**DO ✅:**

1. **Keep Transactions Short**
```sql
START TRANSACTION;
-- Quick operations only
UPDATE accounts SET balance = balance - 100 WHERE account_id = 101;
UPDATE accounts SET balance = balance + 100 WHERE account_id = 202;
COMMIT;  -- Quick commit
```

2. **Handle Errors Gracefully**
```sql
DELIMITER //
CREATE PROCEDURE SafeTransfer(IN from_id INT, IN to_id INT, IN amt DECIMAL(10,2))
BEGIN
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;  -- Ensure ABORTED state
        SELECT 'Transaction failed and rolled back' AS message;
    END;
    
    START TRANSACTION;
    -- Operations here
    COMMIT;
END //
DELIMITER ;
```

3. **Always Complete Transactions**
```sql
START TRANSACTION;
-- Operations
-- Must end with COMMIT or ROLLBACK
COMMIT;  -- Don't leave in ACTIVE state!
```

**DON'T ❌:**

1. **Don't Leave Transactions Open**
```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE account_id = 101;
-- ❌ No COMMIT or ROLLBACK
-- Transaction stays ACTIVE, holds locks!
```

2. **Don't Mix DDL and DML in Transactions**
```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE account_id = 101;
CREATE TABLE temp_table (id INT);  -- ❌ Auto-commits in some DBMS!
-- Transaction state unclear!
```

3. **Don't Ignore Failed State**
```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 1000 WHERE account_id = 101;
-- Error occurs → FAILED state
-- ❌ Don't try to continue!
-- Must ROLLBACK
```

---

#### Transaction State Summary

| State | Description | Duration | Outcome | Can Rollback? |
|-------|-------------|----------|---------|---------------|
| **Active** | Executing operations | Seconds to minutes | → Partially Committed or Failed | ✅ Yes |
| **Partially Committed** | Operations done, waiting commit | Milliseconds | → Committed or Failed | ✅ Yes |
| **Committed** | Successfully completed | Permanent | Final success | ❌ No |
| **Failed** | Error occurred | Milliseconds | → Aborted | N/A |
| **Aborted** | Rolled back | Permanent | Final failure | ❌ No |

---

#### Key Takeaways

1. 🔄 **Transaction Lifecycle**: Every transaction follows a defined state path
2. ✅ **Two Final States**: COMMITTED (success) or ABORTED (failure)
3. ⚡ **Fast Transitions**: Most states are brief, especially Partially Committed and Failed
4. 🔒 **State Determines Locks**: Active transactions hold locks until COMMITTED or ABORTED
5. 💾 **Recovery Uses States**: Recovery manager uses state information after crashes
6. 🛡️ **ACID Enforcement**: Transaction states ensure ACID properties are maintained

**Remember:**
> "A transaction must reach a final state (COMMITTED or ABORTED) - never leave it hanging in ACTIVE state!"

---

## Shadow Paging (Shadow Copy Scheme)

### What is Shadow Paging?

**Shadow Paging** is a **copy-on-write** technique used by database management systems to ensure **atomicity** and **durability** of transactions. It maintains two page tables: a **current page table** and a **shadow page table**.

> **"Shadow Paging creates a shadow copy of database pages, allowing changes to be made to the copy while keeping the original safe until commit."**

### Key Concept

The main idea is to **never modify the actual database pages directly**. Instead:
1. Keep the original pages safe (shadow pages)
2. Create copies when modifications are needed
3. Make changes to the copies
4. Switch pointers only after successful commit

---

### Architecture of Shadow Paging

#### Page Table Structure

```
┌─────────────────────────────────────────────────┐
│         DATABASE POINTER (on disk)              │
│  Points to: Current Page Table or Shadow Table │
└─────────────────────────────────────────────────┘
                      ↓
        ┌──────────────────────────┐
        │    CURRENT PAGE TABLE    │ (in memory during transaction)
        ├──────────────────────────┤
        │ Page 0 → Block 10        │
        │ Page 1 → Block 15        │
        │ Page 2 → Block 20        │
        │ Page 3 → Block 25        │
        │ ...                      │
        └──────────────────────────┘

        ┌──────────────────────────┐
        │    SHADOW PAGE TABLE     │ (on disk, original)
        ├──────────────────────────┤
        │ Page 0 → Block 10        │
        │ Page 1 → Block 15        │
        │ Page 2 → Block 20        │
        │ Page 3 → Block 25        │
        │ ...                      │
        └──────────────────────────┘
```

**Components:**

1. **Page Table**: Maps logical pages to physical disk blocks
2. **Current Page Table**: Working copy (in memory)
3. **Shadow Page Table**: Backup copy (on disk, unchanged)
4. **Database Pointer**: Points to the page table to use

---

### How Shadow Paging Works

#### Before Transaction Starts

```
Database Pointer → Shadow Page Table (on disk)

Shadow Page Table:
┌─────────┬──────────────┐
│ Page ID │ Disk Block   │
├─────────┼──────────────┤
│ Page 0  │ Block 100    │
│ Page 1  │ Block 101    │
│ Page 2  │ Block 102    │
│ Page 3  │ Block 103    │
└─────────┴──────────────┘
```

#### Step 1: Transaction Begins

```sql
START TRANSACTION;
```

**Actions:**
1. Copy the shadow page table to create current page table
2. Current page table loaded into memory
3. Shadow page table remains unchanged on disk

```
Database Pointer → Shadow Page Table (disk) ✅

Current Page Table (memory):     Shadow Page Table (disk):
┌─────────┬──────────────┐      ┌─────────┬──────────────┐
│ Page 0  │ Block 100    │      │ Page 0  │ Block 100    │
│ Page 1  │ Block 101    │      │ Page 1  │ Block 101    │
│ Page 2  │ Block 102    │      │ Page 2  │ Block 102    │
│ Page 3  │ Block 103    │      │ Page 3  │ Block 103    │
└─────────┴──────────────┘      └─────────┴──────────────┘
     (working copy)                 (backup copy)
```

#### Step 2: Modify Data (Update Page 1)

```sql
UPDATE accounts SET balance = 5000 WHERE account_id = 101;
-- This modifies Page 1
```

**Actions:**
1. **Don't modify Block 101** (original page)
2. Create a **new block** (Block 201)
3. Copy data from Block 101 to Block 201
4. Make changes to Block 201
5. Update **current page table** only

```
Database Pointer → Shadow Page Table (disk) ✅

Current Page Table (memory):     Shadow Page Table (disk):
┌─────────┬──────────────┐      ┌─────────┬──────────────┐
│ Page 0  │ Block 100    │      │ Page 0  │ Block 100    │
│ Page 1  │ Block 201 ●  │ NEW! │ Page 1  │ Block 101    │ ORIGINAL
│ Page 2  │ Block 102    │      │ Page 2  │ Block 102    │
│ Page 3  │ Block 103    │      │ Page 3  │ Block 103    │
└─────────┴──────────────┘      └─────────┴──────────────┘

Disk Blocks:
Block 101: [Original Data - Unchanged] ← Shadow page
Block 201: [Modified Data]            ← New page
```

#### Step 3: More Modifications (Update Page 3)

```sql
UPDATE orders SET status = 'Shipped' WHERE order_id = 5001;
-- This modifies Page 3
```

**Actions:**
1. Create new Block 203
2. Copy data from Block 103 to Block 203
3. Make changes to Block 203
4. Update current page table

```
Database Pointer → Shadow Page Table (disk) ✅

Current Page Table (memory):     Shadow Page Table (disk):
┌─────────┬──────────────┐      ┌─────────┬──────────────┐
│ Page 0  │ Block 100    │      │ Page 0  │ Block 100    │
│ Page 1  │ Block 201 ●  │ NEW! │ Page 1  │ Block 101    │ ORIGINAL
│ Page 2  │ Block 102    │      │ Page 2  │ Block 102    │
│ Page 3  │ Block 203 ●  │ NEW! │ Page 3  │ Block 103    │ ORIGINAL
└─────────┴──────────────┘      └─────────┴──────────────┘

Disk Blocks:
Block 101: [Original Data] ← Shadow page
Block 103: [Original Data] ← Shadow page
Block 201: [Modified Data] ← New page
Block 203: [Modified Data] ← New page
```

#### Step 4: Commit Transaction

```sql
COMMIT;
```

**Actions:**
1. Write current page table to disk
2. **Update database pointer** to point to current page table
3. Database pointer update is **atomic** (single write operation)
4. Old shadow pages can be freed/garbage collected

```
Database Pointer → Current Page Table (disk) ✅ UPDATED!

Current Page Table (now on disk):   Old Shadow Table (obsolete):
┌─────────┬──────────────┐          ┌─────────┬──────────────┐
│ Page 0  │ Block 100    │          │ Page 0  │ Block 100    │
│ Page 1  │ Block 201    │ ✅       │ Page 1  │ Block 101    │ ✗
│ Page 2  │ Block 102    │          │ Page 2  │ Block 102    │
│ Page 3  │ Block 203    │ ✅       │ Page 3  │ Block 103    │ ✗
└─────────┴──────────────┘          └─────────┴──────────────┘
    (now active)                        (can be freed)

Disk Blocks:
Block 100: [Original Data] ✅ Still in use
Block 101: [Old Data]      ✗ Can be freed
Block 102: [Original Data] ✅ Still in use
Block 103: [Old Data]      ✗ Can be freed
Block 201: [New Data]      ✅ Now active
Block 203: [New Data]      ✅ Now active
```

**Commit is Atomic**: Single pointer update makes all changes visible!

#### Step 5: Rollback (Alternative to Commit)

```sql
ROLLBACK;
```

**Actions:**
1. **Discard** current page table
2. Keep database pointer pointing to shadow page table
3. Free newly created blocks (201, 203)
4. **No database changes** - original data intact!

```
Database Pointer → Shadow Page Table (disk) ✅ UNCHANGED!

Discarded Current Table:           Shadow Page Table (active):
┌─────────┬──────────────┐        ┌─────────┬──────────────┐
│ Page 0  │ Block 100    │        │ Page 0  │ Block 100    │ ✅
│ Page 1  │ Block 201    │ ✗      │ Page 1  │ Block 101    │ ✅
│ Page 2  │ Block 102    │        │ Page 2  │ Block 102    │ ✅
│ Page 3  │ Block 203    │ ✗      │ Page 3  │ Block 103    │ ✅
└─────────┴──────────────┘        └─────────┴──────────────┘
   (discarded)                        (restored)

Disk Blocks:
Block 100, 101, 102, 103: [Original Data] ✅ Unchanged!
Block 201, 203: [Modified Data]           ✗ Freed
```

**Rollback is Simple**: Just discard current page table!

---

### Complete Example: Bank Transfer

#### Initial State

```
Database Pointer → Shadow Page Table

Page Table:
Page 5 → Block 500  [Account 101: balance = 5000]
Page 7 → Block 700  [Account 202: balance = 3000]
```

#### Transaction Execution

```sql
START TRANSACTION;

-- Step 1: Deduct from Account 101
UPDATE accounts SET balance = 4000 WHERE account_id = 101;
-- Modifies Page 5
-- Create Block 501 with: [Account 101: balance = 4000]
-- Current Table: Page 5 → Block 501

-- Step 2: Add to Account 202
UPDATE accounts SET balance = 4000 WHERE account_id = 202;
-- Modifies Page 7
-- Create Block 701 with: [Account 202: balance = 4000]
-- Current Table: Page 7 → Block 701

-- ⚡ System crash here!
```

#### Scenario A: Crash Before Commit

```
Database Pointer → Shadow Page Table ✅ (unchanged)

After restart:
Page 5 → Block 500  [Account 101: balance = 5000] ✅ Original
Page 7 → Block 700  [Account 202: balance = 3000] ✅ Original

Block 501 and 701 (modified data) are orphaned and will be garbage collected.
Result: Transaction automatically rolled back! ✅
```

#### Scenario B: Successful Commit

```sql
COMMIT;
-- Database pointer atomically updated to current page table

Database Pointer → Current Page Table ✅ (updated)

After commit:
Page 5 → Block 501  [Account 101: balance = 4000] ✅ New
Page 7 → Block 701  [Account 202: balance = 4000] ✅ New

Block 500 and 700 (old data) can be freed.
Result: Transaction committed! ✅
```

---

### Advantages of Shadow Paging

#### 1. **Simple Recovery**
- No transaction log needed
- No undo/redo operations required
- Crash recovery is automatic

```
If crash occurs:
- Before commit → Shadow page table is active → Automatic rollback
- After commit → Current page table is active → Changes preserved
```

#### 2. **Atomic Commit**
- Single pointer update commits entire transaction
- No complex two-phase commit protocol needed

#### 3. **No Redo Required**
- All changes written to disk before commit
- Committed data always on disk

#### 4. **Simple Rollback**
```sql
ROLLBACK;  -- Just discard current page table, that's it!
```

#### 5. **Data Safety**
- Original data never modified until commit
- Always have a consistent backup

---

### Disadvantages of Shadow Paging

#### 1. **Fragmentation**

Every update creates new pages in different locations on disk.

```
Before:
Pages stored sequentially: Block 100, 101, 102, 103
Fast sequential reads! 🚀

After many transactions:
Pages scattered: Block 100, 205, 102, 378, 491, 550
Slow random reads! 🐌
```

**Problem**: Degrades performance over time

#### 2. **Garbage Collection Overhead**

```
After each transaction:
- Old shadow pages need to be identified
- Storage must be reclaimed
- Garbage collection is expensive
```

#### 3. **Copying Overhead**

```sql
UPDATE accounts SET balance = balance + 1 WHERE account_id = 101;
-- Just changing one field!
-- But entire page (4KB, 8KB, or 16KB) must be copied!
-- Wasteful for small updates
```

#### 4. **Concurrent Transactions Difficult**

- Only one transaction can modify database at a time
- Poor support for concurrent access
- No way to have multiple current page tables simultaneously

```sql
-- Transaction T1
START TRANSACTION;
UPDATE accounts SET balance = 5000 WHERE account_id = 101;

-- Transaction T2
START TRANSACTION;
UPDATE accounts SET balance = 3000 WHERE account_id = 202;

-- Problem: Both need to maintain separate current page tables!
-- Shadow paging doesn't handle this well
```

#### 5. **Related Data Scattered**

```sql
-- Insert related records
INSERT INTO orders VALUES (1, ...);
INSERT INTO order_items VALUES (1, 101, ...);
INSERT INTO order_items VALUES (1, 102, ...);

-- These related records end up in scattered blocks
-- Joining becomes expensive due to random disk access
```

#### 6. **Page Table Size**

For large databases:
```
Database size: 1 TB
Page size: 8 KB
Pages needed: 1 TB / 8 KB = 134 million pages

Page Table size: 134M entries × 8 bytes = 1 GB just for page table!
Copying page table is expensive!
```

---

### Shadow Paging vs Write-Ahead Logging

| Feature | Shadow Paging | Write-Ahead Logging (WAL) |
|---------|---------------|---------------------------|
| **Complexity** | Simple | Complex |
| **Recovery** | Automatic | Requires redo/undo |
| **Commit** | Single pointer update | Log flush + data flush |
| **Performance** | Degrades over time | Consistent performance |
| **Fragmentation** | High | Low |
| **Concurrency** | Poor | Excellent |
| **Write Overhead** | High (copy entire pages) | Low (log only changes) |
| **Used By** | Early DBMS, Some NoSQL | Modern RDBMS (MySQL, PostgreSQL) |
| **Space Overhead** | High | Moderate |

---

### Real-World Usage

#### Rarely Used in Modern DBMS Because:

1. **Poor Concurrency**: Can't handle multiple transactions well
2. **Fragmentation Issues**: Performance degrades over time
3. **High Overhead**: Copying entire pages is wasteful

#### Where It's Still Used:

1. **SQLite** (in some configurations)
   - Simple, single-user scenarios
   - Mobile applications
   - Embedded systems

2. **Educational Purposes**
   - Easy to understand concept
   - Good for teaching transaction concepts

3. **Some NoSQL Systems**
   - Document stores with copy-on-write
   - Version control systems

4. **Hybrid Approaches**
   - Combined with other techniques
   - Used for specific workloads

---

### Modern Alternatives

Most modern databases use **Write-Ahead Logging (WAL)** instead:

```
WAL Advantages:
✅ Better concurrency (MVCC - Multi-Version Concurrency Control)
✅ Less fragmentation (in-place updates possible)
✅ Lower overhead (log only changes, not entire pages)
✅ Better performance at scale
✅ Support for sophisticated recovery mechanisms
```

**Example: PostgreSQL MVCC**
```sql
-- Transaction T1
UPDATE accounts SET balance = 5000 WHERE account_id = 101;
-- Creates new tuple version, old version kept for concurrent reads

-- Transaction T2 (concurrent)
SELECT balance FROM accounts WHERE account_id = 101;
-- Can read old version while T1 is still running
-- No blocking!
```

---

### Shadow Paging Implementation Example

**Conceptual Pseudocode:**

```python
class ShadowPaging:
    def __init__(self):
        self.db_pointer = "shadow_page_table"
        self.shadow_page_table = {}  # Page ID → Block ID (on disk)
        self.current_page_table = None  # Working copy (in memory)
    
    def begin_transaction(self):
        # Copy shadow page table to create current page table
        self.current_page_table = self.shadow_page_table.copy()
        print("Transaction started - Current page table created")
    
    def update_page(self, page_id, new_data):
        # Don't modify original block
        old_block = self.current_page_table[page_id]
        
        # Allocate new block
        new_block = self.allocate_new_block()
        
        # Copy old data to new block
        self.copy_block(old_block, new_block)
        
        # Modify new block
        self.write_block(new_block, new_data)
        
        # Update current page table
        self.current_page_table[page_id] = new_block
        
        print(f"Page {page_id}: {old_block} → {new_block} (shadow: {old_block})")
    
    def commit(self):
        # Write current page table to disk
        self.write_to_disk(self.current_page_table)
        
        # Atomic pointer update!
        self.db_pointer = "current_page_table"
        
        # Free old shadow pages
        self.garbage_collect(self.shadow_page_table)
        
        # Current becomes new shadow
        self.shadow_page_table = self.current_page_table
        self.current_page_table = None
        
        print("Transaction committed! ✅")
    
    def rollback(self):
        # Simply discard current page table
        self.current_page_table = None
        
        # Database pointer still points to shadow table
        # No changes visible!
        
        print("Transaction rolled back! 🔄")
    
    def crash_recovery(self):
        # After crash, check database pointer
        if self.db_pointer == "shadow_page_table":
            # Shadow table is active, no recovery needed
            print("Recovery: No uncommitted transactions found ✅")
        else:
            # Current table is active, changes preserved
            print("Recovery: Committed transactions restored ✅")
```

**Usage:**

```python
db = ShadowPaging()

# Transaction 1: Update Account 101
db.begin_transaction()
db.update_page(page_id=5, new_data="balance=4000")  # Account 101
db.update_page(page_id=7, new_data="balance=4000")  # Account 202
db.commit()  # Success! ✅

# Transaction 2: Update Order (fails)
db.begin_transaction()
db.update_page(page_id=10, new_data="status=Shipped")
# Error occurs!
db.rollback()  # Changes discarded 🔄
```

---

### Key Takeaways

1. 📋 **Copy-on-Write**: Never modify original pages, create copies instead
2. 🔀 **Atomic Commit**: Single pointer update commits entire transaction
3. 🔄 **Simple Recovery**: Automatic rollback if crash before commit
4. 📦 **Page-Level Granularity**: Operates at page level, not record level
5. 🐌 **Performance Issues**: Fragmentation and copying overhead
6. 🔒 **Poor Concurrency**: Difficult to support multiple transactions
7. 🎓 **Educational Value**: Great for understanding transaction concepts
8. 🏛️ **Historical**: Used in early DBMS, rarely in modern systems

**Remember:**
> "Shadow Paging is simple and elegant for single transactions, but Write-Ahead Logging wins for real-world concurrent systems!"

---

### Concurrency Problems
1. **Dirty Read**: Reading uncommitted data
2. **Non-Repeatable Read**: Reading different values in same transaction
3. **Phantom Read**: Different rows returned in same query
4. **Lost Update**: One transaction overwrites another's update

### Isolation Levels
1. **Read Uncommitted**: Lowest isolation, allows dirty reads
2. **Read Committed**: Prevents dirty reads
3. **Repeatable Read**: Prevents dirty and non-repeatable reads
4. **Serializable**: Highest isolation, prevents all problems

### Locking Mechanisms
- **Shared Lock (S)**: Read lock, multiple transactions can hold
- **Exclusive Lock (X)**: Write lock, only one transaction can hold
- **Two-Phase Locking**: Growing phase (acquire locks) and shrinking phase (release locks)

---

## Indexing

### What is an Index?
- Data structure that improves speed of data retrieval
- Similar to index in a book
- Trade-off: Faster reads, slower writes

### Types of Indexes

#### Primary Index
- Built on primary key
- Automatically created when primary key is defined

#### Secondary Index
- Built on non-key fields
- Can be created manually

#### Clustered Index
- Data rows stored in order of index key
- Only one per table
- Faster for range queries

#### Non-Clustered Index
- Separate structure from data rows
- Contains pointers to data
- Multiple allowed per table

### Index Structures

#### B-Tree
- Balanced tree structure
- Good for range queries
- Most common index structure

#### B+ Tree
- Variation of B-Tree
- All data in leaf nodes
- Leaf nodes linked (efficient range scans)

#### Hash Index
- Uses hash function
- Excellent for equality searches
- Not suitable for range queries

---

## Query Processing and Optimization

### Query Processing Steps
1. **Parsing**: Check syntax and validate
2. **Translation**: Convert to relational algebra
3. **Optimization**: Find efficient execution plan
4. **Execution**: Execute the plan and return results

### Query Optimization
- Process of selecting most efficient execution plan
- Considers multiple factors: CPU, I/O, network cost

#### Techniques
- **Cost-Based Optimization**: Estimates cost of different plans
- **Rule-Based Optimization**: Uses predefined rules
- **Index Selection**: Use appropriate indexes
- **Join Order**: Optimize order of join operations

### Execution Plans
- Visual representation of query execution
- Shows operations performed (scans, joins, sorts)
- Use `EXPLAIN` command to view

```sql
EXPLAIN SELECT * FROM table_name WHERE condition;
```

---

## Backup and Recovery

### Why Backup?
- Protect against hardware failures
- Protect against human errors
- Disaster recovery
- Meet compliance requirements

### Types of Backup

#### Full Backup
- Complete copy of entire database
- Takes longest time
- Simplest to restore

#### Incremental Backup
- Only changes since last backup (full or incremental)
- Faster than full backup
- More complex to restore

#### Differential Backup
- Changes since last full backup
- Faster than full, slower than incremental
- Easier to restore than incremental

### Recovery Techniques

#### Log-Based Recovery
- Transaction logs record all database modifications
- **Undo**: Reverse incomplete transactions
- **Redo**: Reapply completed transactions

#### Checkpoints
- Point where all changes are written to disk
- Reduces recovery time
- Only transactions after checkpoint need recovery

#### Recovery Algorithms
- **Immediate Update**: Changes written during transaction
- **Deferred Update**: Changes written after commit
- **Shadow Paging**: Create copy, make changes, then swap

---

## Database Administrator (DBA)

### What is a DBA?

**Database Administrator (DBA)** is a person responsible for:
- Designing, implementing, maintaining, and repairing an organization's database
- Ensuring database performance, security, and availability
- Managing database access and user permissions
- Planning for disaster recovery and backup

**Think of DBA as:**
- The "doctor" of the database
- The guardian and architect of organizational data
- Bridge between business needs and technical implementation

---

### Types of DBAs

#### 1. System DBA (Technical DBA)
**Focus:** Physical database design and technical aspects

**Responsibilities:**
- Database installation and configuration
- Performance tuning and optimization
- Backup and recovery procedures
- Server hardware management
- Database upgrades and patches
- Storage management

**Skills Required:**
- Deep knowledge of DBMS internals
- Operating system expertise
- Hardware and storage systems
- Network configuration
- Shell scripting

---

#### 2. Application DBA (Development DBA)
**Focus:** Application-database interaction

**Responsibilities:**
- Database design for applications
- Writing and optimizing SQL queries
- Creating stored procedures and functions
- Working with developers on database issues
- Schema design and normalization
- Data modeling

**Skills Required:**
- SQL and PL/SQL programming
- Data modeling and ER diagrams
- Application development knowledge
- Query optimization
- Understanding business logic

---

#### 3. Database Architect
**Focus:** High-level database design and strategy

**Responsibilities:**
- Overall database architecture design
- Technology selection and evaluation
- Capacity planning
- Setting database standards and policies
- Long-term strategic planning
- Integration with enterprise architecture

**Skills Required:**
- Expert-level database knowledge
- Architecture and design patterns
- Business analysis
- Multiple database platforms
- Cloud technologies

---

#### 4. Data Warehouse DBA
**Focus:** Data warehousing and analytics

**Responsibilities:**
- Design and maintain data warehouses
- ETL (Extract, Transform, Load) processes
- OLAP cube management
- Report generation and analytics
- Data integration from multiple sources

**Skills Required:**
- Data warehousing concepts
- ETL tools (Informatica, Talend)
- OLAP and dimensional modeling
- BI tools (Tableau, Power BI)
- Big data technologies

---

#### 5. Cloud DBA
**Focus:** Cloud-based database management

**Responsibilities:**
- Manage databases in cloud (AWS, Azure, GCP)
- Cloud migration and deployment
- Cost optimization
- Scalability and elasticity management
- Cloud security and compliance

**Skills Required:**
- AWS RDS, Azure SQL, Google Cloud SQL
- Cloud architecture
- DevOps and automation
- Containerization (Docker, Kubernetes)
- Infrastructure as Code

---

### DBA Roles and Responsibilities

#### 1. Database Design and Planning

**Activities:**
- Analyze business requirements
- Design database schema (tables, relationships)
- Create ER diagrams
- Normalize database structure
- Define naming conventions and standards
- Plan for future growth and scalability

**Example:**
```sql
-- DBA designs schema
CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    FirstName VARCHAR(50) NOT NULL,
    LastName VARCHAR(50) NOT NULL,
    Email VARCHAR(100) UNIQUE,
    DepartmentID INT,
    Salary DECIMAL(10,2) CHECK (Salary > 0),
    HireDate DATE DEFAULT CURRENT_DATE,
    FOREIGN KEY (DepartmentID) REFERENCES Departments(DeptID)
);

-- Add indexes for performance
CREATE INDEX idx_emp_dept ON Employees(DepartmentID);
CREATE INDEX idx_emp_name ON Employees(LastName, FirstName);
```

---

#### 2. Database Installation and Configuration

**Activities:**
- Install DBMS software (MySQL, Oracle, PostgreSQL, SQL Server)
- Configure database parameters
- Set up database instances
- Configure memory, buffers, cache sizes
- Set up network and connectivity
- Configure character sets and collation

**Example Configuration:**
```sql
-- Configure database parameters
SET GLOBAL max_connections = 500;
SET GLOBAL innodb_buffer_pool_size = 8G;
SET GLOBAL query_cache_size = 256M;
SET GLOBAL log_bin = ON;
SET GLOBAL slow_query_log = ON;
```

---

#### 3. Security and Access Control

**Activities:**
- Create user accounts
- Assign roles and permissions
- Implement principle of least privilege
- Audit database access
- Encrypt sensitive data
- Implement row-level security

**Example:**
```sql
-- Create users
CREATE USER 'developer'@'localhost' IDENTIFIED BY 'secure_password';
CREATE USER 'analyst'@'%' IDENTIFIED BY 'another_password';

-- Create roles
CREATE ROLE data_entry_role;
CREATE ROLE report_viewer_role;
CREATE ROLE admin_role;

-- Grant permissions to roles
GRANT SELECT, INSERT, UPDATE ON Employees TO data_entry_role;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO report_viewer_role;
GRANT ALL PRIVILEGES ON DATABASE company TO admin_role;

-- Assign roles to users
GRANT data_entry_role TO 'developer'@'localhost';
GRANT report_viewer_role TO 'analyst'@'%';

-- Revoke when needed
REVOKE INSERT ON Employees FROM data_entry_role;

-- Audit commands
SELECT user, host, command_type, query_text 
FROM mysql.general_log 
WHERE user = 'developer';
```

---

#### 4. Backup and Recovery

**Activities:**
- Plan backup strategy (full, incremental, differential)
- Schedule automated backups
- Test backup integrity
- Perform recovery drills
- Document recovery procedures
- Maintain backup retention policy

**Backup Strategy:**

| Backup Type | Frequency | Retention | Purpose |
|-------------|-----------|-----------|---------|
| **Full Backup** | Weekly (Sunday) | 4 weeks | Complete database copy |
| **Differential** | Daily | 1 week | Changes since last full |
| **Incremental** | Every 6 hours | 3 days | Changes since last backup |
| **Transaction Log** | Continuous | 1 week | Point-in-time recovery |

**Example Commands:**
```sql
-- Full Backup (MySQL)
mysqldump -u root -p --all-databases > full_backup_2025_11_10.sql

-- Backup specific database
mysqldump -u root -p company_db > company_backup.sql

-- Backup with compression
mysqldump -u root -p company_db | gzip > company_backup.sql.gz

-- Restore database
mysql -u root -p company_db < company_backup.sql

-- PostgreSQL Backup
pg_dump company_db > company_backup.sql
pg_dump -Fc company_db > company_backup.dump  -- Compressed format

-- PostgreSQL Restore
psql company_db < company_backup.sql
pg_restore -d company_db company_backup.dump
```

---

#### 5. Performance Monitoring and Tuning

**Activities:**
- Monitor database performance metrics
- Identify slow queries
- Optimize query execution plans
- Create and maintain indexes
- Tune database parameters
- Manage resource utilization (CPU, Memory, I/O)
- Analyze and resolve bottlenecks

**Monitoring Queries:**
```sql
-- Find slow queries (MySQL)
SELECT query_time, sql_text
FROM mysql.slow_log
ORDER BY query_time DESC
LIMIT 10;

-- Check currently running queries
SHOW PROCESSLIST;

-- Check table sizes
SELECT 
    table_name,
    ROUND(((data_length + index_length) / 1024 / 1024), 2) AS "Size (MB)"
FROM information_schema.TABLES
WHERE table_schema = 'company_db'
ORDER BY (data_length + index_length) DESC;

-- Check index usage
SELECT 
    table_name,
    index_name,
    cardinality
FROM information_schema.STATISTICS
WHERE table_schema = 'company_db';

-- Analyze query execution plan
EXPLAIN SELECT * FROM Employees WHERE DepartmentID = 10;
EXPLAIN ANALYZE SELECT e.Name, d.DeptName 
FROM Employees e JOIN Departments d ON e.DeptID = d.DeptID;

-- Check database size
SELECT 
    table_schema AS "Database",
    ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS "Size (MB)"
FROM information_schema.TABLES
GROUP BY table_schema;

-- Monitor connections
SELECT COUNT(*) AS active_connections
FROM information_schema.PROCESSLIST
WHERE command != 'Sleep';

-- Check buffer pool usage (MySQL)
SHOW STATUS LIKE 'Innodb_buffer_pool%';
```

**Performance Optimization:**
```sql
-- Add missing indexes
CREATE INDEX idx_dept_id ON Employees(DepartmentID);
CREATE INDEX idx_hire_date ON Employees(HireDate);

-- Composite index for common queries
CREATE INDEX idx_dept_salary ON Employees(DepartmentID, Salary);

-- Remove unused indexes
DROP INDEX unused_index ON Employees;

-- Analyze and optimize tables
ANALYZE TABLE Employees;
OPTIMIZE TABLE Employees;

-- Update statistics
UPDATE STATISTICS FOR TABLE Employees;

-- Partition large tables
CREATE TABLE Orders (
    OrderID INT,
    OrderDate DATE,
    Amount DECIMAL(10,2)
)
PARTITION BY RANGE (YEAR(OrderDate)) (
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026)
);
```

---

#### 6. Data Integrity and Quality

**Activities:**
- Enforce constraints (primary key, foreign key, check, unique)
- Validate data accuracy
- Implement data quality rules
- Prevent duplicate data
- Maintain referential integrity
- Clean up inconsistent data

**Example:**
```sql
-- Add constraints
ALTER TABLE Employees ADD CONSTRAINT chk_salary CHECK (Salary > 0);
ALTER TABLE Employees ADD CONSTRAINT chk_email CHECK (Email LIKE '%@%');
ALTER TABLE Employees ADD CONSTRAINT fk_dept 
    FOREIGN KEY (DepartmentID) REFERENCES Departments(DeptID);

-- Find duplicate records
SELECT Email, COUNT(*) 
FROM Employees 
GROUP BY Email 
HAVING COUNT(*) > 1;

-- Check referential integrity
SELECT e.EmployeeID, e.DepartmentID
FROM Employees e
LEFT JOIN Departments d ON e.DepartmentID = d.DeptID
WHERE d.DeptID IS NULL;  -- Orphaned records

-- Clean up NULL values
UPDATE Employees SET Email = 'unknown@company.com' WHERE Email IS NULL;
```

---

#### 7. Database Upgrades and Patches

**Activities:**
- Plan and schedule upgrades
- Test upgrades in non-production environment
- Apply security patches
- Migrate to newer versions
- Minimize downtime during upgrades
- Rollback plan if upgrade fails

**Upgrade Process:**
1. **Preparation**
   - Review release notes
   - Check compatibility
   - Backup entire database
   - Test in dev/staging environment

2. **Execution**
   - Schedule maintenance window
   - Notify users
   - Perform upgrade
   - Verify functionality

3. **Post-Upgrade**
   - Monitor performance
   - Check error logs
   - Update documentation
   - Train users on new features

---

#### 8. Capacity Planning

**Activities:**
- Monitor database growth
- Forecast future storage needs
- Plan hardware upgrades
- Optimize storage utilization
- Archive old data
- Implement data retention policies

**Example Analysis:**
```sql
-- Track database growth over time
SELECT 
    DATE(created_date) AS date,
    COUNT(*) AS records_added,
    SUM(record_size) AS size_added_mb
FROM audit_log
GROUP BY DATE(created_date)
ORDER BY date DESC;

-- Calculate growth rate
SELECT 
    AVG(daily_growth) AS avg_daily_growth_mb,
    AVG(daily_growth) * 365 AS projected_yearly_growth_mb
FROM (
    SELECT DATE(created_date) AS date,
           SUM(record_size) / 1024 / 1024 AS daily_growth
    FROM audit_log
    WHERE created_date >= DATE_SUB(NOW(), INTERVAL 90 DAY)
    GROUP BY DATE(created_date)
) AS growth_data;

-- Archive old data
CREATE TABLE Orders_Archive AS 
SELECT * FROM Orders 
WHERE OrderDate < '2020-01-01';

DELETE FROM Orders WHERE OrderDate < '2020-01-01';
```

---

#### 9. Disaster Recovery Planning

**Activities:**
- Develop disaster recovery plan
- Document recovery procedures
- Test recovery regularly (DR drills)
- Maintain off-site backups
- Set up replication and failover
- Define Recovery Time Objective (RTO) and Recovery Point Objective (RPO)

**Key Metrics:**
- **RTO (Recovery Time Objective)**: Maximum acceptable downtime
  - Example: 4 hours
- **RPO (Recovery Point Objective)**: Maximum acceptable data loss
  - Example: 1 hour of data

**High Availability Solutions:**
```sql
-- Setup replication (MySQL)
-- On Master:
CHANGE MASTER TO
    MASTER_HOST='master_server',
    MASTER_USER='replication_user',
    MASTER_PASSWORD='password',
    MASTER_LOG_FILE='mysql-bin.000001',
    MASTER_LOG_POS=107;

START SLAVE;

-- Check replication status
SHOW SLAVE STATUS\G

-- Setup failover cluster
-- Implement automatic failover
-- Regular failover testing
```

---

#### 10. Documentation and Training

**Activities:**
- Document database schema
- Maintain data dictionary
- Create database diagrams
- Write operational procedures
- Conduct user training
- Keep runbooks updated

**Documentation Includes:**
- Database architecture diagrams
- Schema definitions and ER diagrams
- Backup and recovery procedures
- Security policies
- Performance tuning guidelines
- Troubleshooting guides
- Change log

---

### Essential DBA Skills

#### Technical Skills
1. **Database Technologies**
   - SQL (Advanced level)
   - Multiple DBMS platforms (Oracle, MySQL, PostgreSQL, SQL Server)
   - NoSQL databases (MongoDB, Cassandra, Redis)
   - Cloud databases (AWS RDS, Azure SQL, Google Cloud SQL)

2. **Operating Systems**
   - Linux/Unix administration
   - Windows Server
   - Shell scripting (Bash, PowerShell)

3. **Programming**
   - SQL and PL/SQL
   - Python or Perl for automation
   - Scripting languages

4. **Tools and Technologies**
   - Backup tools
   - Monitoring tools (Nagios, Prometheus, Grafana)
   - ETL tools
   - Version control (Git)

#### Soft Skills
1. **Problem-Solving**: Troubleshoot complex database issues
2. **Communication**: Explain technical concepts to non-technical users
3. **Time Management**: Handle multiple tasks and priorities
4. **Attention to Detail**: Small mistakes can have big impacts
5. **Continuous Learning**: Technology constantly evolves

---

### DBA Daily Tasks Checklist

**Morning:**
- ☑ Check backup completion status
- ☑ Review error logs
- ☑ Monitor disk space and database size
- ☑ Check replication status
- ☑ Review overnight job executions
- ☑ Check database availability

**Midday:**
- ☑ Monitor active connections and sessions
- ☑ Review slow query logs
- ☑ Check database performance metrics
- ☑ Handle user access requests
- ☑ Respond to support tickets

**Evening:**
- ☑ Plan and execute maintenance tasks
- ☑ Apply patches if scheduled
- ☑ Review capacity and growth
- ☑ Document changes made
- ☑ Prepare for next day

**Weekly:**
- ☑ Full database backup verification
- ☑ Performance tuning review
- ☑ Security audit
- ☑ Capacity planning review
- ☑ Update documentation

**Monthly:**
- ☑ Disaster recovery drill
- ☑ Review and optimize indexes
- ☑ Archiving old data
- ☑ Database health report
- ☑ Review and update retention policies

---

### DBA Tools

**Monitoring Tools:**
- MySQL Workbench
- Oracle Enterprise Manager
- pgAdmin (PostgreSQL)
- SQL Server Management Studio (SSMS)
- Percona Monitoring and Management (PMM)
- Grafana + Prometheus

**Backup Tools:**
- mysqldump / pg_dump
- Oracle RMAN
- Percona XtraBackup
- Veeam

**Performance Tools:**
- EXPLAIN / EXPLAIN ANALYZE
- MySQL Performance Schema
- PostgreSQL pg_stat_statements
- Query Store (SQL Server)

**Automation Tools:**
- Ansible
- Puppet
- Chef
- Terraform

---

### DBA Career Path

```
Junior DBA (0-2 years)
    ↓
DBA (2-5 years)
    ↓
Senior DBA (5-8 years)
    ↓
Lead DBA / Principal DBA (8-12 years)
    ↓
Database Architect / DBA Manager (12+ years)
```

**Salary Range (Approximate, varies by location):**
- Junior DBA: $50,000 - $70,000
- DBA: $70,000 - $100,000
- Senior DBA: $100,000 - $140,000
- Lead DBA: $140,000 - $180,000
- Database Architect: $150,000 - $200,000+

---

### Common DBA Challenges

1. **Database Performance Degradation**
   - Solution: Query optimization, indexing, hardware upgrade

2. **Data Loss or Corruption**
   - Solution: Regular backups, replication, RAID storage

3. **Security Breaches**
   - Solution: Encryption, access control, regular audits

4. **Downtime During Maintenance**
   - Solution: Rolling upgrades, read replicas, blue-green deployment

5. **Storage Space Running Out**
   - Solution: Data archiving, compression, capacity planning

6. **Slow Queries**
   - Solution: Index optimization, query rewriting, caching

7. **Backup Failures**
   - Solution: Automated monitoring, multiple backup strategies

8. **Concurrency Issues**
   - Solution: Proper locking mechanisms, isolation levels

---

### Key Takeaway

**A DBA is responsible for:**
- 🔒 **Security**: Protecting data from unauthorized access
- ⚡ **Performance**: Ensuring fast and efficient database operations
- 💾 **Availability**: Keeping database accessible 24/7
- 🔄 **Recovery**: Restoring data in case of failure
- 📈 **Scalability**: Planning for future growth
- 🎯 **Integrity**: Ensuring data accuracy and consistency

**"A good DBA is invisible when everything works, but indispensable when things go wrong!"**

---

## 12. Single Responsibility Principle (SRP) in Database Design

### What is SRP?

The **Single Responsibility Principle** states:

> **"A class/module/table should have one, and only one, reason to change."**

In database design context:
- Each table should represent **one entity** or concept
- Each stored procedure/function should perform **one specific task**
- Each database module should have **one clear purpose**
- Changes to one aspect of the system should not require changes to unrelated components

**Origin**: Part of SOLID principles by Robert C. Martin (Uncle Bob)

---

### Why SRP Matters in Database Design

#### Benefits
1. ✅ **Easier Maintenance**: Changes are localized, reducing risk
2. ✅ **Better Testability**: Each component can be tested independently
3. ✅ **Improved Readability**: Clear purpose makes code/schema self-documenting
4. ✅ **Reduced Coupling**: Components are loosely connected
5. ✅ **Enhanced Reusability**: Single-purpose components can be reused
6. ✅ **Simpler Debugging**: Isolating issues is straightforward
7. ✅ **Better Performance**: Optimizations are focused and effective

#### Problems Without SRP
- ❌ Complex, multi-purpose tables that are hard to understand
- ❌ Stored procedures that do too many things
- ❌ Tightly coupled components that break when one thing changes
- ❌ Difficult to optimize performance
- ❌ Hard to maintain and extend
- ❌ Testing becomes complicated

---

### SRP in Database Tables

#### ❌ Violation: Multi-Purpose Table

```sql
-- BAD: Table has multiple responsibilities
CREATE TABLE EmployeeEverything (
    employee_id INT PRIMARY KEY,
    
    -- Employee Basic Info
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    birth_date DATE,
    
    -- Employment Details
    hire_date DATE,
    job_title VARCHAR(100),
    department VARCHAR(50),
    salary DECIMAL(10, 2),
    
    -- Payroll Information
    bank_account VARCHAR(20),
    tax_id VARCHAR(20),
    payment_frequency VARCHAR(20),
    
    -- Performance Reviews
    last_review_date DATE,
    performance_score INT,
    reviewer_name VARCHAR(100),
    review_comments TEXT,
    
    -- Contact Information
    email VARCHAR(100),
    phone VARCHAR(15),
    address TEXT,
    emergency_contact VARCHAR(100),
    
    -- Login Credentials
    username VARCHAR(50),
    password_hash VARCHAR(255),
    last_login TIMESTAMP,
    failed_login_attempts INT,
    
    -- Project Assignments
    current_project VARCHAR(100),
    project_start_date DATE,
    project_role VARCHAR(50)
);
```

**Problems:**
- 🔴 Table has 7+ different responsibilities
- 🔴 Updating payroll info affects everything
- 🔴 Security risk: sensitive data mixed with general info
- 🔴 Poor performance: every query loads unnecessary data
- 🔴 Difficult to add new employees without all info
- 🔴 Hard to maintain and evolve

#### ✅ Following SRP: Separate Tables

```sql
-- GOOD: Each table has one responsibility

-- 1. Employee Basic Information
CREATE TABLE Employees (
    employee_id INT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    birth_date DATE,
    hire_date DATE NOT NULL,
    status VARCHAR(20) DEFAULT 'Active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 2. Employment Details
CREATE TABLE EmploymentDetails (
    employment_id INT PRIMARY KEY AUTO_INCREMENT,
    employee_id INT NOT NULL,
    job_title VARCHAR(100) NOT NULL,
    department VARCHAR(50) NOT NULL,
    salary DECIMAL(10, 2) NOT NULL,
    effective_date DATE NOT NULL,
    FOREIGN KEY (employee_id) REFERENCES Employees(employee_id)
);

-- 3. Payroll Information
CREATE TABLE PayrollInfo (
    payroll_id INT PRIMARY KEY AUTO_INCREMENT,
    employee_id INT NOT NULL,
    bank_account VARCHAR(20) NOT NULL,
    tax_id VARCHAR(20) NOT NULL,
    payment_frequency VARCHAR(20) DEFAULT 'Monthly',
    FOREIGN KEY (employee_id) REFERENCES Employees(employee_id)
);

-- 4. Performance Reviews
CREATE TABLE PerformanceReviews (
    review_id INT PRIMARY KEY AUTO_INCREMENT,
    employee_id INT NOT NULL,
    review_date DATE NOT NULL,
    reviewer_id INT NOT NULL,
    performance_score INT CHECK (performance_score BETWEEN 1 AND 5),
    comments TEXT,
    FOREIGN KEY (employee_id) REFERENCES Employees(employee_id),
    FOREIGN KEY (reviewer_id) REFERENCES Employees(employee_id)
);

-- 5. Contact Information
CREATE TABLE EmployeeContacts (
    contact_id INT PRIMARY KEY AUTO_INCREMENT,
    employee_id INT NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(15),
    address TEXT,
    emergency_contact VARCHAR(100),
    emergency_phone VARCHAR(15),
    FOREIGN KEY (employee_id) REFERENCES Employees(employee_id)
);

-- 6. Authentication
CREATE TABLE UserAuthentication (
    auth_id INT PRIMARY KEY AUTO_INCREMENT,
    employee_id INT NOT NULL,
    username VARCHAR(50) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    last_login TIMESTAMP,
    failed_login_attempts INT DEFAULT 0,
    account_locked BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (employee_id) REFERENCES Employees(employee_id)
);

-- 7. Project Assignments
CREATE TABLE ProjectAssignments (
    assignment_id INT PRIMARY KEY AUTO_INCREMENT,
    employee_id INT NOT NULL,
    project_id INT NOT NULL,
    role VARCHAR(50) NOT NULL,
    start_date DATE NOT NULL,
    end_date DATE,
    allocation_percentage INT DEFAULT 100,
    FOREIGN KEY (employee_id) REFERENCES Employees(employee_id)
);
```

**Benefits:**
- ✅ Each table has one clear responsibility
- ✅ Easy to query only what you need
- ✅ Better security: sensitive data isolated
- ✅ Easier to maintain and extend
- ✅ Better performance: smaller, focused queries
- ✅ Independent evolution: change one without affecting others

---

### SRP in Stored Procedures

#### ❌ Violation: God Procedure

```sql
-- BAD: Procedure does everything
DELIMITER //
CREATE PROCEDURE ProcessEmployeeEverything(
    IN emp_id INT,
    IN new_salary DECIMAL(10,2),
    IN review_score INT,
    IN project_id INT
)
BEGIN
    -- Update salary
    UPDATE EmploymentDetails 
    SET salary = new_salary 
    WHERE employee_id = emp_id;
    
    -- Add performance review
    INSERT INTO PerformanceReviews (employee_id, review_date, performance_score)
    VALUES (emp_id, CURDATE(), review_score);
    
    -- Assign to project
    INSERT INTO ProjectAssignments (employee_id, project_id, start_date)
    VALUES (emp_id, project_id, CURDATE());
    
    -- Send email notification
    -- (Email sending logic here)
    
    -- Update audit log
    INSERT INTO AuditLog (action, employee_id, timestamp)
    VALUES ('Multiple updates', emp_id, NOW());
    
    -- Generate report
    -- (Report generation logic here)
    
    -- Update cache
    -- (Cache update logic here)
END //
DELIMITER ;
```

**Problems:**
- 🔴 Procedure has too many responsibilities
- 🔴 Hard to test individual actions
- 🔴 All-or-nothing: can't update salary without review
- 🔴 Difficult to maintain and debug
- 🔴 Poor reusability

#### ✅ Following SRP: Separate Procedures

```sql
-- GOOD: Each procedure has one responsibility

-- 1. Update Salary
DELIMITER //
CREATE PROCEDURE UpdateEmployeeSalary(
    IN emp_id INT,
    IN new_salary DECIMAL(10,2),
    IN effective_date DATE
)
BEGIN
    INSERT INTO EmploymentDetails (employee_id, salary, effective_date)
    VALUES (emp_id, new_salary, effective_date);
    
    -- Log the change
    CALL LogAuditAction('SALARY_UPDATE', emp_id, new_salary);
END //
DELIMITER ;

-- 2. Add Performance Review
DELIMITER //
CREATE PROCEDURE AddPerformanceReview(
    IN emp_id INT,
    IN reviewer_id INT,
    IN score INT,
    IN review_comments TEXT
)
BEGIN
    INSERT INTO PerformanceReviews 
        (employee_id, reviewer_id, review_date, performance_score, comments)
    VALUES 
        (emp_id, reviewer_id, CURDATE(), score, review_comments);
    
    -- Log the review
    CALL LogAuditAction('PERFORMANCE_REVIEW', emp_id, score);
END //
DELIMITER ;

-- 3. Assign Employee to Project
DELIMITER //
CREATE PROCEDURE AssignEmployeeToProject(
    IN emp_id INT,
    IN proj_id INT,
    IN role_name VARCHAR(50),
    IN start_date DATE
)
BEGIN
    INSERT INTO ProjectAssignments 
        (employee_id, project_id, role, start_date)
    VALUES 
        (emp_id, proj_id, role_name, start_date);
    
    -- Log the assignment
    CALL LogAuditAction('PROJECT_ASSIGNMENT', emp_id, proj_id);
END //
DELIMITER ;

-- 4. Log Audit Action (Single responsibility: logging)
DELIMITER //
CREATE PROCEDURE LogAuditAction(
    IN action_type VARCHAR(50),
    IN emp_id INT,
    IN details VARCHAR(255)
)
BEGIN
    INSERT INTO AuditLog (action, employee_id, details, timestamp)
    VALUES (action_type, emp_id, details, NOW());
END //
DELIMITER ;

-- 5. Send Notification (Single responsibility: notification)
DELIMITER //
CREATE PROCEDURE SendEmployeeNotification(
    IN emp_id INT,
    IN notification_type VARCHAR(50),
    IN message TEXT
)
BEGIN
    INSERT INTO Notifications (employee_id, type, message, sent_date)
    VALUES (emp_id, notification_type, message, NOW());
    
    -- Trigger email service (external)
    -- Implementation depends on your system
END //
DELIMITER ;
```

**Usage Example:**
```sql
-- Use multiple single-purpose procedures
CALL UpdateEmployeeSalary(101, 75000.00, '2025-01-01');
CALL AddPerformanceReview(101, 205, 4, 'Excellent performance');
CALL AssignEmployeeToProject(101, 5, 'Senior Developer', '2025-01-01');
CALL SendEmployeeNotification(101, 'SALARY_UPDATE', 'Your salary has been updated');
```

---

### SRP in Database Functions

#### ❌ Violation: Multi-Purpose Function

```sql
-- BAD: Function does too much
DELIMITER //
CREATE FUNCTION GetEmployeeStatus(emp_id INT)
RETURNS VARCHAR(500)
DETERMINISTIC
BEGIN
    DECLARE result VARCHAR(500);
    DECLARE emp_name VARCHAR(100);
    DECLARE dept VARCHAR(50);
    DECLARE salary DECIMAL(10,2);
    DECLARE project VARCHAR(100);
    DECLARE last_review INT;
    
    -- Get all information
    SELECT CONCAT(first_name, ' ', last_name), department, salary
    INTO emp_name, dept, salary
    FROM Employees e
    JOIN EmploymentDetails ed ON e.employee_id = ed.employee_id
    WHERE e.employee_id = emp_id;
    
    -- Get project info
    SELECT project_name INTO project
    FROM ProjectAssignments WHERE employee_id = emp_id LIMIT 1;
    
    -- Get last review
    SELECT performance_score INTO last_review
    FROM PerformanceReviews WHERE employee_id = emp_id 
    ORDER BY review_date DESC LIMIT 1;
    
    -- Build complex result
    SET result = CONCAT(emp_name, ' works in ', dept, 
                        ' earning $', salary,
                        ' on project ', COALESCE(project, 'None'),
                        ' with last review score ', COALESCE(last_review, 0));
    
    RETURN result;
END //
DELIMITER ;
```

#### ✅ Following SRP: Focused Functions

```sql
-- GOOD: Each function has one purpose

-- 1. Get Employee Full Name
DELIMITER //
CREATE FUNCTION GetEmployeeFullName(emp_id INT)
RETURNS VARCHAR(100)
DETERMINISTIC
BEGIN
    DECLARE full_name VARCHAR(100);
    
    SELECT CONCAT(first_name, ' ', last_name)
    INTO full_name
    FROM Employees
    WHERE employee_id = emp_id;
    
    RETURN COALESCE(full_name, 'Unknown');
END //
DELIMITER ;

-- 2. Get Current Salary
DELIMITER //
CREATE FUNCTION GetCurrentSalary(emp_id INT)
RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
    DECLARE current_salary DECIMAL(10,2);
    
    SELECT salary
    INTO current_salary
    FROM EmploymentDetails
    WHERE employee_id = emp_id
    ORDER BY effective_date DESC
    LIMIT 1;
    
    RETURN COALESCE(current_salary, 0);
END //
DELIMITER ;

-- 3. Get Latest Performance Score
DELIMITER //
CREATE FUNCTION GetLatestPerformanceScore(emp_id INT)
RETURNS INT
DETERMINISTIC
BEGIN
    DECLARE latest_score INT;
    
    SELECT performance_score
    INTO latest_score
    FROM PerformanceReviews
    WHERE employee_id = emp_id
    ORDER BY review_date DESC
    LIMIT 1;
    
    RETURN COALESCE(latest_score, 0);
END //
DELIMITER ;

-- 4. Check if Employee is Active
DELIMITER //
CREATE FUNCTION IsEmployeeActive(emp_id INT)
RETURNS BOOLEAN
DETERMINISTIC
BEGIN
    DECLARE is_active BOOLEAN;
    
    SELECT status = 'Active'
    INTO is_active
    FROM Employees
    WHERE employee_id = emp_id;
    
    RETURN COALESCE(is_active, FALSE);
END //
DELIMITER ;

-- 5. Calculate Years of Service
DELIMITER //
CREATE FUNCTION GetYearsOfService(emp_id INT)
RETURNS INT
DETERMINISTIC
BEGIN
    DECLARE years INT;
    
    SELECT TIMESTAMPDIFF(YEAR, hire_date, CURDATE())
    INTO years
    FROM Employees
    WHERE employee_id = emp_id;
    
    RETURN COALESCE(years, 0);
END //
DELIMITER ;
```

**Usage Example:**
```sql
-- Compose results from multiple focused functions
SELECT 
    employee_id,
    GetEmployeeFullName(employee_id) AS name,
    GetCurrentSalary(employee_id) AS salary,
    GetLatestPerformanceScore(employee_id) AS performance,
    IsEmployeeActive(employee_id) AS active,
    GetYearsOfService(employee_id) AS years_served
FROM Employees
WHERE employee_id = 101;
```

---

### SRP in Database Views

#### ❌ Violation: God View

```sql
-- BAD: View combines too much
CREATE VIEW EmployeeCompleteView AS
SELECT 
    e.employee_id,
    e.first_name,
    e.last_name,
    ed.job_title,
    ed.department,
    ed.salary,
    p.bank_account,
    p.tax_id,
    c.email,
    c.phone,
    c.address,
    pr.performance_score,
    pr.review_date,
    pa.project_role,
    a.username,
    a.last_login
FROM Employees e
LEFT JOIN EmploymentDetails ed ON e.employee_id = ed.employee_id
LEFT JOIN PayrollInfo p ON e.employee_id = p.employee_id
LEFT JOIN EmployeeContacts c ON e.employee_id = c.employee_id
LEFT JOIN PerformanceReviews pr ON e.employee_id = pr.employee_id
LEFT JOIN ProjectAssignments pa ON e.employee_id = pa.employee_id
LEFT JOIN UserAuthentication a ON e.employee_id = a.employee_id;
```

**Problems:**
- 🔴 Exposes too much information
- 🔴 Security risk: mixes public and sensitive data
- 🔴 Poor performance: multiple joins
- 🔴 Difficult to maintain

#### ✅ Following SRP: Purpose-Specific Views

```sql
-- GOOD: Each view serves one purpose

-- 1. Employee Directory (Public information only)
CREATE VIEW EmployeeDirectory AS
SELECT 
    e.employee_id,
    CONCAT(e.first_name, ' ', e.last_name) AS full_name,
    ed.job_title,
    ed.department,
    c.email,
    c.phone
FROM Employees e
JOIN EmploymentDetails ed ON e.employee_id = ed.employee_id
JOIN EmployeeContacts c ON e.employee_id = c.employee_id
WHERE e.status = 'Active';

-- 2. Payroll View (For payroll department only)
CREATE VIEW PayrollView AS
SELECT 
    e.employee_id,
    CONCAT(e.first_name, ' ', e.last_name) AS full_name,
    ed.salary,
    p.bank_account,
    p.tax_id,
    p.payment_frequency
FROM Employees e
JOIN EmploymentDetails ed ON e.employee_id = ed.employee_id
JOIN PayrollInfo p ON e.employee_id = p.employee_id
WHERE e.status = 'Active';

-- 3. Performance Dashboard (For managers)
CREATE VIEW PerformanceDashboard AS
SELECT 
    e.employee_id,
    CONCAT(e.first_name, ' ', e.last_name) AS full_name,
    ed.department,
    pr.review_date,
    pr.performance_score,
    pr.comments
FROM Employees e
JOIN EmploymentDetails ed ON e.employee_id = ed.employee_id
JOIN PerformanceReviews pr ON e.employee_id = pr.employee_id
WHERE pr.review_date >= DATE_SUB(CURDATE(), INTERVAL 1 YEAR);

-- 4. Project Assignments View (For project managers)
CREATE VIEW ProjectAssignmentsView AS
SELECT 
    e.employee_id,
    CONCAT(e.first_name, ' ', e.last_name) AS full_name,
    pa.project_id,
    pa.role,
    pa.start_date,
    pa.allocation_percentage
FROM Employees e
JOIN ProjectAssignments pa ON e.employee_id = pa.employee_id
WHERE pa.end_date IS NULL OR pa.end_date >= CURDATE();

-- 5. Authentication View (For security module)
CREATE VIEW AuthenticationView AS
SELECT 
    a.auth_id,
    a.employee_id,
    a.username,
    a.last_login,
    a.failed_login_attempts,
    a.account_locked
FROM UserAuthentication a
JOIN Employees e ON a.employee_id = e.employee_id
WHERE e.status = 'Active';
```

**Benefits:**
- ✅ Each view has clear purpose and audience
- ✅ Better security through data isolation
- ✅ Improved performance (fewer joins)
- ✅ Easier to grant specific permissions

---

### SRP in Triggers

#### ❌ Violation: Multi-Purpose Trigger

```sql
-- BAD: Trigger does too many things
DELIMITER //
CREATE TRIGGER OnEmployeeUpdate
AFTER UPDATE ON Employees
FOR EACH ROW
BEGIN
    -- Log the change
    INSERT INTO AuditLog (action, employee_id, timestamp)
    VALUES ('UPDATE', NEW.employee_id, NOW());
    
    -- Update search index
    UPDATE SearchIndex 
    SET last_updated = NOW() 
    WHERE employee_id = NEW.employee_id;
    
    -- Send notification
    INSERT INTO Notifications (employee_id, message)
    VALUES (NEW.employee_id, 'Your profile was updated');
    
    -- Update cache
    DELETE FROM EmployeeCache WHERE employee_id = NEW.employee_id;
    
    -- Recalculate statistics
    UPDATE DepartmentStats 
    SET employee_count = (SELECT COUNT(*) FROM Employees WHERE department = NEW.department)
    WHERE department = NEW.department;
    
    -- Sync with external system
    INSERT INTO SyncQueue (entity, entity_id, action)
    VALUES ('employee', NEW.employee_id, 'update');
END //
DELIMITER ;
```

#### ✅ Following SRP: Focused Triggers

```sql
-- GOOD: Each trigger has one responsibility

-- 1. Audit Trail Trigger
DELIMITER //
CREATE TRIGGER AuditEmployeeUpdate
AFTER UPDATE ON Employees
FOR EACH ROW
BEGIN
    INSERT INTO AuditLog (
        action, 
        employee_id, 
        old_value, 
        new_value, 
        timestamp
    )
    VALUES (
        'EMPLOYEE_UPDATE',
        NEW.employee_id,
        CONCAT('Status: ', OLD.status),
        CONCAT('Status: ', NEW.status),
        NOW()
    );
END //
DELIMITER ;

-- 2. Search Index Trigger
DELIMITER //
CREATE TRIGGER UpdateSearchIndex
AFTER UPDATE ON Employees
FOR EACH ROW
BEGIN
    IF OLD.first_name != NEW.first_name 
       OR OLD.last_name != NEW.last_name THEN
        UPDATE SearchIndex 
        SET 
            search_text = CONCAT(NEW.first_name, ' ', NEW.last_name),
            last_updated = NOW() 
        WHERE employee_id = NEW.employee_id;
    END IF;
END //
DELIMITER ;

-- 3. Cache Invalidation Trigger
DELIMITER //
CREATE TRIGGER InvalidateEmployeeCache
AFTER UPDATE ON Employees
FOR EACH ROW
BEGIN
    DELETE FROM EmployeeCache 
    WHERE employee_id = NEW.employee_id;
END //
DELIMITER ;

-- 4. Department Statistics Trigger
DELIMITER //
CREATE TRIGGER UpdateDepartmentStats
AFTER UPDATE ON Employees
FOR EACH ROW
BEGIN
    IF OLD.department != NEW.department THEN
        -- Update old department
        UPDATE DepartmentStats 
        SET employee_count = employee_count - 1
        WHERE department = OLD.department;
        
        -- Update new department
        UPDATE DepartmentStats 
        SET employee_count = employee_count + 1
        WHERE department = NEW.department;
    END IF;
END //
DELIMITER ;

-- 5. External Sync Trigger
DELIMITER //
CREATE TRIGGER QueueExternalSync
AFTER UPDATE ON Employees
FOR EACH ROW
BEGIN
    INSERT INTO SyncQueue (entity, entity_id, action, queued_at)
    VALUES ('employee', NEW.employee_id, 'update', NOW());
END //
DELIMITER ;
```

---

### SRP Decision Framework

#### When Designing Tables

**Ask These Questions:**
1. ❓ Does this table represent a single entity/concept?
2. ❓ Can I describe the table's purpose in one sentence?
3. ❓ Would changes to different features require modifying this table?
4. ❓ Am I mixing different types of data (operational + audit)?
5. ❓ Would splitting improve security or performance?

**If "Yes" to questions 3, 4, or 5 → Consider splitting the table**

#### When Writing Stored Procedures

**Ask These Questions:**
1. ❓ Does this procedure do one thing well?
2. ❓ Can I name it with a single verb + noun?
3. ❓ Does it have multiple independent sections?
4. ❓ Would testing require mocking multiple external dependencies?
5. ❓ Would I ever want to do just part of what this does?

**If "Yes" to questions 3, 4, or 5 → Split into multiple procedures**

#### When Creating Views

**Ask These Questions:**
1. ❓ Does this view serve one specific use case?
2. ❓ Does it expose only necessary data for that use case?
3. ❓ Does it mix different security levels of data?
4. ❓ Could different users need different subsets?

**If "Yes" to questions 3 or 4 → Create multiple purpose-specific views**

---

### Real-World Examples

#### Example 1: E-commerce Database

**❌ Violation:**
```sql
CREATE TABLE Orders (
    order_id INT PRIMARY KEY,
    customer_name VARCHAR(100),
    customer_email VARCHAR(100),
    customer_address TEXT,
    product_name VARCHAR(200),
    product_price DECIMAL(10,2),
    quantity INT,
    total_amount DECIMAL(10,2),
    payment_method VARCHAR(50),
    payment_status VARCHAR(20),
    shipping_carrier VARCHAR(50),
    tracking_number VARCHAR(100),
    order_date TIMESTAMP,
    shipped_date TIMESTAMP
);
```

**✅ Following SRP:**
```sql
CREATE TABLE Customers (
    customer_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE Addresses (
    address_id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    address_type VARCHAR(20),
    street_address TEXT NOT NULL,
    city VARCHAR(50),
    country VARCHAR(50),
    FOREIGN KEY (customer_id) REFERENCES Customers(customer_id)
);

CREATE TABLE Orders (
    order_id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(20),
    FOREIGN KEY (customer_id) REFERENCES Customers(customer_id)
);

CREATE TABLE OrderItems (
    item_id INT PRIMARY KEY,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (order_id) REFERENCES Orders(order_id)
);

CREATE TABLE Payments (
    payment_id INT PRIMARY KEY,
    order_id INT NOT NULL,
    payment_method VARCHAR(50) NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    status VARCHAR(20),
    processed_at TIMESTAMP,
    FOREIGN KEY (order_id) REFERENCES Orders(order_id)
);

CREATE TABLE Shipments (
    shipment_id INT PRIMARY KEY,
    order_id INT NOT NULL,
    carrier VARCHAR(50),
    tracking_number VARCHAR(100),
    shipped_date TIMESTAMP,
    delivered_date TIMESTAMP,
    FOREIGN KEY (order_id) REFERENCES Orders(order_id)
);
```

#### Example 2: Banking System

**❌ Violation:**
```sql
DELIMITER //
CREATE PROCEDURE ProcessTransaction(
    IN from_account INT,
    IN to_account INT,
    IN amount DECIMAL(15,2)
)
BEGIN
    -- Validate accounts
    -- Check balance
    -- Deduct from source
    -- Add to destination
    -- Log transaction
    -- Send SMS notification
    -- Update daily limits
    -- Calculate fees
    -- Update statistics
    -- Generate receipt
    
    -- Too many responsibilities!
END //
DELIMITER ;
```

**✅ Following SRP:**
```sql
-- Validate Account
DELIMITER //
CREATE FUNCTION IsAccountValid(account_id INT)
RETURNS BOOLEAN
DETERMINISTIC
BEGIN
    DECLARE is_valid BOOLEAN;
    SELECT status = 'Active' INTO is_valid
    FROM Accounts WHERE account_id = account_id;
    RETURN COALESCE(is_valid, FALSE);
END //
DELIMITER ;

-- Check Balance
DELIMITER //
CREATE FUNCTION HasSufficientBalance(
    account_id INT, 
    required_amount DECIMAL(15,2)
)
RETURNS BOOLEAN
DETERMINISTIC
BEGIN
    DECLARE current_balance DECIMAL(15,2);
    SELECT balance INTO current_balance
    FROM Accounts WHERE account_id = account_id;
    RETURN current_balance >= required_amount;
END //
DELIMITER ;

-- Debit Account
DELIMITER //
CREATE PROCEDURE DebitAccount(
    IN account_id INT,
    IN amount DECIMAL(15,2)
)
BEGIN
    UPDATE Accounts
    SET balance = balance - amount
    WHERE account_id = account_id;
END //
DELIMITER ;

-- Credit Account
DELIMITER //
CREATE PROCEDURE CreditAccount(
    IN account_id INT,
    IN amount DECIMAL(15,2)
)
BEGIN
    UPDATE Accounts
    SET balance = balance + amount
    WHERE account_id = account_id;
END //
DELIMITER ;

-- Log Transaction
DELIMITER //
CREATE PROCEDURE LogTransaction(
    IN from_acc INT,
    IN to_acc INT,
    IN amount DECIMAL(15,2),
    IN trans_type VARCHAR(50)
)
BEGIN
    INSERT INTO TransactionLog 
        (from_account, to_account, amount, transaction_type, timestamp)
    VALUES 
        (from_acc, to_acc, amount, trans_type, NOW());
END //
DELIMITER ;

-- Main Transfer Procedure (Orchestrator)
DELIMITER //
CREATE PROCEDURE TransferFunds(
    IN from_account INT,
    IN to_account INT,
    IN amount DECIMAL(15,2)
)
BEGIN
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        SIGNAL SQLSTATE '45000' 
        SET MESSAGE_TEXT = 'Transfer failed';
    END;
    
    START TRANSACTION;
    
    -- Use single-responsibility procedures
    IF NOT IsAccountValid(from_account) OR NOT IsAccountValid(to_account) THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Invalid account';
    END IF;
    
    IF NOT HasSufficientBalance(from_account, amount) THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Insufficient balance';
    END IF;
    
    CALL DebitAccount(from_account, amount);
    CALL CreditAccount(to_account, amount);
    CALL LogTransaction(from_account, to_account, amount, 'TRANSFER');
    
    COMMIT;
END //
DELIMITER ;
```

---

### SRP Best Practices

#### DO ✅

1. **Keep Tables Focused**
   - One entity per table
   - Use foreign keys to link related tables
   - Normalize appropriately

2. **Write Single-Purpose Procedures**
   - Do one thing well
   - Name clearly: `CreateOrder`, `CalculateDiscount`, `SendEmail`
   - Keep them small (< 50 lines ideally)

3. **Create Specific Views**
   - One use case per view
   - Expose only necessary columns
   - Consider security implications

4. **Use Triggers Sparingly**
   - One action per trigger
   - Keep logic simple
   - Avoid complex business logic in triggers

5. **Compose Functionality**
   - Build complex operations from simple procedures
   - Use orchestrator procedures to coordinate
   - Keep individual components reusable

#### DON'T ❌

1. **Avoid God Tables**
   - Don't mix multiple entities
   - Don't combine operational and audit data
   - Don't ignore normalization

2. **Don't Create Swiss Army Knife Procedures**
   - Avoid procedures with multiple optional parameters doing different things
   - Don't put business logic, validation, and persistence in one procedure

3. **Don't Mix Security Levels**
   - Don't expose sensitive and public data in same view
   - Don't grant broad permissions to multi-purpose objects

4. **Don't Overload Triggers**
   - Avoid triggers that modify multiple tables
   - Don't put complex business logic in triggers
   - Avoid trigger chains

---

### Common Pitfalls

#### Pitfall 1: "But It's More Efficient!"

**Myth**: Combining everything in one table/procedure is faster.

**Reality**: 
- Modern DBs are optimized for joins
- Focused queries often perform better
- Maintenance cost outweighs marginal gains
- Premature optimization is the root of all evil

#### Pitfall 2: "It's Just a Small Project"

**Myth**: SRP is only for large systems.

**Reality**:
- Small projects grow
- Technical debt accumulates fast
- Good habits start small
- Refactoring later is expensive

#### Pitfall 3: "Too Many Tables/Procedures"

**Myth**: Following SRP creates too many objects.

**Reality**:
- Clear organization aids navigation
- Modern tools handle many objects well
- Better than few complex objects
- Naming conventions help

---

### Measuring SRP Compliance

#### Table Health Metrics

```sql
-- Check table column count (>20 columns may violate SRP)
SELECT 
    table_name,
    COUNT(*) as column_count
FROM information_schema.columns
WHERE table_schema = 'your_database'
GROUP BY table_name
HAVING column_count > 20
ORDER BY column_count DESC;

-- Check tables without foreign keys (may be God tables)
SELECT 
    t.table_name
FROM information_schema.tables t
LEFT JOIN information_schema.key_column_usage k
    ON t.table_name = k.table_name
    AND k.referenced_table_name IS NOT NULL
WHERE t.table_schema = 'your_database'
    AND t.table_type = 'BASE TABLE'
    AND k.table_name IS NULL;
```

#### Procedure Complexity

```sql
-- Find long procedures (>100 lines may do too much)
SELECT 
    routine_name,
    CHAR_LENGTH(routine_definition) as definition_length
FROM information_schema.routines
WHERE routine_schema = 'your_database'
    AND routine_type = 'PROCEDURE'
HAVING definition_length > 5000
ORDER BY definition_length DESC;
```

---

### Summary

**Single Responsibility Principle in DBMS:**

| Component | One Responsibility | Benefits |
|-----------|-------------------|----------|
| **Tables** | One entity/concept | Easy to maintain, better performance |
| **Stored Procedures** | One specific task | Testable, reusable, composable |
| **Functions** | One calculation/check | Clear purpose, easy to debug |
| **Views** | One use case | Better security, optimized queries |
| **Triggers** | One action | Predictable, maintainable |

**Key Principles:**
1. 🎯 **One reason to change**: Component should only change for one reason
2. 🔍 **Clear purpose**: Should be describable in one sentence
3. 🧩 **Composability**: Build complex from simple components
4. 🔒 **Isolation**: Changes don't ripple through unrelated code
5. ✅ **Testability**: Easy to test independently

**Remember:**
> "Do one thing, do it well, and let others do their job."

**The Ultimate Test:**
> "If I need to change [X], do I need to modify this component?"
> 
> If the answer is "Yes" for multiple unrelated X's, you're violating SRP!

---

## 13. Database Clustering and Replication

### Overview

**Clustering** and **Replication** are critical techniques for achieving **high availability**, **fault tolerance**, and **scalability** in database systems.

```
┌──────────────────────────────────────────────────┐
│   Goals: High Availability + Fault Tolerance    │
└──────────────────────────────────────────────────┘
                      ↓
        ┌─────────────┴─────────────┐
        ↓                           ↓
   [CLUSTERING]              [REPLICATION]
        ↓                           ↓
Multiple servers          Multiple copies
work together             of same data
as one system             on different servers
```

---

## Database Replication

### What is Replication?

**Replication** is the process of **copying and maintaining** database data across multiple servers (replicas) to ensure:
- 📊 **Data Availability**: Data accessible even if one server fails
- 🚀 **Performance**: Distribute read load across replicas
- 🛡️ **Fault Tolerance**: Automatic failover to replicas
- 🌍 **Geographic Distribution**: Data closer to users

### Basic Replication Architecture

```
                [PRIMARY/MASTER]
                (Write Operations)
                       ↓
        ┌──────────────┼──────────────┐
        ↓              ↓              ↓
   [REPLICA 1]    [REPLICA 2]    [REPLICA 3]
  (Read Ops)     (Read Ops)     (Read Ops)
   US-East        US-West         EU
```

---

## Types of Replication

### 1. Master-Slave Replication (Primary-Replica)

**Architecture**: One master (primary) handles writes, multiple slaves (replicas) handle reads.

```
                 [MASTER]
                 Writes ✍
                    ↓
     Replication Stream (Binary Log)
                    ↓
    ┌───────────────┼───────────────┐
    ↓               ↓               ↓
[SLAVE 1]       [SLAVE 2]       [SLAVE 3]
Reads 📖        Reads 📖        Reads 📖
```

#### How It Works

1. **Write Operations**: Go to master only
2. **Binary Log**: Master records all changes
3. **Replication**: Slaves pull changes from master
4. **Read Operations**: Distributed across slaves

#### MySQL Master-Slave Setup

**On Master:**
```sql
-- Enable binary logging
[mysqld]
server-id = 1
log_bin = /var/log/mysql/mysql-bin.log
binlog_do_db = production_db

-- Create replication user
CREATE USER 'replicator'@'%' IDENTIFIED BY 'strong_password';
GRANT REPLICATION SLAVE ON *.* TO 'replicator'@'%';
FLUSH PRIVILEGES;

-- Get master status
SHOW MASTER STATUS;
+------------------+----------+--------------+------------------+
| File             | Position | Binlog_Do_DB | Binlog_Ignore_DB |
+------------------+----------+--------------+------------------+
| mysql-bin.000003 | 73       | production_db|                  |
+------------------+----------+--------------+------------------+
```

**On Slave:**
```sql
-- Configure slave
[mysqld]
server-id = 2
relay_log = /var/log/mysql/mysql-relay-bin
read_only = 1

-- Connect to master
CHANGE MASTER TO
  MASTER_HOST='192.168.1.100',
  MASTER_USER='replicator',
  MASTER_PASSWORD='strong_password',
  MASTER_LOG_FILE='mysql-bin.000003',
  MASTER_LOG_POS=73;

-- Start replication
START SLAVE;

-- Check replication status
SHOW SLAVE STATUS\G

-- Key fields to check:
-- Slave_IO_Running: Yes
-- Slave_SQL_Running: Yes
-- Seconds_Behind_Master: 0
```

#### PostgreSQL Master-Slave Setup

**On Master:**
```sql
-- postgresql.conf
wal_level = replica
max_wal_senders = 3
wal_keep_size = 64

-- pg_hba.conf (allow replication connections)
host replication replicator 192.168.1.0/24 md5

-- Create replication user
CREATE ROLE replicator WITH REPLICATION LOGIN PASSWORD 'strong_password';
```

**On Slave:**
```bash
# Stop PostgreSQL on slave
systemctl stop postgresql

# Remove existing data directory
rm -rf /var/lib/postgresql/12/main/*

# Copy data from master using pg_basebackup
pg_basebackup -h 192.168.1.100 -D /var/lib/postgresql/12/main \
  -U replicator -P -v -R -X stream -C -S slave1

# Start PostgreSQL
systemctl start postgresql

# Check replication status
psql -c "SELECT * FROM pg_stat_replication;"
```

#### Advantages

✅ **Simple to set up**
✅ **Read scalability**: Multiple slaves for read operations
✅ **Backup without affecting master**: Take backups from slave
✅ **Offload reporting**: Run analytics on slaves

#### Disadvantages

❌ **Single point of failure**: Master failure stops writes
❌ **Replication lag**: Slaves may be behind master
❌ **Write scalability**: Limited to master capacity
❌ **Manual failover**: Requires intervention if master fails

#### Use Cases

✅ Read-heavy applications (90% reads, 10% writes)
✅ Reporting and analytics (run on slaves)
✅ Geographic distribution
✅ Backup servers

---

### 2. Master-Master Replication (Multi-Master)

**Architecture**: Multiple masters that can all handle reads and writes.

```
        [MASTER 1] ←→ [MASTER 2]
         Reads/Writes   Reads/Writes
              ↕              ↕
         Both sync with each other
```

#### MySQL Master-Master Setup

**On Server 1:**
```sql
[mysqld]
server-id = 1
log_bin = mysql-bin
auto_increment_increment = 2
auto_increment_offset = 1
binlog_do_db = production_db

-- Configure as slave to Server 2
CHANGE MASTER TO
  MASTER_HOST='192.168.1.102',
  MASTER_USER='replicator',
  MASTER_PASSWORD='password',
  MASTER_LOG_FILE='mysql-bin.000001',
  MASTER_LOG_POS=107;

START SLAVE;
```

**On Server 2:**
```sql
[mysqld]
server-id = 2
log_bin = mysql-bin
auto_increment_increment = 2
auto_increment_offset = 2
binlog_do_db = production_db

-- Configure as slave to Server 1
CHANGE MASTER TO
  MASTER_HOST='192.168.1.101',
  MASTER_USER='replicator',
  MASTER_PASSWORD='password',
  MASTER_LOG_FILE='mysql-bin.000001',
  MASTER_LOG_POS=107;

START SLAVE;
```

#### Conflict Resolution

**Problem**: What if both masters update the same record?

```sql
-- Master 1:
UPDATE accounts SET balance = 5000 WHERE account_id = 101;

-- Master 2 (simultaneously):
UPDATE accounts SET balance = 6000 WHERE account_id = 101;

-- Conflict! Which value wins?
```

**Solutions:**

1. **Last Write Wins (LWW)**
   - Use timestamps
   - Latest update wins
   - May lose data

2. **Auto-Increment Offset**
   - Server 1: IDs 1, 3, 5, 7...
   - Server 2: IDs 2, 4, 6, 8...
   - Prevents ID conflicts

3. **Application-Level Conflict Handling**
   - Application ensures writes go to specific master
   - Route by user, region, or data partition

#### Advantages

✅ **No single point of failure**: Both masters can handle writes
✅ **Better availability**: One master can fail
✅ **Write scalability**: Distribute writes across masters
✅ **Automatic failover**: Other master continues working

#### Disadvantages

❌ **Conflict resolution complexity**
❌ **Data consistency challenges**
❌ **More complex setup**
❌ **Potential for split-brain scenarios**

#### Use Cases

✅ Geographically distributed applications
✅ High availability requirements
✅ Need write scalability
✅ Multi-region deployments

---

### 3. Asynchronous Replication

**How It Works**: Master commits transaction, then asynchronously replicates to slaves.

```
Client → Master
          ↓
     [COMMIT] ✅ (Returns success immediately)
          ↓
     Log changes
          ↓
     (Later) Send to slaves →→→ Slaves
     
Timeline:
T0: Write to master
T1: Commit (client gets success)
T2: Replicate to Slave 1
T3: Replicate to Slave 2
T4: Replicate to Slave 3
```

#### Configuration

**MySQL:**
```sql
-- Default is asynchronous
[mysqld]
rpl_semi_sync_master_enabled=0
```

**PostgreSQL:**
```sql
-- postgresql.conf
synchronous_commit = off
synchronous_standby_names = ''
```

#### Advantages

✅ **Fast writes**: No waiting for slaves
✅ **Better performance**: Low latency
✅ **Master not affected by slave lag**

#### Disadvantages

❌ **Data loss risk**: If master crashes before replication
❌ **Replication lag**: Slaves may be seconds/minutes behind
❌ **Stale reads**: May read old data from slaves

#### Replication Lag Example

```sql
-- On Master (T0)
INSERT INTO orders (order_id, customer_id, total) 
VALUES (1001, 5, 299.99);

-- Client redirected to Slave (T1)
SELECT * FROM orders WHERE order_id = 1001;
-- Returns: Empty! (Replication lag)

-- Wait 2 seconds (T2)
SELECT * FROM orders WHERE order_id = 1001;
-- Returns: Order 1001 ✅ (Now replicated)
```

#### Use Cases

✅ Analytics and reporting (ok if slightly stale)
✅ High-performance requirements
✅ Read replicas for scaling
✅ Non-critical data

---

### 4. Synchronous Replication

**How It Works**: Master waits for at least one slave to confirm before committing.

```
Client → Master
          ↓
     Write to log
          ↓
     Send to slaves →→→ Slaves
          ↓              ↓
     Wait for ACK  ←←← Slaves confirm
          ↓
     [COMMIT] ✅ (Returns success after confirmation)

Timeline:
T0: Write to master
T1: Send to slaves
T2: Wait for slave ACK
T3: Commit (client gets success)
```

#### Configuration

**MySQL (Semi-Sync):**
```sql
-- On Master
INSTALL PLUGIN rpl_semi_sync_master SONAME 'semisync_master.so';
SET GLOBAL rpl_semi_sync_master_enabled = 1;
SET GLOBAL rpl_semi_sync_master_timeout = 10000; -- 10 seconds

-- On Slave
INSTALL PLUGIN rpl_semi_sync_slave SONAME 'semisync_slave.so';
SET GLOBAL rpl_semi_sync_slave_enabled = 1;
STOP SLAVE IO_THREAD; 
START SLAVE IO_THREAD;
```

**PostgreSQL:**
```sql
-- postgresql.conf
synchronous_commit = on
synchronous_standby_names = 'slave1,slave2'

-- Wait for 2 standbys
synchronous_standby_names = 'FIRST 2 (slave1, slave2, slave3)'
```

#### Advantages

✅ **No data loss**: Guaranteed data on multiple servers
✅ **Strong consistency**: Slaves always up-to-date
✅ **Reliable**: Data survives master crash

#### Disadvantages

❌ **Slower writes**: Must wait for slave acknowledgment
❌ **Higher latency**: Network round-trip delay
❌ **Availability risk**: If slave down, writes may fail

#### Use Cases

✅ Financial transactions
✅ Critical data (banking, healthcare)
✅ Compliance requirements
✅ Zero data loss tolerance

---

### 5. Cascading Replication

**Architecture**: Slaves replicate from other slaves, not just master.

```
                [MASTER]
                    ↓
              [SLAVE 1] (Primary Slave)
                    ↓
        ┌───────────┼───────────┐
        ↓           ↓           ↓
   [SLAVE 2]   [SLAVE 3]   [SLAVE 4]
   (Secondary) (Secondary) (Secondary)
```

#### MySQL Configuration

**On Primary Slave (Slave 1):**
```sql
[mysqld]
server-id = 2
log_bin = mysql-bin
log_slave_updates = 1  -- Critical for cascading!
```

**On Secondary Slaves (Slaves 2-4):**
```sql
-- Point to Slave 1 instead of Master
CHANGE MASTER TO
  MASTER_HOST='slave1.example.com',
  MASTER_USER='replicator',
  MASTER_PASSWORD='password',
  MASTER_LOG_FILE='mysql-bin.000001',
  MASTER_LOG_POS=107;

START SLAVE;
```

#### Advantages

✅ **Reduces master load**: Master only replicates to one slave
✅ **Network efficiency**: Closer geographic distribution
✅ **Scalability**: Add more slaves without affecting master

#### Disadvantages

❌ **Increased replication lag**: More hops = more delay
❌ **Complexity**: More points of failure
❌ **Dependency chain**: Primary slave failure affects secondary slaves

#### Use Cases

✅ Large number of read replicas
✅ Geographic distribution (continents)
✅ Reducing master network load
✅ Multi-tier architecture

---

## Replication Strategies

### 1. Statement-Based Replication (SBR)

**How It Works**: Replicate the SQL statements themselves.

```sql
-- Master executes:
UPDATE accounts SET balance = balance * 1.05 WHERE status = 'Active';

-- Master sends SQL statement to slaves
-- Slaves execute same statement
```

#### Advantages

✅ Compact (small log files)
✅ Human-readable logs

#### Disadvantages

❌ Non-deterministic functions cause issues
```sql
UPDATE orders SET created_at = NOW();  -- Different time on each slave!
UPDATE products SET random_id = RAND();  -- Different random values!
```

---

### 2. Row-Based Replication (RBR)

**How It Works**: Replicate the actual data changes (rows).

```sql
-- Master executes:
UPDATE accounts SET balance = balance * 1.05 WHERE status = 'Active';

-- Master sends:
-- Row 1: account_id=101, old_balance=1000, new_balance=1050
-- Row 2: account_id=102, old_balance=2000, new_balance=2100
-- Row 3: account_id=103, old_balance=500, new_balance=525
```

#### Configuration

**MySQL:**
```sql
[mysqld]
binlog_format = ROW
```

**PostgreSQL:**
```sql
-- Uses logical replication (row-based)
CREATE PUBLICATION my_publication FOR ALL TABLES;
```

#### Advantages

✅ **Deterministic**: Exact data replicated
✅ **Safe**: No issues with functions like NOW(), RAND()
✅ **Accurate**: What master did is exactly replicated

#### Disadvantages

❌ **Larger logs**: More data to transfer
❌ **Slower**: More data to process

---

### 3. Mixed Replication

**How It Works**: Automatically switch between statement and row-based.

**MySQL:**
```sql
[mysqld]
binlog_format = MIXED

-- Uses statement-based when safe
-- Switches to row-based for non-deterministic queries
```

---

## Database Clustering

### What is Clustering?

**Clustering** is a technique where **multiple database servers work together** as a single system to provide:
- ⚡ **High Availability**: Automatic failover
- 📈 **Scalability**: Distribute load across nodes
- 🛡️ **Fault Tolerance**: Survive node failures
- 🔄 **Load Balancing**: Even distribution of requests

### Clustering vs Replication

| Feature | Replication | Clustering |
|---------|-------------|------------|
| **Purpose** | Data redundancy | High availability + load distribution |
| **Write Handling** | Master only (usually) | All nodes can write |
| **Failover** | Manual/assisted | Automatic |
| **Data Consistency** | Eventual | Immediate |
| **Complexity** | Lower | Higher |
| **Use Case** | Read scaling | Write scaling + HA |

---

## Types of Clustering

### 1. Active-Passive Clustering (Failover Cluster)

**Architecture**: One active node, others on standby.

```
        [PRIMARY NODE]
         (Active)
         Handles all traffic
              ↓
         Heartbeat
              ↓
      [STANDBY NODE]
         (Passive)
         Waits for failover
              
Normal Operation: Primary handles everything
Primary Fails: Standby takes over (promoted to primary)
```

#### How Failover Works

```
1. Primary node crashes/becomes unavailable
2. Heartbeat timeout detected
3. Cluster manager promotes standby to primary
4. Standby mounts shared storage / takes over VIP
5. Clients automatically connect to new primary
6. Failed node can rejoin as standby when recovered
```

#### MySQL Active-Passive with Pacemaker

```bash
# Install Pacemaker cluster software
sudo apt-get install pacemaker corosync pcs

# Configure cluster
sudo pcs cluster auth node1 node2
sudo pcs cluster setup --name mysql_cluster node1 node2
sudo pcs cluster start --all

# Configure MySQL resource
sudo pcs resource create mysql_vip ocf:heartbeat:IPaddr2 \
  ip=192.168.1.100 cidr_netmask=24 op monitor interval=30s

sudo pcs resource create mysql_service ocf:heartbeat:mysql \
  binary=/usr/bin/mysqld config=/etc/mysql/my.cnf \
  datadir=/var/lib/mysql op monitor interval=20s

# Create resource group
sudo pcs resource group add mysql_group mysql_vip mysql_service

# Check cluster status
sudo pcs status
```

#### PostgreSQL Active-Passive with Patroni

```yaml
# patroni.yml
scope: postgres_cluster
name: node1

restapi:
  listen: 0.0.0.0:8008
  connect_address: 192.168.1.101:8008

etcd:
  hosts: 192.168.1.100:2379

bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576
    
postgresql:
  listen: 0.0.0.0:5432
  connect_address: 192.168.1.101:5432
  data_dir: /var/lib/postgresql/12/main
  authentication:
    replication:
      username: replicator
      password: password
    superuser:
      username: postgres
      password: postgres
```

#### Advantages

✅ **Simple**: Easy to understand
✅ **Data consistency**: Only one node writes
✅ **Automatic failover**: Quick recovery
✅ **Resource efficient**: Standby can be smaller spec

#### Disadvantages

❌ **Wasted resources**: Standby idle during normal operation
❌ **No read scaling**: Can't use standby for reads (in pure form)
❌ **Failover time**: Brief outage during switch

#### Use Cases

✅ Mission-critical applications
✅ Financial systems
✅ When data consistency > all else
✅ Small to medium workloads

---

### 2. Active-Active Clustering (Multi-Master Cluster)

**Architecture**: All nodes are active and handle read/write traffic.

```
        [NODE 1]          [NODE 2]          [NODE 3]
      Read/Write ✍📖    Read/Write ✍📖    Read/Write ✍📖
             ↓                ↓                ↓
      ┌──────┴────────────────┴────────────────┴──────┐
      │        Shared Storage / Sync Layer            │
      └───────────────────────────────────────────────┘
```

#### MySQL Cluster (NDB)

```sql
-- Configuration example
[ndbd default]
NoOfReplicas=2
DataMemory=80M
IndexMemory=18M

[ndb_mgmd]
hostname=192.168.1.100
datadir=/var/lib/mysql-cluster

[ndbd]
hostname=192.168.1.101
datadir=/usr/local/mysql/data

[ndbd]
hostname=192.168.1.102
datadir=/usr/local/mysql/data

[mysqld]
ndbcluster
ndb-connectstring=192.168.1.100
```

#### Galera Cluster (MySQL/MariaDB)

```sql
-- Configuration on each node
[mysqld]
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so
wsrep_cluster_name="my_galera_cluster"
wsrep_cluster_address="gcomm://192.168.1.101,192.168.1.102,192.168.1.103"
wsrep_node_name="node1"
wsrep_node_address="192.168.1.101"
wsrep_sst_method=rsync
binlog_format=row
default_storage_engine=InnoDB

-- Bootstrap first node
galera_new_cluster

-- Start other nodes (they join automatically)
systemctl start mysql

-- Check cluster status
SHOW STATUS LIKE 'wsrep_cluster_size';
+--------------------+-------+
| Variable_name      | Value |
+--------------------+-------+
| wsrep_cluster_size | 3     |
+--------------------+-------+
```

#### PostgreSQL Multi-Master (BDR)

```sql
-- Install BDR extension
CREATE EXTENSION bdr;

-- Create BDR group
SELECT bdr.create_node_group(
  node_group_name := 'my_cluster'
);

-- On Node 1
SELECT bdr.create_node(
  node_name := 'node1',
  local_dsn := 'host=192.168.1.101 dbname=mydb'
);

-- On Node 2
SELECT bdr.create_node(
  node_name := 'node2',
  local_dsn := 'host=192.168.1.102 dbname=mydb'
);

SELECT bdr.join_node_group(
  join_target_dsn := 'host=192.168.1.101 dbname=mydb'
);
```

#### Advantages

✅ **High availability**: No single point of failure
✅ **Load distribution**: All nodes handle traffic
✅ **Better resource utilization**: No idle nodes
✅ **Read and write scaling**: Distribute all operations

#### Disadvantages

❌ **Complex setup**: Difficult to configure
❌ **Conflict resolution**: Simultaneous writes to same data
❌ **Network overhead**: Constant synchronization
❌ **Consistency challenges**: CAP theorem trade-offs

#### Use Cases

✅ High-traffic applications
✅ Global applications (multi-region)
✅ Need write scalability
✅ Zero downtime requirements

---

### 3. Shared-Nothing Clustering

**Architecture**: Each node has its own storage; data is partitioned.

```
     [NODE 1]           [NODE 2]           [NODE 3]
   Data: A-H          Data: I-P          Data: Q-Z
   Storage: Disk1     Storage: Disk2     Storage: Disk3
        ↓                  ↓                  ↓
   Independent       Independent       Independent
```

#### Example: PostgreSQL with Citus

```sql
-- Install Citus extension
CREATE EXTENSION citus;

-- Add worker nodes
SELECT master_add_node('worker1', 5432);
SELECT master_add_node('worker2', 5432);

-- Create distributed table
CREATE TABLE events (
    event_id BIGSERIAL,
    user_id BIGINT,
    event_type TEXT,
    event_time TIMESTAMP
);

-- Distribute table across nodes
SELECT create_distributed_table('events', 'user_id');

-- Data automatically sharded across workers
INSERT INTO events (user_id, event_type, event_time)
VALUES (101, 'login', NOW());  -- Goes to worker 1

INSERT INTO events (user_id, event_type, event_time)
VALUES (201, 'purchase', NOW());  -- Goes to worker 2

-- Query automatically distributed
SELECT user_id, COUNT(*) 
FROM events 
WHERE event_time > NOW() - INTERVAL '1 day'
GROUP BY user_id;
-- Parallel execution across all workers
```

#### Advantages

✅ **Horizontal scalability**: Add more nodes for capacity
✅ **No shared storage contention**
✅ **Linear performance scaling**
✅ **Cost-effective**: Use commodity hardware

#### Disadvantages

❌ **Complex queries**: Joins across nodes expensive
❌ **Data distribution**: Must choose partition key carefully
❌ **Rebalancing**: Moving data between nodes
❌ **Application changes**: May need query modifications

---

## High Availability Architectures

### 1. Master-Slave with Automatic Failover

```
                [LOAD BALANCER]
                       ↓
                [MASTER] ←→ [Heartbeat] ←→ [SLAVE]
                  ↓                           ↓
              Writes                      Read Replica
                  
If Master Fails:
1. Heartbeat detects failure
2. Promote Slave to Master
3. Redirect traffic to new Master
4. Old Master rejoins as Slave when recovered
```

#### Setup with ProxySQL + MySQL

```sql
-- ProxySQL Configuration
-- proxysql.cnf
mysql_servers =
(
    { address="192.168.1.101" , port=3306 , hostgroup=0, max_connections=100 },
    { address="192.168.1.102" , port=3306 , hostgroup=1, max_connections=100 }
)

mysql_query_rules =
(
    {
        rule_id=1
        active=1
        match_pattern="^SELECT.*FOR UPDATE"
        destination_hostgroup=0
        apply=1
    },
    {
        rule_id=2
        active=1
        match_pattern="^SELECT"
        destination_hostgroup=1
        apply=1
    }
)

-- Writes go to hostgroup 0 (master)
-- Reads go to hostgroup 1 (slaves)
```

---

### 2. Multi-Region Setup

```
         [US-EAST]              [EU-WEST]            [ASIA-PACIFIC]
            ↓                       ↓                      ↓
       [MASTER 1]  ←→ sync ←→  [MASTER 2]  ←→ sync ←→  [MASTER 3]
            ↓                       ↓                      ↓
      [SLAVE 1A]              [SLAVE 2A]             [SLAVE 3A]
      [SLAVE 1B]              [SLAVE 2B]             [SLAVE 3B]

Each region:
- Local master for low-latency writes
- Local slaves for read scaling
- Cross-region master replication for DR
```

#### Configuration Example

```sql
-- US-EAST Master
[mysqld]
server-id = 1
gtid_mode = ON
enforce_gtid_consistency = ON

-- Replicate to EU-WEST
CHANGE MASTER TO MASTER_HOST='eu.example.com', ...;

-- EU-WEST Master
[mysqld]
server-id = 2
gtid_mode = ON
enforce_gtid_consistency = ON

-- Replicate to ASIA-PACIFIC
CHANGE MASTER TO MASTER_HOST='asia.example.com', ...;
```

---

### 3. Disaster Recovery (DR) Setup

```
     [PRODUCTION]                      [DR SITE]
          ↓                                ↓
     [MASTER]  →→→ Continuous Rep →→→  [DR MASTER]
          ↓                                ↓
    [SLAVE 1]                         [DR SLAVE 1]
    [SLAVE 2]                         [DR SLAVE 2]
    
Normal: DR site passive (reads only or idle)
Disaster: Promote DR master, redirect traffic
```

---

## Monitoring and Maintenance

### Monitoring Replication

**MySQL:**
```sql
-- On Slave
SHOW SLAVE STATUS\G

-- Key metrics:
Slave_IO_Running: Yes
Slave_SQL_Running: Yes
Seconds_Behind_Master: 0
Last_Error: (empty)

-- Replication lag
SELECT 
    TIMESTAMPDIFF(SECOND, 
        CONVERT_TZ(FROM_UNIXTIME(variable_value), '+00:00', @@time_zone),
        NOW()) AS replication_lag_seconds
FROM performance_schema.global_status
WHERE variable_name = 'Slave_last_heartbeat';
```

**PostgreSQL:**
```sql
-- On Primary
SELECT * FROM pg_stat_replication;

-- Shows:
-- application_name | client_addr | state | sync_state | replay_lag
-- slave1          | 192.168.1.2 | streaming | async   | 00:00:00

-- Check replication lag
SELECT 
    client_addr,
    pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS lag_bytes
FROM pg_stat_replication;
```

### Common Issues and Solutions

#### Issue 1: Replication Lag

**Symptoms:**
```sql
Seconds_Behind_Master: 3600  -- 1 hour behind!
```

**Solutions:**
```sql
-- 1. Check slow queries on slave
SET GLOBAL slow_query_log = 1;
SET GLOBAL long_query_time = 1;

-- 2. Parallel replication (MySQL 5.7+)
SET GLOBAL slave_parallel_workers = 4;
SET GLOBAL slave_parallel_type = 'LOGICAL_CLOCK';

-- 3. Increase slave resources (CPU, RAM, Disk I/O)

-- 4. Optimize queries
EXPLAIN SELECT ...;
```

#### Issue 2: Replication Stopped

**Symptoms:**
```sql
Slave_IO_Running: No
Last_IO_Error: Got fatal error 1236
```

**Solutions:**
```sql
-- Skip error (use carefully!)
STOP SLAVE;
SET GLOBAL sql_slave_skip_counter = 1;
START SLAVE;

-- Or reset slave and resync
STOP SLAVE;
RESET SLAVE;
-- Reconfigure from master status
CHANGE MASTER TO ...;
START SLAVE;
```

#### Issue 3: Split-Brain (Multi-Master)

**Symptoms:** Both masters think they're primary after network partition.

**Prevention:**
```sql
-- Use odd number of nodes (3, 5, 7)
-- Implement quorum (majority voting)
-- Use fencing (STONITH - Shoot The Other Node In The Head)

-- PostgreSQL Patroni with etcd
etcd_hosts: '192.168.1.1:2379,192.168.1.2:2379,192.168.1.3:2379'
```

---

## Best Practices

### Replication Best Practices

1. **Monitor Replication Lag**
```bash
#!/bin/bash
# Alert if replication lag > 60 seconds
LAG=$(mysql -e "SHOW SLAVE STATUS\G" | grep "Seconds_Behind_Master" | awk '{print $2}')
if [ "$LAG" -gt 60 ]; then
    echo "ALERT: Replication lag is $LAG seconds"
    # Send alert
fi
```

2. **Use GTIDs (MySQL)**
```sql
[mysqld]
gtid_mode = ON
enforce_gtid_consistency = ON
log_slave_updates = ON

-- Easier failover, no need to track binlog position
```

3. **Regular Backup from Slave**
```bash
# Don't affect master performance
mysqldump -h slave_host -u backup_user -p \
  --single-transaction --master-data=2 \
  --all-databases > backup.sql
```

4. **Test Failover Regularly**
```bash
# Quarterly DR drill
# 1. Simulate master failure
# 2. Promote slave
# 3. Verify application connectivity
# 4. Measure RTO (Recovery Time Objective)
```

### Clustering Best Practices

1. **Use Odd Number of Nodes**
```
3 nodes: Can lose 1
5 nodes: Can lose 2
7 nodes: Can lose 3
```

2. **Separate Application and Database Clusters**
```
App Cluster (Kubernetes):
├── App Pod 1
├── App Pod 2
└── App Pod 3
    ↓ (connects to)
DB Cluster (Galera):
├── DB Node 1
├── DB Node 2
└── DB Node 3
```

3. **Network Considerations**
```
- Low latency between nodes (<10ms preferred)
- Dedicated network for cluster communication
- Monitor network for packet loss
- Use multiple network interfaces if possible
```

4. **Capacity Planning**
```
- Each node should handle 50% of load (2-node cluster)
- Each node should handle 33% of load (3-node cluster)
- Plan for N-1 or N-2 node capacity
```

---

## Comparison Table

| Feature | Master-Slave | Master-Master | Active-Passive | Active-Active | Shared-Nothing |
|---------|--------------|---------------|----------------|---------------|----------------|
| **Write Nodes** | 1 | 2+ | 1 | 2+ | All |
| **Read Nodes** | All | All | 1 | All | All |
| **Failover** | Manual/Auto | Automatic | Automatic | N/A | Automatic |
| **Data Consistency** | Eventual | Eventual | Strong | Strong | Eventual |
| **Complexity** | Low | Medium | Medium | High | High |
| **Write Scalability** | ❌ No | ✅ Yes | ❌ No | ✅ Yes | ✅✅ Excellent |
| **Read Scalability** | ✅ Yes | ✅ Yes | ❌ No | ✅ Yes | ✅✅ Excellent |
| **Setup Difficulty** | Easy | Medium | Medium | Hard | Hard |
| **Conflict Resolution** | N/A | Required | N/A | Required | Required |

---

## Real-World Scenarios

### Scenario 1: E-commerce Platform

**Requirements:**
- 10,000 orders/minute
- 99.99% availability
- Global customers
- Read-heavy (80% reads, 20% writes)

**Solution:**
```
           [MASTER - US-EAST]
                  ↓
     ┌────────────┼────────────┐
     ↓            ↓            ↓
[SLAVE US-W]  [SLAVE EU]  [SLAVE ASIA]
     ↓            ↓            ↓
[Read Scale]  [Read Scale] [Read Scale]

+ Redis cache layer
+ ProxySQL for read/write splitting
+ Automatic failover with Orchestrator
```

### Scenario 2: Financial Trading System

**Requirements:**
- Zero data loss
- <10ms latency
- ACID compliance
- High write throughput

**Solution:**
```
[Galera 3-Node Cluster]
     ↓
Node 1 ←→ Node 2 ←→ Node 3
  ↓          ↓          ↓
Synchronous replication
All nodes can write
Immediate consistency
```

### Scenario 3: Analytics Platform

**Requirements:**
- Petabyte-scale data
- Complex queries
- Historical data
- Separate from production

**Solution:**
```
[PRODUCTION MASTER]
        ↓
 [DEDICATED SLAVE]
        ↓
  [DATA WAREHOUSE]
  (Separate cluster)
        ↓
  ETL Process
        ↓
  [OLAP Cube]
```

---

## Key Takeaways

1. 🔄 **Replication**: Creates copies of data for availability and performance
2. 🔗 **Clustering**: Multiple servers work together as one system
3. ⚖️ **Trade-offs**: Consistency vs Availability vs Partition Tolerance (CAP)
4. 📊 **Choose Based on Needs**: No one-size-fits-all solution
5. 🧪 **Test Failover**: Regularly practice disaster recovery
6. 📈 **Monitor**: Replication lag, cluster health, node status
7. 🌍 **Geographic Distribution**: Place data close to users
8. 💪 **Redundancy**: N+1 or N+2 for true high availability

**Remember:**
> "The best high availability setup is the one that meets your specific RTO (Recovery Time Objective) and RPO (Recovery Point Objective) requirements while staying within budget and complexity constraints!"

---

## 14. Database Partitioning and Sharding

### Overview

**Partitioning** and **Sharding** are data distribution techniques used to:
- 📊 **Scale databases horizontally** - Handle massive data volumes
- ⚡ **Improve query performance** - Access smaller data subsets
- 🚀 **Increase throughput** - Parallel processing
- 💾 **Manage storage efficiently** - Archive old data easily

```
┌────────────────────────────────────────┐
│     Single Large Table (Problem)      │
│   1 Billion Rows - Slow Queries       │
└────────────────────────────────────────┘
                  ↓
        Split into smaller chunks
                  ↓
    ┌─────────────┴─────────────┐
    ↓                           ↓
[PARTITIONING]           [SHARDING]
(Vertical Split)        (Horizontal Split)
Same Server            Multiple Servers
```

---

## What is Partitioning?

**Partitioning** divides a large table into **smaller, more manageable pieces** called **partitions**, all stored within the **same database instance**.

### Key Characteristics:
- ✅ Single database server
- ✅ Transparent to applications (usually)
- ✅ Improves query performance
- ✅ Easier maintenance (drop old partitions)
- ✅ Better I/O distribution

### Partitioning vs Full Table

```
WITHOUT PARTITIONING:
SELECT * FROM orders WHERE order_date = '2025-01-15';
-- Scans entire 100M row table

WITH PARTITIONING:
SELECT * FROM orders WHERE order_date = '2025-01-15';
-- Scans only January 2025 partition (3M rows)
-- 97% less data to scan!
```

---

## Types of Partitioning

### 1. Range Partitioning

**Definition**: Partition data based on ranges of values.

**Best For**: Date/time columns, sequential IDs, age ranges

#### Example 1: Date-Based Partitioning (MySQL)

```sql
-- Create partitioned table by date
CREATE TABLE orders (
    order_id INT NOT NULL,
    customer_id INT,
    order_date DATE NOT NULL,
    total_amount DECIMAL(10,2),
    status VARCHAR(50)
) PARTITION BY RANGE (YEAR(order_date)) (
    PARTITION p2020 VALUES LESS THAN (2021),
    PARTITION p2021 VALUES LESS THAN (2022),
    PARTITION p2022 VALUES LESS THAN (2023),
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION p_future VALUES LESS THAN MAXVALUE
);

-- Query automatically uses partition pruning
SELECT * FROM orders 
WHERE order_date BETWEEN '2024-01-01' AND '2024-12-31';
-- Only scans p2024 partition!

-- Check which partitions are used
EXPLAIN PARTITIONS
SELECT * FROM orders WHERE order_date = '2024-06-15';
-- Output: partitions: p2024
```

#### Example 2: Monthly Partitioning (PostgreSQL)

```sql
-- Create parent table
CREATE TABLE sales (
    sale_id SERIAL,
    sale_date DATE NOT NULL,
    amount DECIMAL(10,2),
    product_id INT
) PARTITION BY RANGE (sale_date);

-- Create partitions for each month
CREATE TABLE sales_2025_01 PARTITION OF sales
    FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');

CREATE TABLE sales_2025_02 PARTITION OF sales
    FOR VALUES FROM ('2025-02-01') TO ('2025-03-01');

CREATE TABLE sales_2025_03 PARTITION OF sales
    FOR VALUES FROM ('2025-03-01') TO ('2025-04-01');

CREATE TABLE sales_2025_04 PARTITION OF sales
    FOR VALUES FROM ('2025-04-01') TO ('2025-05-01');

-- Create indexes on each partition
CREATE INDEX idx_sales_2025_01_date ON sales_2025_01(sale_date);
CREATE INDEX idx_sales_2025_02_date ON sales_2025_02(sale_date);

-- Insert data (automatically routed to correct partition)
INSERT INTO sales (sale_date, amount, product_id)
VALUES ('2025-01-15', 99.99, 101);  -- Goes to sales_2025_01

INSERT INTO sales (sale_date, amount, product_id)
VALUES ('2025-03-20', 149.99, 102);  -- Goes to sales_2025_03

-- Query with partition pruning
SELECT * FROM sales 
WHERE sale_date BETWEEN '2025-02-01' AND '2025-02-28';
-- Only scans sales_2025_02
```

#### Example 3: ID Range Partitioning

```sql
-- Partition by user ID ranges
CREATE TABLE users (
    user_id BIGINT NOT NULL,
    username VARCHAR(100),
    email VARCHAR(255),
    created_at TIMESTAMP
) PARTITION BY RANGE (user_id) (
    PARTITION p0 VALUES LESS THAN (1000000),
    PARTITION p1 VALUES LESS THAN (2000000),
    PARTITION p2 VALUES LESS THAN (3000000),
    PARTITION p3 VALUES LESS THAN (4000000),
    PARTITION p4 VALUES LESS THAN MAXVALUE
);

-- User ID 500,000 → p0
-- User ID 1,500,000 → p1
-- User ID 3,500,000 → p3
```

#### Advantages

✅ **Easy to understand and implement**
✅ **Excellent for time-series data**
✅ **Easy to drop old data** (DROP PARTITION p2020)
✅ **Partition pruning very effective**

#### Disadvantages

❌ **Can lead to unbalanced partitions** (hot partitions)
❌ **Requires planning partition boundaries**
❌ **Manual maintenance** (adding new partitions)

---

### 2. List Partitioning

**Definition**: Partition data based on a discrete list of values.

**Best For**: Categories, regions, status codes, countries

#### Example 1: Regional Partitioning (MySQL)

```sql
-- Partition by region/country
CREATE TABLE customers (
    customer_id INT NOT NULL,
    customer_name VARCHAR(100),
    country VARCHAR(50),
    region VARCHAR(50),
    registration_date DATE
) PARTITION BY LIST COLUMNS(region) (
    PARTITION p_north_america VALUES IN ('USA', 'Canada', 'Mexico'),
    PARTITION p_europe VALUES IN ('UK', 'Germany', 'France', 'Spain', 'Italy'),
    PARTITION p_asia VALUES IN ('China', 'Japan', 'India', 'Singapore'),
    PARTITION p_other VALUES IN ('Brazil', 'Australia', 'South Africa')
);

-- Query specific region
SELECT * FROM customers WHERE region = 'Germany';
-- Only scans p_europe partition
```

#### Example 2: Status-Based Partitioning (PostgreSQL)

```sql
-- Partition orders by status
CREATE TABLE orders (
    order_id SERIAL,
    customer_id INT,
    status VARCHAR(20),
    order_date DATE,
    total DECIMAL(10,2)
) PARTITION BY LIST (status);

-- Create partitions
CREATE TABLE orders_pending PARTITION OF orders
    FOR VALUES IN ('pending', 'processing', 'awaiting_payment');

CREATE TABLE orders_active PARTITION OF orders
    FOR VALUES IN ('confirmed', 'shipped', 'in_transit');

CREATE TABLE orders_completed PARTITION OF orders
    FOR VALUES IN ('delivered', 'completed');

CREATE TABLE orders_cancelled PARTITION OF orders
    FOR VALUES IN ('cancelled', 'refunded', 'failed');

-- Insert automatically routes to correct partition
INSERT INTO orders (customer_id, status, order_date, total)
VALUES (101, 'pending', '2025-11-12', 299.99);  -- → orders_pending

INSERT INTO orders (customer_id, status, order_date, total)
VALUES (102, 'delivered', '2025-11-10', 599.99);  -- → orders_completed

-- Query specific status
SELECT * FROM orders WHERE status = 'shipped';
-- Only scans orders_active partition
```

#### Example 3: Department Partitioning

```sql
-- Partition employees by department
CREATE TABLE employees (
    emp_id INT,
    emp_name VARCHAR(100),
    department VARCHAR(50),
    salary DECIMAL(10,2),
    hire_date DATE
) PARTITION BY LIST COLUMNS(department) (
    PARTITION p_engineering VALUES IN ('Engineering', 'R&D', 'QA'),
    PARTITION p_sales VALUES IN ('Sales', 'Marketing', 'Business Development'),
    PARTITION p_operations VALUES IN ('Operations', 'Support', 'IT'),
    PARTITION p_admin VALUES IN ('HR', 'Finance', 'Legal', 'Admin')
);
```

#### Advantages

✅ **Perfect for categorical data**
✅ **Clear data separation by business logic**
✅ **Easy partition pruning**
✅ **Intuitive for application logic**

#### Disadvantages

❌ **Must know all possible values upfront**
❌ **Uneven partition sizes**
❌ **Adding new categories requires ALTER TABLE**

---

### 3. Hash Partitioning

**Definition**: Partition data using a hash function on a column.

**Best For**: Evenly distributing data, no natural partitioning key

#### Example 1: Hash by User ID (MySQL)

```sql
-- Create hash partitioned table
CREATE TABLE user_sessions (
    session_id BIGINT NOT NULL,
    user_id INT NOT NULL,
    login_time TIMESTAMP,
    ip_address VARCHAR(50),
    user_agent TEXT
) PARTITION BY HASH(user_id)
PARTITIONS 8;  -- Creates 8 partitions: p0, p1, p2, ..., p7

-- Data distributed evenly:
-- user_id = 100 → hash(100) % 8 → Partition p4
-- user_id = 201 → hash(201) % 8 → Partition p1
-- user_id = 350 → hash(350) % 8 → Partition p6

-- Query
SELECT * FROM user_sessions WHERE user_id = 12345;
-- MySQL calculates hash and scans only one partition
```

#### Example 2: Hash Partitioning (PostgreSQL)

```sql
-- Create hash partitioned table
CREATE TABLE transactions (
    transaction_id BIGSERIAL,
    account_id BIGINT NOT NULL,
    amount DECIMAL(10,2),
    transaction_date TIMESTAMP,
    description TEXT
) PARTITION BY HASH (account_id);

-- Create 4 hash partitions
CREATE TABLE transactions_p0 PARTITION OF transactions
    FOR VALUES WITH (MODULUS 4, REMAINDER 0);

CREATE TABLE transactions_p1 PARTITION OF transactions
    FOR VALUES WITH (MODULUS 4, REMAINDER 1);

CREATE TABLE transactions_p2 PARTITION OF transactions
    FOR VALUES WITH (MODULUS 4, REMAINDER 2);

CREATE TABLE transactions_p3 PARTITION OF transactions
    FOR VALUES WITH (MODULUS 4, REMAINDER 3);

-- Insert data (evenly distributed)
INSERT INTO transactions (account_id, amount, transaction_date, description)
VALUES (12345, 100.00, NOW(), 'Payment');  -- Goes to specific partition based on hash

-- Verify distribution
SELECT 
    tableoid::regclass AS partition_name,
    COUNT(*) AS row_count
FROM transactions
GROUP BY tableoid;

/*
 partition_name  | row_count
-----------------+-----------
 transactions_p0 |   250000
 transactions_p1 |   250500
 transactions_p2 |   249800
 transactions_p3 |   250200
(4 rows) -- Roughly equal distribution
*/
```

#### Advantages

✅ **Even data distribution** (no hot partitions)
✅ **Automatic load balancing**
✅ **No need to plan ranges or lists**
✅ **Good for high-write workloads**

#### Disadvantages

❌ **Poor for range queries** (can't prune partitions)
❌ **Requires exact key match** for partition pruning
❌ **Changing partition count requires reorganization**

---

### 4. Composite Partitioning (Sub-Partitioning)

**Definition**: Combine multiple partitioning strategies.

**Common Patterns:**
- Range + Hash
- Range + List
- List + Hash

#### Example 1: Range-Hash Partitioning (MySQL)

```sql
-- Partition by year (range), then by region hash
CREATE TABLE sales_data (
    sale_id BIGINT,
    sale_date DATE NOT NULL,
    region_id INT NOT NULL,
    amount DECIMAL(10,2),
    product_id INT
) PARTITION BY RANGE (YEAR(sale_date))
SUBPARTITION BY HASH(region_id)
SUBPARTITIONS 4 (
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026)
);

-- Creates: p2023_sp0, p2023_sp1, p2023_sp2, p2023_sp3
--          p2024_sp0, p2024_sp1, p2024_sp2, p2024_sp3
--          p2025_sp0, p2025_sp1, p2025_sp2, p2025_sp3
-- Total: 12 partitions
```

#### Example 2: Range-List Partitioning (PostgreSQL)

```sql
-- Partition by year, then by quarter
CREATE TABLE quarterly_sales (
    sale_id SERIAL,
    sale_date DATE NOT NULL,
    quarter INT NOT NULL,
    amount DECIMAL(10,2)
) PARTITION BY RANGE (EXTRACT(YEAR FROM sale_date));

-- Create year partitions
CREATE TABLE sales_2024 PARTITION OF quarterly_sales
    FOR VALUES FROM (2024) TO (2025)
    PARTITION BY LIST (quarter);

CREATE TABLE sales_2025 PARTITION OF quarterly_sales
    FOR VALUES FROM (2025) TO (2026)
    PARTITION BY LIST (quarter);

-- Create quarter sub-partitions for 2024
CREATE TABLE sales_2024_q1 PARTITION OF sales_2024
    FOR VALUES IN (1);
CREATE TABLE sales_2024_q2 PARTITION OF sales_2024
    FOR VALUES IN (2);
CREATE TABLE sales_2024_q3 PARTITION OF sales_2024
    FOR VALUES IN (3);
CREATE TABLE sales_2024_q4 PARTITION OF sales_2024
    FOR VALUES IN (4);

-- Create quarter sub-partitions for 2025
CREATE TABLE sales_2025_q1 PARTITION OF sales_2025
    FOR VALUES IN (1);
CREATE TABLE sales_2025_q2 PARTITION OF sales_2025
    FOR VALUES IN (2);
CREATE TABLE sales_2025_q3 PARTITION OF sales_2025
    FOR VALUES IN (3);
CREATE TABLE sales_2025_q4 PARTITION OF sales_2025
    FOR VALUES IN (4);
```

---

## Partition Management Operations

### Adding Partitions

**MySQL:**
```sql
-- Add new partition for future year
ALTER TABLE orders 
ADD PARTITION (
    PARTITION p2026 VALUES LESS THAN (2027)
);

-- Add partition with reorganization
ALTER TABLE orders 
REORGANIZE PARTITION p_future INTO (
    PARTITION p2026 VALUES LESS THAN (2027),
    PARTITION p_future VALUES LESS THAN MAXVALUE
);
```

**PostgreSQL:**
```sql
-- Add new month partition
CREATE TABLE sales_2025_12 PARTITION OF sales
    FOR VALUES FROM ('2025-12-01') TO ('2026-01-01');
```

### Dropping Partitions

**MySQL:**
```sql
-- Drop old partition (fast way to delete old data!)
ALTER TABLE orders DROP PARTITION p2020;
-- Much faster than DELETE FROM orders WHERE YEAR(order_date) = 2020;
```

**PostgreSQL:**
```sql
-- Detach partition (can be reattached later)
ALTER TABLE sales DETACH PARTITION sales_2023_01;

-- Drop detached partition
DROP TABLE sales_2023_01;
```

### Merging Partitions

**MySQL:**
```sql
-- Merge multiple partitions
ALTER TABLE orders 
REORGANIZE PARTITION p2020, p2021, p2022 INTO (
    PARTITION p_archive VALUES LESS THAN (2023)
);
```

### Splitting Partitions

**MySQL:**
```sql
-- Split a partition
ALTER TABLE users
REORGANIZE PARTITION p4 INTO (
    PARTITION p4 VALUES LESS THAN (4500000),
    PARTITION p5 VALUES LESS THAN MAXVALUE
);
```

---

## Partition Pruning

**Partition Pruning** is the optimizer's ability to **skip scanning irrelevant partitions**.

### Example: Effective Partition Pruning

```sql
-- Table partitioned by order_date (monthly)
CREATE TABLE orders (
    order_id INT,
    customer_id INT,
    order_date DATE,
    amount DECIMAL(10,2)
) PARTITION BY RANGE (YEAR(order_date) * 100 + MONTH(order_date)) (
    PARTITION p202401 VALUES LESS THAN (202402),
    PARTITION p202402 VALUES LESS THAN (202403),
    PARTITION p202403 VALUES LESS THAN (202404),
    -- ... more partitions
    PARTITION p202511 VALUES LESS THAN (202512),
    PARTITION p202512 VALUES LESS THAN (202600)
);

-- ✅ GOOD: Partition pruning works
EXPLAIN SELECT * FROM orders 
WHERE order_date BETWEEN '2025-06-01' AND '2025-06-30';
-- Scans only p202506

-- ✅ GOOD: Exact match
SELECT * FROM orders WHERE order_date = '2025-11-12';
-- Scans only p202511

-- ❌ BAD: No partition pruning
SELECT * FROM orders WHERE MONTH(order_date) = 6;
-- Scans ALL partitions (function on partition key)

-- ❌ BAD: No partition key in WHERE
SELECT * FROM orders WHERE customer_id = 12345;
-- Scans ALL partitions
```

### Verifying Partition Pruning

**MySQL:**
```sql
EXPLAIN PARTITIONS
SELECT * FROM orders WHERE order_date = '2025-06-15';

-- Output:
-- partitions: p202506  ← Only one partition scanned
```

**PostgreSQL:**
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM sales WHERE sale_date = '2025-06-15';

-- Output shows which partitions were scanned
-- Seq Scan on sales_2025_06
-- Planning Time: 0.123 ms
-- Execution Time: 2.456 ms
```

---

## What is Sharding?

**Sharding** (Horizontal Partitioning) distributes data across **multiple database servers** (shards).

### Key Characteristics:
- ✅ Multiple database servers
- ✅ Each shard = independent database
- ✅ True horizontal scalability
- ✅ No single server bottleneck
- ⚠️ More complex than partitioning
- ⚠️ Application changes often required

### Sharding vs Partitioning

| Feature | Partitioning | Sharding |
|---------|--------------|----------|
| **Location** | Single server | Multiple servers |
| **Scale** | Vertical (bigger server) | Horizontal (more servers) |
| **Complexity** | Low-Medium | High |
| **Cost** | Lower | Higher |
| **Failover** | Built-in | Must implement |
| **Joins** | Easy | Difficult/Impossible |
| **Transparency** | Mostly transparent | Requires app changes |

### Sharding Visualization

```
                [APPLICATION]
                      ↓
              [SHARD ROUTER]
                      ↓
        ┌─────────────┼─────────────┐
        ↓             ↓             ↓
   [SHARD 1]     [SHARD 2]     [SHARD 3]
   Users: A-H    Users: I-P    Users: Q-Z
   Server 1      Server 2      Server 3
```

---

## Sharding Strategies

### 1. Range-Based Sharding

**How it works**: Distribute data based on ranges of shard key values.

```
User IDs 1-1M       → Shard 1
User IDs 1M-2M      → Shard 2
User IDs 2M-3M      → Shard 3
User IDs 3M+        → Shard 4
```

#### Implementation Example

```python
# Python application code
class RangeShardRouter:
    def __init__(self):
        self.shards = {
            'shard1': {'host': 'db1.example.com', 'range': (1, 1000000)},
            'shard2': {'host': 'db2.example.com', 'range': (1000001, 2000000)},
            'shard3': {'host': 'db3.example.com', 'range': (2000001, 3000000)},
            'shard4': {'host': 'db4.example.com', 'range': (3000001, float('inf'))}
        }
    
    def get_shard(self, user_id):
        for shard_name, shard_info in self.shards.items():
            min_id, max_id = shard_info['range']
            if min_id <= user_id <= max_id:
                return shard_info['host']
        return None
    
    def insert_user(self, user_id, username, email):
        shard_host = self.get_shard(user_id)
        conn = connect_to_db(shard_host)
        conn.execute(
            "INSERT INTO users (user_id, username, email) VALUES (?, ?, ?)",
            (user_id, username, email)
        )
    
    def get_user(self, user_id):
        shard_host = self.get_shard(user_id)
        conn = connect_to_db(shard_host)
        return conn.execute(
            "SELECT * FROM users WHERE user_id = ?",
            (user_id,)
        ).fetchone()

# Usage
router = RangeShardRouter()
router.insert_user(500000, 'alice', 'alice@example.com')  # → Shard 1
router.insert_user(1500000, 'bob', 'bob@example.com')     # → Shard 2
router.insert_user(2500000, 'charlie', 'charlie@example.com')  # → Shard 3
```

#### Advantages

✅ **Simple to implement**
✅ **Range queries possible** (within shard)
✅ **Easy to add new shards** (extend ranges)

#### Disadvantages

❌ **Hot shards** (uneven distribution)
❌ **Requires rebalancing** as data grows
❌ **Predictable shard location** (potential security issue)

---

### 2. Hash-Based Sharding

**How it works**: Use hash function to determine shard.

```
hash(user_id) % num_shards = shard_number

hash(12345) % 4 = 1 → Shard 1
hash(67890) % 4 = 2 → Shard 2
hash(24680) % 4 = 0 → Shard 0
hash(13579) % 4 = 3 → Shard 3
```

#### Implementation Example

```python
import hashlib

class HashShardRouter:
    def __init__(self, num_shards=4):
        self.num_shards = num_shards
        self.shards = {
            0: 'db1.example.com',
            1: 'db2.example.com',
            2: 'db3.example.com',
            3: 'db4.example.com'
        }
    
    def get_shard_id(self, key):
        # Use consistent hashing
        hash_value = int(hashlib.md5(str(key).encode()).hexdigest(), 16)
        return hash_value % self.num_shards
    
    def get_shard_host(self, key):
        shard_id = self.get_shard_id(key)
        return self.shards[shard_id]
    
    def insert_user(self, user_id, username, email):
        shard_host = self.get_shard_host(user_id)
        conn = connect_to_db(shard_host)
        conn.execute(
            "INSERT INTO users (user_id, username, email) VALUES (?, ?, ?)",
            (user_id, username, email)
        )
    
    def get_user(self, user_id):
        shard_host = self.get_shard_host(user_id)
        conn = connect_to_db(shard_host)
        return conn.execute(
            "SELECT * FROM users WHERE user_id = ?",
            (user_id,)
        ).fetchone()

# Usage
router = HashShardRouter(num_shards=4)
router.insert_user(12345, 'alice', 'alice@example.com')    # → Shard 1
router.insert_user(67890, 'bob', 'bob@example.com')        # → Shard 2
router.insert_user(24680, 'charlie', 'charlie@example.com')  # → Shard 0
```

#### Advantages

✅ **Even data distribution**
✅ **No hot shards**
✅ **Predictable performance**

#### Disadvantages

❌ **Range queries impossible** (data scattered)
❌ **Adding shards = resharding** (rehash all data)
❌ **Related data may be on different shards**

---

### 3. Consistent Hashing

**Problem with simple hash**: Adding/removing shards requires rehashing **all** data.

**Solution**: Consistent hashing minimizes data movement.

```
Hash Ring (0 to 2^32 - 1):

         [Shard 1]
              ↓
    ┌─────────────────┐
    │      Hash       │
    │      Ring       │  ← [Shard 2]
    │                 │
    └─────────────────┘
         ↑
    [Shard 3]

When adding Shard 4:
- Only data between Shard 3 and Shard 4 moves
- Other shards unaffected
```

#### Implementation

```python
import hashlib
import bisect

class ConsistentHashRing:
    def __init__(self, nodes=None, replicas=150):
        self.replicas = replicas  # Virtual nodes per physical node
        self.ring = {}
        self.sorted_keys = []
        
        if nodes:
            for node in nodes:
                self.add_node(node)
    
    def _hash(self, key):
        return int(hashlib.md5(str(key).encode()).hexdigest(), 16)
    
    def add_node(self, node):
        """Add a node with virtual replicas"""
        for i in range(self.replicas):
            virtual_key = f"{node}:{i}"
            hash_value = self._hash(virtual_key)
            self.ring[hash_value] = node
            bisect.insort(self.sorted_keys, hash_value)
    
    def remove_node(self, node):
        """Remove a node"""
        for i in range(self.replicas):
            virtual_key = f"{node}:{i}"
            hash_value = self._hash(virtual_key)
            del self.ring[hash_value]
            self.sorted_keys.remove(hash_value)
    
    def get_node(self, key):
        """Get the node responsible for this key"""
        if not self.ring:
            return None
        
        hash_value = self._hash(key)
        idx = bisect.bisect(self.sorted_keys, hash_value)
        
        # Wrap around if necessary
        if idx == len(self.sorted_keys):
            idx = 0
        
        return self.ring[self.sorted_keys[idx]]

# Usage
ring = ConsistentHashRing(
    nodes=['db1.example.com', 'db2.example.com', 'db3.example.com']
)

# Get shard for keys
print(ring.get_node('user_12345'))  # db2.example.com
print(ring.get_node('user_67890'))  # db1.example.com

# Add new shard (only some keys remapped)
ring.add_node('db4.example.com')

# Remove shard (only affected keys remapped)
ring.remove_node('db2.example.com')
```

#### Advantages

✅ **Minimal data movement** when adding/removing shards
✅ **Even distribution** with virtual nodes
✅ **Elastic scaling**

#### Disadvantages

❌ **More complex implementation**
❌ **Still no range queries**

---

### 4. Geographic Sharding

**How it works**: Shard by geographic location.

```
US East Users     → Shard 1 (us-east-1)
US West Users     → Shard 2 (us-west-1)
Europe Users      → Shard 3 (eu-west-1)
Asia Users        → Shard 4 (ap-south-1)
```

#### Implementation

```sql
-- Application routing logic
class GeoShardRouter:
    def __init__(self):
        self.shards = {
            'us-east': 'db-us-east.example.com',
            'us-west': 'db-us-west.example.com',
            'europe': 'db-europe.example.com',
            'asia': 'db-asia.example.com'
        }
    
    def get_shard(self, user_region):
        return self.shards.get(user_region, self.shards['us-east'])
    
    def insert_user(self, user_id, region, username, email):
        shard_host = self.get_shard(region)
        conn = connect_to_db(shard_host)
        conn.execute(
            "INSERT INTO users (user_id, region, username, email) "
            "VALUES (?, ?, ?, ?)",
            (user_id, region, username, email)
        )

# Usage
router = GeoShardRouter()
router.insert_user(1, 'us-east', 'alice', 'alice@example.com')
router.insert_user(2, 'europe', 'bob', 'bob@example.com')
router.insert_user(3, 'asia', 'charlie', 'charlie@example.com')
```

#### Advantages

✅ **Low latency** (data close to users)
✅ **Data sovereignty** (GDPR compliance)
✅ **Natural partition** by business logic

#### Disadvantages

❌ **Uneven shard sizes** (population differences)
❌ **Cross-shard queries expensive**
❌ **User relocation** requires data migration

---

### 5. Directory-Based Sharding (Lookup Table)

**How it works**: Maintain a lookup table that maps keys to shards.

```
┌───────────┬──────────┐
│ User ID   │ Shard    │
├───────────┼──────────┤
│ 1-100K    │ Shard 1  │
│ 100K-250K │ Shard 2  │
│ 250K-400K │ Shard 1  │
│ 400K-600K │ Shard 3  │
│ 600K+     │ Shard 2  │
└───────────┴──────────┘
```

#### Implementation

```python
class DirectoryShardRouter:
    def __init__(self):
        # Shard mapping stored in fast cache (Redis)
        self.directory = {
            'user_12345': 'shard1',
            'user_67890': 'shard2',
            'user_24680': 'shard1',
            'user_13579': 'shard3'
        }
        self.shards = {
            'shard1': 'db1.example.com',
            'shard2': 'db2.example.com',
            'shard3': 'db3.example.com'
        }
    
    def get_shard(self, user_key):
        shard_id = self.directory.get(user_key)
        if not shard_id:
            # Assign to least loaded shard
            shard_id = self.assign_shard(user_key)
        return self.shards[shard_id]
    
    def assign_shard(self, user_key):
        # Logic to choose best shard
        # Could be: least loaded, geographic, random, etc.
        shard_id = 'shard1'  # Simplified
        self.directory[user_key] = shard_id
        return shard_id
    
    def rebalance(self, user_key, new_shard):
        """Move user to different shard"""
        old_shard_id = self.directory[user_key]
        old_shard = self.shards[old_shard_id]
        new_shard_host = self.shards[new_shard]
        
        # 1. Copy data to new shard
        # 2. Update directory
        self.directory[user_key] = new_shard
        # 3. Delete from old shard
```

#### Advantages

✅ **Flexible rebalancing**
✅ **Can optimize placement**
✅ **No resharding needed**

#### Disadvantages

❌ **Directory is single point of failure**
❌ **Extra lookup overhead**
❌ **Directory can become large**

---

## Sharding Challenges

### 1. Cross-Shard Queries

**Problem**: JOIN queries across shards are expensive/impossible.

```sql
-- BAD: Users on Shard 1, Orders on Shard 2
SELECT u.username, o.order_id, o.total
FROM users u
JOIN orders o ON u.user_id = o.user_id
WHERE u.user_id = 12345;

-- Must query both shards and join in application layer!
```

**Solutions:**

#### Solution 1: Denormalization
```sql
-- Store user info in orders table
CREATE TABLE orders (
    order_id BIGINT,
    user_id BIGINT,
    username VARCHAR(100),  -- Denormalized
    user_email VARCHAR(255), -- Denormalized
    total DECIMAL(10,2)
);
```

#### Solution 2: Application-Level Joins
```python
def get_user_orders(user_id):
    # Get user from users shard
    user_shard = get_shard('users', user_id)
    user = user_shard.query("SELECT * FROM users WHERE user_id = ?", user_id)
    
    # Get orders from orders shard
    orders_shard = get_shard('orders', user_id)
    orders = orders_shard.query("SELECT * FROM orders WHERE user_id = ?", user_id)
    
    # Join in application
    return {
        'user': user,
        'orders': orders
    }
```

#### Solution 3: Co-location (Shard by Same Key)
```python
# Both users and orders sharded by user_id
# Always on same shard = JOINs work!
def get_shard(user_id):
    return hash(user_id) % 4

shard = get_shard(12345)
# Query both tables on same shard
result = shard.query("""
    SELECT u.username, o.order_id, o.total
    FROM users u
    JOIN orders o ON u.user_id = o.user_id
    WHERE u.user_id = ?
""", 12345)
```

---

### 2. Distributed Transactions

**Problem**: ACID transactions across shards are difficult.

```python
# BAD: Transfer money between users on different shards
def transfer_money(from_user_id, to_user_id, amount):
    # from_user_id on Shard 1
    # to_user_id on Shard 2
    
    # How to ensure atomicity?
    shard1.execute("UPDATE accounts SET balance = balance - ? WHERE user_id = ?", 
                   amount, from_user_id)
    
    shard2.execute("UPDATE accounts SET balance = balance + ? WHERE user_id = ?", 
                   amount, to_user_id)
    
    # What if shard2 fails? Money lost!
```

**Solutions:**

#### Solution 1: Two-Phase Commit (2PC)
```python
def transfer_money_2pc(from_user_id, to_user_id, amount):
    transaction_id = generate_transaction_id()
    
    # Phase 1: PREPARE
    shard1_ready = shard1.prepare("UPDATE accounts SET balance = balance - ? ...", 
                                   transaction_id)
    shard2_ready = shard2.prepare("UPDATE accounts SET balance = balance + ? ...", 
                                   transaction_id)
    
    # Phase 2: COMMIT or ABORT
    if shard1_ready and shard2_ready:
        shard1.commit(transaction_id)
        shard2.commit(transaction_id)
        return True
    else:
        shard1.rollback(transaction_id)
        shard2.rollback(transaction_id)
        return False
```

#### Solution 2: Saga Pattern
```python
def transfer_money_saga(from_user_id, to_user_id, amount):
    try:
        # Step 1: Debit from account
        shard1.execute("UPDATE accounts SET balance = balance - ? WHERE user_id = ?",
                       amount, from_user_id)
        
        # Step 2: Credit to account
        shard2.execute("UPDATE accounts SET balance = balance + ? WHERE user_id = ?",
                       amount, to_user_id)
        
    except Exception as e:
        # Compensating transaction: refund
        shard1.execute("UPDATE accounts SET balance = balance + ? WHERE user_id = ?",
                       amount, from_user_id)
        raise e
```

#### Solution 3: Avoid Cross-Shard Transactions
```python
# Design principle: Keep related data together
# Shard by account_id, not user_id
# All transactions for an account on same shard
```

---

### 3. Rebalancing Shards

**Problem**: Adding/removing shards requires data migration.

**Strategies:**

#### Strategy 1: Planned Downtime
```bash
# Maintenance window approach
# 1. Take application offline
# 2. Migrate data to new shard configuration
# 3. Update application config
# 4. Bring application online
```

#### Strategy 2: Online Rebalancing
```python
def online_rebalance(old_shard, new_shard, key_range):
    # 1. Dual writes: Write to both old and new shard
    enable_dual_writes(old_shard, new_shard, key_range)
    
    # 2. Copy existing data
    copy_data(old_shard, new_shard, key_range)
    
    # 3. Switch reads to new shard
    switch_reads(new_shard, key_range)
    
    # 4. Stop writing to old shard
    disable_dual_writes(old_shard, key_range)
    
    # 5. Delete data from old shard
    delete_data(old_shard, key_range)
```

---

### 4. Global Secondary Indexes

**Problem**: Secondary indexes require scanning all shards.

```sql
-- Users sharded by user_id
-- Query by email requires scanning ALL shards
SELECT * FROM users WHERE email = 'alice@example.com';
-- Must query Shard 1, Shard 2, Shard 3, Shard 4...
```

**Solutions:**

#### Solution 1: Scatter-Gather
```python
def find_user_by_email(email):
    results = []
    
    # Query all shards in parallel
    with ThreadPoolExecutor() as executor:
        futures = [
            executor.submit(shard.query, 
                          "SELECT * FROM users WHERE email = ?", email)
            for shard in all_shards
        ]
        
        for future in futures:
            result = future.result()
            if result:
                results.append(result)
    
    return results[0] if results else None
```

#### Solution 2: Global Index Table
```sql
-- Separate lookup table (single shard or dedicated service)
CREATE TABLE email_to_shard (
    email VARCHAR(255) PRIMARY KEY,
    user_id BIGINT,
    shard_id INT
);

-- Lookup flow:
-- 1. Query email_to_shard to get shard_id
-- 2. Query specific shard for user data
```

#### Solution 3: Duplicate Data
```sql
-- User data on primary shard (by user_id)
-- Duplicate user data on secondary shard (by email)
-- Trade-off: Storage vs Query performance
```

---

## Sharding in Practice

### Example 1: Instagram Sharding

**Sharding Strategy**: Modified range-based

```python
# Instagram's approach (simplified)
def get_shard_id(user_id):
    # Use first few bits of user_id to determine shard
    # Allows sequential IDs within a shard
    shard_bits = 13  # 8192 shards
    shard_id = user_id >> (64 - shard_bits)
    return shard_id

# Generated user IDs encode shard information
def generate_user_id(shard_id):
    timestamp = int(time.time() * 1000)  # milliseconds
    sequence = get_next_sequence()  # per-shard sequence
    
    # 64-bit ID:
    # - 41 bits: timestamp
    # - 13 bits: shard ID
    # - 10 bits: sequence
    user_id = (timestamp << 23) | (shard_id << 10) | sequence
    return user_id
```

### Example 2: MongoDB Sharding

```javascript
// Enable sharding on database
sh.enableSharding("mydb")

// Shard collection by user_id (hashed)
sh.shardCollection("mydb.users", { "user_id": "hashed" })

// MongoDB automatically:
// - Distributes data across shards
// - Routes queries to correct shards
// - Balances chunks across shards

// Query (transparent to application)
db.users.find({ user_id: 12345 })
// MongoDB router (mongos) determines which shard has this user

// Insert (transparent to application)
db.users.insert({ user_id: 67890, name: "Alice" })
// MongoDB router determines target shard and inserts
```

### Example 3: Vitess (MySQL Sharding)

```sql
-- Vitess manages MySQL shards

-- Create keyspace (logical database)
CREATE KEYSPACE customer_keyspace;

-- Define sharding scheme
CREATE VSCHEMA ON customer_keyspace AS '{
  "sharded": true,
  "vindexes": {
    "hash": {
      "type": "hash"
    }
  },
  "tables": {
    "customers": {
      "column_vindexes": [
        {
          "column": "customer_id",
          "name": "hash"
        }
      ]
    }
  }
}';

-- Application queries normally
SELECT * FROM customers WHERE customer_id = 12345;
-- Vitess routes to correct shard

-- Cross-shard query (Vitess handles aggregation)
SELECT region, COUNT(*) FROM customers GROUP BY region;
-- Vitess queries all shards and combines results
```

---

## Choosing Partition/Shard Key

### Good Shard Key Characteristics:

1. **High Cardinality**: Many distinct values
   ```
   ✅ user_id (millions of values)
   ✅ email (unique per user)
   ❌ country (only ~200 values)
   ❌ status (only 3-5 values)
   ```

2. **Even Distribution**: No hot shards
   ```
   ✅ hash(user_id)
   ❌ signup_date (recent dates get all traffic)
   ```

3. **Query Pattern Alignment**: Queries include shard key
   ```
   ✅ "SELECT * FROM users WHERE user_id = ?" (includes key)
   ❌ "SELECT * FROM users WHERE email = ?" (missing key)
   ```

4. **Low Write Contention**: Avoid monotonically increasing keys
   ```
   ❌ AUTO_INCREMENT (all new writes go to last shard)
   ✅ UUID or hash-based ID (distributed writes)
   ```

### Examples of Good vs Bad Shard Keys

```sql
-- E-commerce platform

-- ❌ BAD: Shard by order_date
-- Recent dates = hot shard
-- Historical queries scan all shards
CREATE TABLE orders (
    order_id BIGINT,
    customer_id BIGINT,
    order_date DATE,
    total DECIMAL(10,2)
) SHARD KEY (order_date);

-- ✅ GOOD: Shard by customer_id
-- Even distribution
-- Customer queries hit one shard
-- Can co-locate customer + orders
CREATE TABLE orders (
    order_id BIGINT,
    customer_id BIGINT,
    order_date DATE,
    total DECIMAL(10,2)
) SHARD KEY (customer_id);

-- ❌ BAD: Shard by product_id
-- Popular products = hot shard
-- Can't co-locate with customer data
CREATE TABLE orders (
    order_id BIGINT,
    customer_id BIGINT,
    product_id BIGINT,
    quantity INT
) SHARD KEY (product_id);

-- ✅ GOOD: Compound shard key
-- Better distribution
-- Aligns with query patterns
CREATE TABLE order_items (
    order_id BIGINT,
    customer_id BIGINT,
    product_id BIGINT,
    quantity INT
) SHARD KEY (customer_id, order_id);
```

---

## Best Practices

### Partitioning Best Practices

1. **Partition by Query Pattern**
   - Most queries should include partition key
   - Enable partition pruning

2. **Keep Partitions Balanced**
   - Monitor partition sizes
   - Rebalance if needed

3. **Use Partition for Data Management**
   ```sql
   -- Drop old partitions instead of DELETE
   ALTER TABLE logs DROP PARTITION p_2023_01;
   -- Much faster than DELETE FROM logs WHERE month = '2023-01'
   ```

4. **Index Per Partition**
   ```sql
   -- Local indexes on each partition
   CREATE INDEX idx_orders_customer ON orders(customer_id) LOCAL;
   ```

5. **Archive Old Partitions**
   ```sql
   -- Move old partition to archive storage
   ALTER TABLE orders EXCHANGE PARTITION p_2023 
   WITH TABLE orders_archive_2023;
   ```

### Sharding Best Practices

1. **Start Without Sharding**
   - Shard only when necessary (>1TB, >10K QPS)
   - Try partitioning, read replicas first

2. **Plan for Resharding**
   - Use consistent hashing
   - Design for data mobility

3. **Co-locate Related Data**
   ```python
   # Shard users and orders by user_id
   # Keeps related data together
   def get_shard(table, user_id):
       return hash(user_id) % num_shards
   ```

4. **Cache Shard Routing**
   ```python
   # Cache shard mapping in Redis
   def get_shard_cached(user_id):
       cache_key = f"shard:user:{user_id}"
       shard = redis.get(cache_key)
       if not shard:
           shard = calculate_shard(user_id)
           redis.set(cache_key, shard, ex=3600)
       return shard
   ```

5. **Monitor Shard Health**
   ```python
   # Track metrics per shard
   - Query latency
   - Storage usage
   - Connection count
   - Replication lag
   - Hot keys
   ```

6. **Plan for Failures**
   ```python
   # Each shard should have replicas
   Shard 1: Primary + 2 Replicas
   Shard 2: Primary + 2 Replicas
   Shard 3: Primary + 2 Replicas
   ```

---

## Comparison Table

| Feature | Partitioning | Sharding |
|---------|--------------|----------|
| **Servers** | Single | Multiple |
| **Complexity** | Low | High |
| **Setup Time** | Hours | Weeks/Months |
| **Scale Limit** | Single server capacity | Nearly unlimited |
| **JOINs** | ✅ Easy | ❌ Difficult |
| **Transactions** | ✅ ACID | ⚠️ Complex |
| **Cost** | $ | $$$ |
| **When to Use** | 100GB-1TB | Multi-TB |
| **Transparency** | ✅ Mostly | ❌ App changes |
| **Failover** | ✅ DB handles | ⚠️ Must implement |

---

## Real-World Examples

### Example 1: Time-Series Data (IoT Platform)

**Scenario**: 1 million IoT devices, 1 billion events/day

**Solution**: Range partitioning by date
```sql
CREATE TABLE sensor_data (
    device_id BIGINT,
    timestamp TIMESTAMP,
    temperature DECIMAL(5,2),
    humidity DECIMAL(5,2)
) PARTITION BY RANGE (UNIX_TIMESTAMP(timestamp)) (
    PARTITION p_day1 VALUES LESS THAN (UNIX_TIMESTAMP('2025-11-13')),
    PARTITION p_day2 VALUES LESS THAN (UNIX_TIMESTAMP('2025-11-14')),
    -- Daily partitions
);

-- Automatic partition management (daily job)
-- 1. Create tomorrow's partition
-- 2. Drop partition older than 90 days
```

**Benefits:**
- Fast queries (scan only relevant day)
- Easy data retention (drop old partitions)
- Manageable partition sizes

---

### Example 2: Social Network (Like Twitter)

**Scenario**: 500M users, 500M tweets/day, 10B relationships

**Solution**: Sharding by user_id
```python
# Shard configuration
NUM_SHARDS = 512  # 512 database shards

def get_shard(user_id):
    return hash(user_id) % NUM_SHARDS

# Tables sharded by user_id:
# - users (user profile data)
# - tweets (user's tweets)
# - followers (user's followers)
# - following (users this user follows)

# All data for a user is co-located!
shard = get_shard(user_id)
user_data = shard.query("SELECT * FROM users WHERE user_id = ?", user_id)
tweets = shard.query("SELECT * FROM tweets WHERE user_id = ? ORDER BY created_at DESC LIMIT 20", user_id)
```

---

### Example 3: Multi-Tenant SaaS Application

**Scenario**: 10,000 companies, 1M users, each company's data isolated

**Solution**: Shard by tenant_id
```sql
-- All tables include tenant_id
CREATE TABLE documents (
    document_id BIGINT,
    tenant_id INT,  -- Shard key
    user_id BIGINT,
    title VARCHAR(255),
    content TEXT,
    created_at TIMESTAMP
) SHARD KEY (tenant_id);

-- Small tenants: Multiple tenants per shard
-- Large tenants: Dedicated shard

-- Example routing:
tenant_1 (10 users)    → Shard 1
tenant_2 (50 users)    → Shard 1
tenant_3 (100 users)   → Shard 2
tenant_4 (5000 users)  → Shard 3 (dedicated)
tenant_5 (10000 users) → Shard 4 (dedicated)
```

---

## Key Takeaways

1. 📊 **Partitioning** = Same server, better performance
2. 🌐 **Sharding** = Multiple servers, horizontal scale
3. 🎯 **Choose Right Key**: High cardinality, even distribution
4. ⚡ **Partition Pruning**: Queries must include partition key
5. 🔄 **Start Simple**: Partition first, shard only if necessary
6. 🤝 **Co-locate Data**: Related data on same shard
7. 📈 **Plan for Growth**: Consistent hashing, rebalancing strategy
8. 🛠️ **Application Changes**: Sharding requires app-level routing

**Remember:**
> "Premature optimization is the root of all evil. Don't shard until you absolutely need to. Partitioning + read replicas + caching can take you very far!"

---

## Additional Topics to Explore
- Database security and authorization
- Distributed databases
- Data warehousing and OLAP
- Database tuning and performance
- NoSQL databases
- NewSQL databases
- Cloud databases

---

*Last Updated: November 10, 2025*
