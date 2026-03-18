# DBMS Exam Preparation: Unit 3
# Transactions, Concurrency Control & Modern Database Case Studies

---

## 1. Transaction Concepts

### 1.1 What is a Transaction?
A **Transaction** is a logical unit of work that accesses and possibly updates various data items in the database. It is the basic unit of program execution in a DBMS.

**Example:** A bank transfer of ₹500 from Account A to Account B:
```
T1:
    Read(A)           -- Read balance of A
    A = A - 500       -- Deduct 500
    Write(A)          -- Write updated balance of A
    Read(B)           -- Read balance of B
    B = B + 500       -- Add 500
    Write(B)          -- Write updated balance of B
```

If the system crashes after `Write(A)` but before `Write(B)`, the database is **inconsistent** — ₹500 has vanished. This is why we need ACID properties.

### 1.2 A Simple Transaction Model
A transaction can end in one of two ways:
- **Commit:** All changes are made permanent.
- **Abort (Rollback):** All changes are undone, and the database is restored to its state before the transaction started.

### 1.3 ACID Properties (Exam Essential — Always Asked)

![ACID Properties](./images/dbms_acid_properties_1773847014783.png)

| Property | Description | Ensured By |
| :--- | :--- | :--- |
| **Atomicity** | A transaction is "all or nothing." Either all operations execute, or none do. | Transaction Manager, Recovery System |
| **Consistency** | A transaction transforms the database from one consistent state to another. All integrity constraints are satisfied. | Application logic + DBMS constraints |
| **Isolation** | Concurrent transactions execute as if they were running alone (serially). Intermediate results of one transaction are invisible to others. | Concurrency Control system |
| **Durability** | Once a transaction commits, its changes are permanent and survive any system failures (power loss, crash). | Recovery System (Write-Ahead Logging) |

> [!IMPORTANT]
> **Exam Question:** "Explain the ACID properties of a transaction with a suitable example."
> Use the Bank Transfer example above and explain how each property applies:
> - **Atomicity:** Both debit and credit must happen, or neither.
> - **Consistency:** Total money (A + B) must remain the same before and after.
> - **Isolation:** If another transaction reads A or B mid-transfer, it should see a consistent state.
> - **Durability:** After commit, even if the server crashes, the transfer is permanent.

### 1.4 Storage Structure
Understanding storage is key to understanding recovery:

| Storage Type | Speed | Volatility | Example |
| :--- | :--- | :--- | :--- |
| **Volatile Storage** | Very Fast | Data lost on crash/power failure | Main Memory (RAM), Cache |
| **Non-volatile Storage** | Moderate | Data survives crashes | Hard Disks (HDD), SSDs |
| **Stable Storage** | Slow | Data theoretically never lost | Replicated disks, RAID, Tape backups |

**Buffer Management:** Data moves between Disk ↔ Buffer (RAM) ↔ CPU. The DBMS buffer manager handles this.
- **Input(X):** Transfer block containing X from disk to buffer.
- **Output(X):** Transfer block containing X from buffer to disk.

### 1.5 Transaction Atomicity and Durability
- **Atomicity** is guaranteed by the **Recovery System**. If a transaction aborts, a **rollback** undoes all its effects using log records.
- **Durability** is guaranteed by **Write-Ahead Logging (WAL):** Before any database modification is written to disk, the corresponding log record must be written to stable storage first.

### 1.6 Transaction States

```
        ┌──────────┐
        │  Active   │
        └────┬─────┘
             │ (executing)
    ┌────────┴────────┐
    │                 │
    ▼                 ▼
┌────────────┐  ┌─────────┐
│ Partially  │  │ Failed  │
│ Committed  │  └────┬────┘
└────┬───────┘       │
     │               ▼
     ▼          ┌─────────┐
┌──────────┐   │ Aborted  │
│ Committed│   └──────────┘
└──────────┘
```

| State | Description |
| :--- | :--- |
| **Active** | Transaction is executing its operations. |
| **Partially Committed** | Final statement executed, but changes not yet made durable (not yet flushed to disk). |
| **Committed** | Changes are permanent. Transaction is successfully completed. |
| **Failed** | Normal execution can no longer proceed (error, constraint violation, deadlock). |
| **Aborted** | Transaction has been rolled back. DB restored to prior state. Two options after abort: **Restart** or **Kill** the transaction. |

### 1.7 Transaction Isolation and Serializability

#### Schedules
A **Schedule** is the chronological order in which instructions of concurrent transactions are executed.

**Serial Schedule:** Transactions execute one after another, with no interleaving.
- **Always correct** but **very slow** (no concurrency).

**Concurrent Schedule:** Instructions of different transactions are interleaved.
- **Fast** but may lead to **inconsistencies** if not managed.

#### Conflict Serializability

Two instructions **conflict** if:
1. They belong to **different** transactions.
2. They access the **same** data item.
3. At least one of them is a **Write** operation.

**Conflict Equivalent:** Two schedules are conflict equivalent if one can be transformed into the other by swapping **non-conflicting** instructions.

**Conflict Serializable:** A schedule is conflict serializable if it is conflict equivalent to some serial schedule.

**How to Test — Precedence Graph (Serialization Graph):**
1. Create a node for each transaction.
2. Draw an edge $T_i \rightarrow T_j$ if:
   - $T_i$ executes `Read/Write(X)` before $T_j$ executes `Write/Read(X)` (on the same data item), AND they conflict.
3. **If the graph has NO CYCLE → the schedule is Conflict Serializable.**
4. **If the graph has a CYCLE → the schedule is NOT Conflict Serializable.**

> [!TIP]
> **Exam Tip:** For exam questions asking "Is this schedule conflict serializable?", ALWAYS draw the Precedence Graph. If acyclic, do a topological sort to find the equivalent serial order.

#### View Serializability
A schedule S is **View Serializable** if it is view equivalent to some serial schedule. Two schedules are **View Equivalent** if:
1. Same **initial read:** If $T_i$ reads the initial value of X in S, it must also read the initial value of X in S'.
2. Same **updated read:** If $T_i$ reads a value of X written by $T_j$ in S, the same must hold in S'.
3. Same **final write:** If $T_i$ performs the final write on X in S, it must also do so in S'.

> **Every Conflict Serializable schedule is View Serializable, but NOT vice versa.**

### 1.8 Recoverable Schedules

A schedule is **Recoverable** if, for every pair of transactions $T_i$ and $T_j$:
- If $T_j$ reads a data item written by $T_i$, then $T_i$ **must commit before** $T_j$ commits.

**Why?** If $T_j$ commits but then $T_i$ aborts, $T_j$ has committed based on invalid data — this is an **irrecoverable** situation and MUST be avoided.

### 1.9 Cascadeless Schedules

A **Cascading Rollback** occurs when the failure of one transaction causes a series of other transactions to also roll back (because they read data written by the failed transaction).

A **Cascadeless Schedule** ensures that every transaction **only reads committed data**. This prevents cascading rollbacks.

> [!NOTE]
> **Schedule Hierarchy (Exam Essential)**
> $$\text{Serial} \subset \text{Conflict Serializable} \subset \text{View Serializable}$$
> $$\text{Serial} \subset \text{Cascadeless} \subset \text{Recoverable} \subset \text{All Schedules}$$
>
> | Property | Recoverable | Cascadeless | Strict |
> | :--- | :--- | :--- | :--- |
> | **Rule** | Tj reads from Ti → Ti commits before Tj | Tj reads X only after Ti commits | Tj reads/writes X only after Ti commits |
> | **Prevents** | Irrecoverable schedules | Cascading rollbacks | Both cascading rollbacks + allows simpler recovery |

---

## 2. Concurrency Control

### 2.1 Why Concurrency Control?
Without it, concurrent transactions may cause:
1. **Lost Update:** Two transactions update the same item; one update is overwritten.
2. **Dirty Read:** Reading uncommitted data from another transaction that may abort.
3. **Unrepeatable Read:** Same read gives different results within a transaction.
4. **Phantom Read:** New rows appear between two identical queries.

### 2.2 Lock-Based Protocols

#### Types of Locks

| Lock Type | Symbol | Permissions | Compatibility |
| :--- | :--- | :--- | :--- |
| **Shared Lock (S-lock)** | `Lock-S(X)` | Read only | Compatible with other S-locks |
| **Exclusive Lock (X-lock)** | `Lock-X(X)` | Read AND Write | Not compatible with any lock |

**Lock Compatibility Matrix:**

|  | S-lock requested | X-lock requested |
| :--- | :---: | :---: |
| **S-lock held** | ✅ Granted | ❌ Wait |
| **X-lock held** | ❌ Wait | ❌ Wait |

#### Granting of Locks
When a transaction requests a lock on a data item:
- If the item is **unlocked**, the lock is granted.
- If the item is **locked by another transaction**:
  - If the request is compatible (S on S), it is granted.
  - Otherwise, the requesting transaction **waits** in a queue.

#### The Two-Phase Locking Protocol (2PL)

The most important lock-based protocol. Guarantees **conflict serializability**.

**Two Phases:**
1. **Growing Phase:** Transaction may **acquire** locks but cannot **release** any lock.
2. **Shrinking Phase:** Transaction may **release** locks but cannot **acquire** any new lock.

The point where the transaction has acquired its last lock is called the **Lock Point**.

**Variants of 2PL:**

| Variant | Rule | Advantage |
| :--- | :--- | :--- |
| **Basic 2PL** | Follows growing/shrinking phases. | Ensures conflict serializability. |
| **Strict 2PL** | Holds ALL **exclusive (X)** locks until commit/abort. | Prevents cascading rollbacks. Most commonly used. |
| **Rigorous 2PL** | Holds ALL locks (S and X) until commit/abort. | Simplest to implement. Transactions can be serialized by commit order. |

> [!IMPORTANT]
> **Exam Question:** "What is the Two-Phase Locking Protocol? How does it ensure serializability?"
> - A transaction FIRST acquires all needed locks (Growing), THEN releases them (Shrinking).
> - It ensures conflict serializability because the lock point defines the serial order.
> - BUT basic 2PL does NOT prevent deadlocks or cascading rollbacks (Strict 2PL does).

#### Implementation of Locking
- **Lock Manager:** A separate module that manages a **Lock Table** (hash table indexed by data item name).
- Each entry in the lock table stores: data item name, lock type held, list of transactions holding the lock, and a queue of waiting requests.

### 2.3 Graph-Based Protocols

An alternative to lock-based protocols when we know the order of data access.

**Tree Protocol (Most Common Graph-Based Protocol):**
- Assumes a partial ordering on data items (organized as a tree/DAG).
- **Rules:**
  1. The first lock by a transaction can be on ANY data item.
  2. Subsequent locks can only be placed if the transaction holds a lock on the **parent** of the item.
  3. Data items may be unlocked at any time.
  4. Once a data item is unlocked, it **cannot be re-locked** by the same transaction.

**Advantages:** Ensures conflict serializability AND is **deadlock-free** (no need for deadlock detection).
**Disadvantage:** May lock items unnecessarily early, reducing concurrency.

---

## 3. Deadlock Handling

### 3.1 What is a Deadlock?
A deadlock occurs when two or more transactions are **waiting for each other** to release locks, creating a cycle of dependencies where none can proceed.

**Example:**
- $T_1$ holds `Lock-X(A)`, requests `Lock-X(B)`.
- $T_2$ holds `Lock-X(B)`, requests `Lock-X(A)`.
- Neither can proceed → **Deadlock!**

### 3.2 Deadlock Prevention

Prevent deadlocks by imposing restrictions on how transactions request locks.

| Scheme | Rule | When Older Requests Lock Held by Younger | When Younger Requests Lock Held by Older |
| :--- | :--- | :--- | :--- |
| **Wait-Die** | Older waits, younger dies | $T_i$ (older) **waits** for $T_j$ (younger) | $T_i$ (younger) is **aborted (dies)** |
| **Wound-Wait** | Older wounds, younger waits | $T_i$ (older) **wounds (aborts)** $T_j$ (younger) | $T_i$ (younger) **waits** for $T_j$ (older) |

> [!TIP]
> **Memory Trick:**
> - **Wait-Die:** The OLDER transaction is polite (waits). The YOUNGER one dies.
> - **Wound-Wait:** The OLDER transaction is aggressive (wounds/kills the younger one). The YOUNGER one waits politely.

**Other Prevention Methods:**
- **Lock Timeout:** If a transaction waits for a lock longer than a threshold, it is aborted.
- **No Waiting:** If a lock cannot be granted immediately, abort the requesting transaction.

### 3.3 Deadlock Detection and Recovery

#### Detection — Wait-For Graph
A **Wait-For Graph** tracks which transactions are waiting for which:
- **Nodes:** Transactions.
- **Edge $T_i \rightarrow T_j$:** $T_i$ is waiting for $T_j$ to release a lock.
- **A cycle in the Wait-For Graph = Deadlock.**

**Example:**
```
T1 → T2 → T3 → T1   (CYCLE → Deadlock detected!)
```

The system periodically checks for cycles.

#### Recovery from Deadlock
1. **Select a Victim:** Choose a transaction to abort (the "victim"). Factors for selection:
   - How long the transaction has been running.
   - How many data items it has used.
   - How many more items are needed to complete.
   - How many transactions will be involved in a rollback.
2. **Rollback:** The victim is rolled back (either totally or partially to break the deadlock).
3. **Starvation Prevention:** Ensure the same transaction is not always chosen as the victim (use a counter — abort it only a limited number of times).

---

## 4. Case Study: Types of Modern Databases

### 4.1 The CAP Theorem (Exam Essential for NoSQL)
In a distributed database system, you can guarantee **at most two** of the following three properties simultaneously:

| Property | Description |
| :--- | :--- |
| **Consistency (C)** | Every read receives the most recent write or an error. All nodes see the same data at the same time. |
| **Availability (A)** | Every request (read/write) receives a non-error response, even if some nodes are down. |
| **Partition Tolerance (P)** | The system continues to function even when network partitions (communication failures between nodes) occur. |

**Trade-offs:**
- **CA (No Partition Tolerance):** Traditional RDBMS (MySQL, PostgreSQL) — Works on a single server. If partition occurs, system stops.
- **CP (No Availability):** MongoDB, HBase — During a partition, may become unavailable to maintain consistency.
- **AP (No Consistency):** Cassandra, CouchDB, DynamoDB — During a partition, serves requests but may return stale data. Uses **Eventual Consistency**.

### 4.2 Detailed Database Comparison

| Database | Type | Data Model | Best For | CAP |
| :--- | :--- | :--- | :--- | :--- |
| **MongoDB** | Document Store | JSON-like documents (BSON) | Flexible schemas, rapid prototyping, content management | CP |
| **Hadoop/HBase** | Column-Family | Column-oriented on HDFS | Big Data analytics, batch processing, log analysis | CP |
| **Redis** | Key-Value Store | Key-value pairs (in-memory) | Caching, session management, real-time analytics, message queues | AP |
| **IBM Cloudant** | Document Store | JSON documents | Cloud-native apps, mobile backend, global distribution | AP |
| **DynamoDB** | Key-Value + Document | Key-value & document | Serverless backends, IoT, gaming leaderboards | AP |
| **Cassandra** | Wide-Column Store | Column families | Time-series data, write-heavy workloads, high availability across data centers | AP |
| **CouchDB** | Document Store | JSON documents | Offline-first apps, multi-master replication, syncing data | AP |

### 4.3 MongoDB — Key Features
- **Schema-less:** No fixed schema. Documents in a collection can have different fields.
- **BSON format:** Binary JSON for efficient storage and traversal.
- **Rich Query Language:** Supports ad-hoc queries, indexing, and aggregation pipelines.
- **Sharding:** Horizontal scaling by distributing data across multiple servers.
- **Replication:** Replica sets for high availability (automatic failover).

### 4.4 Hadoop / HBase — Key Features
- **Hadoop:** A framework for distributed storage (HDFS) and processing (MapReduce).
- **HBase:** A NoSQL database built on top of HDFS. Column-oriented storage.
- **Best for:** Batch processing of massive datasets (petabytes). Not ideal for real-time queries.

### 4.5 Redis — Key Features
- **In-Memory:** All data resides in RAM → extremely fast (sub-millisecond latency).
- **Data Structures:** Supports strings, lists, sets, sorted sets, hashes, and streams.
- **Persistence Options:** Snapshots (RDB) or Append-Only File (AOF).
- **Use Cases:** Caching, message queuing (Pub/Sub), session storage, real-time leaderboards.

### 4.6 Cassandra — Key Features
- **Distributed:** Data is distributed across multiple nodes with no single point of failure.
- **Tunable Consistency:** Can choose between strong and eventual consistency per query.
- **CQL (Cassandra Query Language):** SQL-like syntax.
- **Write-Optimized:** Uses a Log-Structured Merge (LSM) tree for fast writes.

### 4.7 CouchDB — Key Features
- **Master-Master Replication:** Multiple copies of the database can accept writes independently.
- **Conflict Resolution:** Uses deterministic conflict resolution for syncing.
- **Offline-First:** Designed for apps that need to work offline and sync when back online (mobile apps).
- **RESTful API:** All interactions are via HTTP (GET, POST, PUT, DELETE).

---

## 5. Tips for Choosing the Right Database

| Scenario | Recommended DB | Why |
| :--- | :--- | :--- |
| Banking / Financial transactions | **PostgreSQL / MySQL** | Need strong ACID compliance and complex joins. |
| E-commerce product catalog | **MongoDB** | Flexible schema for varying product attributes. |
| Real-time caching / Sessions | **Redis** | In-memory speed is critical. |
| IoT sensor data / Time-series | **Cassandra** | Write-heavy, distributed, time-ordered data. |
| Big Data analytics / Log processing | **Hadoop + HBase** | Designed for petabyte-scale batch processing. |
| Offline-capable mobile apps | **CouchDB** | Master-master replication + offline sync. |
| Serverless / Cloud-native apps | **DynamoDB / Cloudant** | Fully managed, auto-scaling, pay-per-use. |
| Social media / Content management | **MongoDB** | Flexible, nested documents for user-generated content. |

> [!TIP]
> **Exam Tip on Database Selection:**
> The question "Which database would you choose for X?" requires you to justify your choice based on:
> 1. **Data Model** (Structured? Semi-structured? Unstructured?)
> 2. **Scale** (Single server? Global distribution?)
> 3. **Consistency needs** (Strong ACID? Eventual consistency is OK?)
> 4. **Read/Write patterns** (Read-heavy? Write-heavy? Both?)
> 5. **Availability requirements** (Can tolerate downtime? Zero-downtime needed?)

---

## 📝 Unit 3 — Quick Revision Checklist

- [ ] Transaction concept + Bank Transfer example
- [ ] ACID properties (definition + example for each)
- [ ] Storage Types: Volatile, Non-volatile, Stable
- [ ] Transaction States (Active → Committed / Aborted diagram)
- [ ] Serial vs Concurrent Schedules
- [ ] Conflict Serializability (Precedence Graph method)
- [ ] View Serializability (3 conditions)
- [ ] Recoverable vs Cascadeless vs Strict Schedules (comparison table)
- [ ] Lock types (Shared vs Exclusive) + Compatibility Matrix
- [ ] Two-Phase Locking (2PL): Basic, Strict, Rigorous
- [ ] Graph-Based Protocol (Tree Protocol rules)
- [ ] Deadlock: Prevention (Wait-Die vs Wound-Wait) + Detection (Wait-For Graph)
- [ ] CAP Theorem (with trade-offs: CA, CP, AP)
- [ ] ALL 7 databases: MongoDB, HBase, Redis, Cloudant, DynamoDB, Cassandra, CouchDB
- [ ] Tips for choosing the right database (scenarios + justifications)

---
*(End of Unit 3)*
