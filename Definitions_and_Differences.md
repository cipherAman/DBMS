# DBMS — All Definitions & Key Differences
## 📘 Comprehensive Exam Reference (Units 1, 2 & 3)

---

# PART A: DEFINITIONS OF ALL KEY TERMS

---

## Unit 1 — Fundamentals, Relational Model & ER Design

### 1. Database
An organized collection of logically related data, designed so that relevant information can be stored, retrieved, and utilized efficiently. A database reflects some aspect of the real world (a "mini-world") and is designed for a specific purpose.

### 2. Database Management System (DBMS)
A collection of interrelated programs and software that enables users to **create, maintain, and control access** to a database. It serves as an intermediary between the end user and the physical database, providing features like data security, concurrency control, recovery, and integrity enforcement.
**Examples:** MySQL, PostgreSQL, Oracle, SQL Server, MongoDB.

### 3. Data Redundancy
The unnecessary duplication of the same piece of data across multiple locations (tables, files). Redundancy wastes storage and leads to data inconsistency when one copy is updated but others are not. Normalization is the standard technique to reduce redundancy.

### 4. Data Inconsistency
A state where multiple copies of the same data do not agree with each other. Typically occurs due to uncontrolled data redundancy in a poorly designed system. For example, if an employee's address is stored in three places and only one is updated, the database is inconsistent.

### 5. Three-Schema Architecture (ANSI-SPARC)
A framework that defines three levels of abstraction to separate the user's view of the database from its physical implementation:
- **External Level (View Level):** Describes the database as seen by individual users or user groups. Each user sees only a subset of the entire database.
- **Conceptual Level (Logical Level):** Describes the entire database structure — all entities, attributes, relationships, and constraints — for the community of users. This is what the DBA designs.
- **Internal Level (Physical Level):** Describes how data is physically stored on storage devices — file organizations, indexes, and data compression techniques.

### 6. Data Independence
The ability to modify the schema at one level without affecting the schema at the next higher level.
- **Logical Data Independence:** Ability to change the conceptual schema (e.g., add a new attribute) without changing external views or application programs. Harder to achieve.
- **Physical Data Independence:** Ability to change the internal schema (e.g., change index structure) without changing the conceptual schema. Easier to achieve.

### 7. Data Definition Language (DDL)
A subset of SQL used to define, modify, and destroy the structure (schema) of database objects. DDL statements include `CREATE`, `ALTER`, `DROP`, and `TRUNCATE`. DDL operations are **auto-committed** — they cannot be rolled back.

### 8. Data Manipulation Language (DML)
A subset of SQL used to access, retrieve, and manipulate data stored in the database. DML statements include `SELECT`, `INSERT`, `UPDATE`, and `DELETE`. DML can be **procedural** (user specifies what and how) or **non-procedural/declarative** (user specifies only what — e.g., SQL).

### 9. Data Control Language (DCL)
A subset of SQL used to control access to data in the database. It deals with rights and permissions. Commands: `GRANT` (give permissions) and `REVOKE` (take back permissions).

### 10. Transaction Control Language (TCL)
A subset of SQL used to manage the changes made by DML statements. It allows grouping of changes into logical transactions. Commands: `COMMIT`, `ROLLBACK`, `SAVEPOINT`.

### 11. Database Administrator (DBA)
The person or team responsible for the overall management of the database system. Key responsibilities include: schema definition, storage structure and access method design, granting of authorization, integrity constraint specification, backup and recovery, and performance monitoring.

### 12. Relation (Table)
In the relational model (proposed by E.F. Codd, 1970), a relation is a two-dimensional table consisting of rows (tuples) and columns (attributes). Each relation has a distinct name, and every row in the relation is unique (enforced by keys).

### 13. Tuple
A single row in a relation (table). Each tuple represents a single record or data instance. For example, in a STUDENT table, one tuple represents one student's complete record.

### 14. Attribute
A named column of a relation that characterizes a property of the entity. For example, in a STUDENT relation, `Name`, `RollNo`, and `Age` are attributes.

### 15. Domain
The set of all permissible/allowed values that an attribute can take. For example, the domain of `Age` might be integers from 0 to 150, and the domain of `Gender` might be `{'M', 'F', 'Other'}`. Domain constraints ensure data validity.

### 16. Degree (Arity)
The number of attributes (columns) in a relation. A relation with 5 columns has a degree of 5. The degree is a property of the schema and does not change with data.

### 17. Cardinality
The number of tuples (rows) in a relation at any given point in time. Cardinality changes frequently as data is inserted, updated, or deleted.

### 18. Schema
The logical design or blueprint of a database/relation. It defines the structure — table names, column names, data types, and constraints. The schema rarely changes once defined.
**Example:** `STUDENT(RollNo INT PK, Name VARCHAR(50), Age INT, Branch VARCHAR(20))`

### 19. Instance
A snapshot of the data in the database at a particular moment in time. The instance changes frequently with every INSERT, UPDATE, or DELETE operation, while the schema remains relatively stable.

### 20. Super Key
Any set of one or more attributes that, taken collectively, can **uniquely identify** a tuple in a relation. A super key may contain "extra" (unnecessary) attributes beyond what is needed for uniqueness. Every relation has at least one super key — the set of all its attributes.

### 21. Candidate Key
A **minimal super key** — a super key from which no attribute can be removed without losing the uniqueness property. A relation can have multiple candidate keys. Candidate keys cannot be NULL.
**Example:** In STUDENT, both `{RollNo}` and `{Email}` might be candidate keys.

### 22. Primary Key
The candidate key chosen by the database designer to be the principal identifier for tuples in the relation. There is **exactly one primary key per table**. It must be **unique** and **NOT NULL**.

### 23. Alternate Key
Any candidate key that is **not** selected as the primary key. These still guarantee uniqueness but are not designated as the main identifier.
**Example:** If `RollNo` is the PK, then `Email` (another candidate key) becomes an alternate key.

### 24. Foreign Key
An attribute (or set of attributes) in one relation that references the primary key of another relation. It establishes a **referential link** between two tables. A foreign key can be NULL (if the relationship is optional) and can have duplicate values.
**Example:** `DeptID` in the STUDENT table referencing `DeptID` in the DEPARTMENT table.

### 25. Composite Key
A key that consists of **two or more attributes** combined to uniquely identify a tuple. Used when no single attribute is sufficient for unique identification.
**Example:** `{StudentID, CourseID}` in an ENROLLMENT table.

### 26. Integrity Constraints
Rules enforced by the DBMS to ensure the accuracy and consistency of data:
- **Domain Constraint:** Attribute values must belong to the defined domain.
- **Entity Integrity Constraint:** The primary key of any relation cannot be NULL.
- **Referential Integrity Constraint:** A foreign key must either match an existing primary key in the referenced table or be NULL.
- **Key Constraint:** No two tuples can have the same primary key value.

### 27. Relational Algebra
A **procedural** query language that uses a set of operators to manipulate relations (tables). It specifies **what** data to retrieve AND **how** to retrieve it, step by step. It forms the theoretical foundation for SQL.
- **Fundamental Operations:** Selection (σ), Projection (π), Union (∪), Set Difference (−), Cartesian Product (×), Rename (ρ).
- **Derived Operations:** Intersection (∩), Join (⋈), Division (÷).

### 28. Selection (σ — Sigma)
A unary operation that selects **rows (tuples)** from a relation satisfying a given predicate (condition). It is a **horizontal filter**.
**Syntax:** $σ_{condition}(R)$
**Example:** $σ_{Salary>50000}(EMPLOYEE)$ — selects employees with salary > 50000.

### 29. Projection (π — Pi)
A unary operation that selects **columns (attributes)** from a relation, automatically removing duplicate rows from the result. It is a **vertical filter**.
**Syntax:** $π_{attributes}(R)$
**Example:** $π_{Name, Salary}(EMPLOYEE)$ — shows only Name and Salary columns.

### 30. Cartesian Product (×)
A binary operation that combines every tuple of relation R with every tuple of relation S. If R has *m* tuples and S has *n* tuples, the result has *m × n* tuples. Generally produces a very large and often meaningless result — it is almost always used with Selection to form a meaningful join.

### 31. Join (⋈)
A combined operation that pairs tuples from two relations based on a related attribute:
- **Natural Join (⋈):** Combines on common attributes, eliminating duplicate columns.
- **Theta Join (⋈θ):** Combines based on any condition θ.
- **Equi-Join:** A theta join where the condition uses only equality (=).

### 32. Relational Calculus
A **non-procedural (declarative)** query language that specifies **what** to retrieve without specifying **how**. It uses mathematical predicate logic.
- **Tuple Relational Calculus (TRC):** Variables range over tuples. Syntax: `{t | COND(t)}`.
- **Domain Relational Calculus (DRC):** Variables range over individual domain values.

### 33. Entity
A distinguishable real-world thing or object that has an independent existence and about which data is stored. An entity can be physical (person, car) or conceptual (course, account).

### 34. Entity Set
A collection of entities of the same type that share the same attributes. Represented as a **rectangle** in ER diagrams.
**Example:** The set of all STUDENTS in a university.

### 35. Attribute Types in ER Model
| Type | Description |
| :--- | :--- |
| **Simple (Atomic)** | Cannot be divided further. E.g., `Age`, `Gender`. |
| **Composite** | Can be divided into sub-parts. E.g., `Name` → (First, Last). |
| **Single-valued** | Holds exactly one value per entity. E.g., `DOB`. |
| **Multi-valued** | Can hold multiple values per entity. E.g., `PhoneNumbers`. |
| **Derived** | Computed from other attributes. E.g., `Age` (from DOB). |
| **Stored** | The base attribute from which derived attributes are calculated. E.g., `DOB`. |
| **Key Attribute** | Uniquely identifies an entity within its entity set. E.g., `StudentID`. |

### 36. Relationship
An association among two or more entities. Represented as a **diamond** in ER diagrams.
- **Degree 1 (Unary):** Entity relates to itself (e.g., Employee manages Employee).
- **Degree 2 (Binary):** Between two entity sets (most common).
- **Degree 3 (Ternary):** Among three entity sets.

### 37. Mapping Cardinality (Cardinality Ratio)
Defines the number of entities to which another entity can be associated through a relationship.
- **One-to-One (1:1):** One entity in A maps to at most one in B, and vice versa. E.g., Person ↔ Passport.
- **One-to-Many (1:N):** One in A maps to many in B. E.g., Department → Employees.
- **Many-to-One (N:1):** Many in A map to one in B.
- **Many-to-Many (M:N):** Many in A map to many in B. E.g., Students ↔ Courses.

### 38. Participation Constraint
Specifies whether all or only some entities participate in a relationship.
- **Total (Existence Dependency):** Every entity MUST participate. Shown with a **double line**.
- **Partial:** Some entities MAY NOT participate. Shown with a **single line**.

### 39. Weak Entity
An entity that **cannot** be uniquely identified by its own attributes alone. It depends on a **strong (owner/identifying) entity** for its identification.
- **Partial Key (Discriminator):** The attribute that partially identifies the weak entity (dashed underline).
- **Identifying Relationship:** The relationship connecting weak and strong entity (double diamond).
- PK of Weak Entity = PK of Owner + Partial Key.

### 40. Specialization
A **top-down** design process of defining sub-groupings (sub-classes) of an entity type based on distinguishing characteristics. Sub-classes inherit all attributes of the parent.
**Example:** PERSON → {EMPLOYEE, STUDENT}. Notation: ISA triangle.

### 41. Generalization
A **bottom-up** design process of combining multiple entity types into a single, higher-level entity type based on their common features.
**Example:** CAR + TRUCK → VEHICLE. It is the reverse of specialization.

### 42. Aggregation (ER Model)
A concept used when a **relationship itself** needs to participate in another relationship. The entire relationship (with its participating entities) is treated as a single higher-level entity.
**Example:** "A Manager monitors the works_on relationship between Employee and Project."

### 43. Disjoint vs. Overlapping Constraint
- **Disjoint (d):** An entity can belong to **at most one** sub-class. E.g., A person is either Employee OR Student.
- **Overlapping (o):** An entity can belong to **multiple** sub-classes simultaneously. E.g., A person can be BOTH Employee AND Student.

### 44. Total vs. Partial Specialization
- **Total Specialization:** Every entity in the super-class **must** belong to at least one sub-class.
- **Partial Specialization:** Some entities in the super-class **may not** belong to any sub-class.

---

## Unit 2 — Normalization, FD Theory & SQL

### 45. Normalization
The systematic process of organizing data in a relational database to reduce redundancy and eliminate undesirable anomalies (insertion, deletion, update) by decomposing relations based on functional dependencies.

### 46. Data Anomalies
Problems that arise due to redundancy in poorly designed relations:
- **Insertion Anomaly:** Cannot insert new data without the existence of other unrelated data. E.g., cannot add a new course unless a student enrolls.
- **Deletion Anomaly:** Deleting data causes unintended loss of related data. E.g., deleting the last student in "DBMS" also loses the course info.
- **Update (Modification) Anomaly:** Updating data in one row but failing to update all copies leads to inconsistency.

### 47. Functional Dependency (FD)
A constraint between two sets of attributes: $X → Y$ means that for every valid instance of the relation, if two tuples agree on the values of attributes $X$, they must also agree on $Y$. $X$ is called the **determinant** and $Y$ the **dependent**.
- **Trivial FD:** $X → Y$ where $Y ⊆ X$. Always holds. E.g., `{A, B} → A`.
- **Non-trivial FD:** $X → Y$ where $Y ⊄ X$. E.g., `StudentID → Name`.
- **Completely Non-trivial FD:** $X → Y$ where $X ∩ Y = ∅$.

### 48. First Normal Form (1NF)
A relation is in 1NF if and only if all attribute values are **atomic** (indivisible) — there are no repeating groups, no arrays, no sets as attribute values. Every cell contains exactly one value.

### 49. Second Normal Form (2NF)
A relation is in 2NF if:
1. It is in 1NF, AND
2. Every non-prime (non-key) attribute is **fully functionally dependent** on the **entire** primary key — there are no **partial dependencies**.

**Partial Dependency:** A non-prime attribute depends on only a proper subset of a composite primary key. 2NF is only relevant for tables with composite primary keys.

### 50. Third Normal Form (3NF)
A relation is in 3NF if:
1. It is in 2NF, AND
2. No non-prime attribute is **transitively dependent** on the primary key.

**Transitive Dependency:** $A → B$ and $B → C$ (where B is non-prime), implying $A → C$ indirectly.

**Formal Definition:** For every non-trivial FD $X → A$: either $X$ is a superkey, OR $A$ is a prime attribute.

### 51. Boyce-Codd Normal Form (BCNF)
A relation is in BCNF if for every non-trivial FD $X → Y$, $X$ **must be a superkey**. BCNF is stricter than 3NF — it does not allow the relaxation for prime attributes. Every BCNF relation is in 3NF, but not every 3NF relation is in BCNF.

### 52. Fourth Normal Form (4NF)
A relation is in 4NF if:
1. It is in BCNF, AND
2. For every non-trivial **multi-valued dependency** $X ↠ Y$, $X$ is a superkey.

### 53. Multi-Valued Dependency (MVD)
$X ↠ Y$ means: for a given value of $X$, there is a well-defined set of values for $Y$ that is **independent** of the values of the other attributes ($R - X - Y$).
**Example:** `EmpID ↠ Skill` and `EmpID ↠ Language` — skills and languages of an employee are independent of each other.

### 54. Armstrong's Axioms
A set of **sound and complete** inference rules for deriving all functional dependencies implied by a given set F:
1. **Reflexivity:** If $Y ⊆ X$, then $X → Y$.
2. **Augmentation:** If $X → Y$, then $XZ → YZ$.
3. **Transitivity:** If $X → Y$ and $Y → Z$, then $X → Z$.

**Derived Rules:**
- **Union:** If $X → Y$ and $X → Z$, then $X → YZ$.
- **Decomposition:** If $X → YZ$, then $X → Y$ and $X → Z$.
- **Pseudo-Transitivity:** If $X → Y$ and $WY → Z$, then $WX → Z$.

### 55. Attribute Closure (X⁺)
The set of **all attributes** that can be functionally determined by a set of attributes $X$ under a set of FDs F. It is computed iteratively — start with $X⁺ = X$, then expand by checking each FD. Used to determine whether X is a candidate key (if $X⁺$ = all attributes).

### 56. Canonical Cover (Minimal Cover)
A minimal equivalent set of functional dependencies $F_c$ such that:
- No FD has an extraneous attribute (on either side).
- Each left side is unique (FDs with same left side are combined using union).
- $F_c$ is equivalent to the original set F (they have the same closure).

### 57. Lossless-Join Decomposition
A decomposition of relation R into R1 and R2 is **lossless** if re-joining R1 and R2 (via natural join) produces exactly the original relation R — no extra (spurious) tuples are generated. A decomposition into R1 and R2 is lossless if: $R1 ∩ R2 → R1$ or $R1 ∩ R2 → R2$.

### 58. Dependency Preservation
A decomposition preserves dependencies if **all original FDs** can be checked/enforced using only the decomposed relations, without needing to perform a join. This is desirable for efficient constraint enforcement.

### 59. Denormalization
The intentional introduction of controlled redundancy into a normalized database to improve **read performance**. Used commonly in data warehouses and OLAP systems where complex joins would be too slow. It is a conscious trade-off between redundancy and performance.

### 60. Aggregate Functions (SQL)
Functions that perform a calculation on a set of values and return a single result:
- `COUNT(*)` — Number of rows.
- `SUM(col)` — Total of a numeric column.
- `AVG(col)` — Average value.
- `MAX(col)` — Maximum value.
- `MIN(col)` — Minimum value.
Used with `GROUP BY` and filtered with `HAVING`.

### 61. SQL Joins
Operations that combine rows from two or more tables based on a related column:
- **INNER JOIN:** Only matching rows from both tables.
- **LEFT (OUTER) JOIN:** All rows from left + matching from right (NULLs for non-matches).
- **RIGHT (OUTER) JOIN:** All rows from right + matching from left.
- **FULL (OUTER) JOIN:** All rows from both (NULLs where no match).
- **CROSS JOIN:** Cartesian product — every row paired with every row.
- **SELF JOIN:** A table joined with itself.

### 62. Subquery (Nested Query)
A query placed inside another SQL query:
- **Uncorrelated Subquery:** The inner query runs **once**, independently of the outer query, and its result is used by the outer query.
- **Correlated Subquery:** The inner query runs **once per row** of the outer query, referencing columns from the outer query.

### 63. View
A **virtual table** defined by a stored SQL SELECT query. It does not store data physically — it is computed on-the-fly whenever accessed. Used for simplifying complex queries, enforcing security, and presenting customized data.

### 64. Trigger
A stored block of SQL statements that is **automatically executed** (triggered) in response to a specified event (INSERT, UPDATE, DELETE) on a table. Triggers can fire BEFORE or AFTER the event and are used to enforce complex business rules.

### 65. Stored Procedure
A precompiled set of SQL statements stored in the database server that can be called by name, optionally with parameters. Used for encapsulating business logic, improving performance (avoids repeated parsing), and ensuring consistent data operations.

### 66. Window Functions
SQL functions that perform calculations **across a set of rows** related to the current row, without collapsing the result into a single row (unlike aggregate functions):
- `RANK()` — Assigns rank; skips ranks on ties (1, 1, 3).
- `DENSE_RANK()` — Assigns rank; does NOT skip (1, 1, 2).
- `ROW_NUMBER()` — Unique sequential number for each row (1, 2, 3).

### 67. Referential Actions
Actions taken by the DBMS when a referenced primary key value is deleted or updated:
- `CASCADE` — Automatically propagate the change to child rows.
- `SET NULL` — Set the foreign key in child rows to NULL.
- `SET DEFAULT` — Set the foreign key in child rows to their default value.
- `RESTRICT` / `NO ACTION` — Prevent the operation if child rows exist.

---

## Unit 3 — Transactions, Concurrency Control & Modern Databases

### 68. Transaction
A **logical unit of work** that consists of one or more database operations (reads and writes) which must be executed as a single, indivisible unit. A transaction either completes entirely (COMMIT) or is fully undone (ROLLBACK/ABORT).

### 69. ACID Properties
The four fundamental properties that guarantee reliable transaction processing:
- **Atomicity:** All-or-nothing — either all operations of a transaction complete or none do.
- **Consistency:** A transaction brings the database from one valid/consistent state to another.
- **Isolation:** Concurrent transactions do not interfere with each other; each executes as if it were alone.
- **Durability:** Once committed, a transaction's effects are permanent and survive system failures.

### 70. Transaction States
| State | Meaning |
| :--- | :--- |
| **Active** | Transaction is currently executing operations. |
| **Partially Committed** | Final statement executed, but changes not yet written to disk. |
| **Committed** | Changes are permanent and durable. Transaction successfully completed. |
| **Failed** | An error occurred; normal execution cannot continue. |
| **Aborted** | Transaction has been rolled back; DB restored to prior state. Options: Restart or Kill. |

### 71. Schedule
The chronological ordering of the instructions (read/write operations) from one or more concurrent transactions.
- **Serial Schedule:** Transactions execute one after another with zero interleaving. Always correct but slow.
- **Concurrent (Interleaved) Schedule:** Instructions from different transactions are interleaved. Faster but potentially incorrect.

### 72. Conflict Serializability
A schedule is **conflict serializable** if it can be transformed into a serial schedule by swapping adjacent non-conflicting instructions. Two instructions conflict if: (a) they belong to different transactions, (b) they access the same data item, and (c) at least one is a Write. **Tested using a Precedence Graph — if acyclic, the schedule is conflict serializable.**

### 73. View Serializability
A schedule S is view serializable if it is view equivalent to some serial schedule. View equivalence requires: (1) same initial reads, (2) same updated reads (who wrote the value being read), and (3) same final writes. Every conflict serializable schedule is view serializable, but NOT vice versa.

### 74. Recoverable Schedule
A schedule where, for every pair of transactions $T_i$ and $T_j$: if $T_j$ reads data written by $T_i$, then $T_i$ must commit **before** $T_j$ commits. This prevents the situation where $T_j$ commits based on data from an aborted $T_i$.

### 75. Cascadeless Schedule
A schedule where every transaction only reads **committed** data. This prevents **cascading rollbacks** — a chain reaction where aborting one transaction forces rollback of all transactions that read its uncommitted data.

### 76. Strict Schedule
A schedule where a transaction can both read AND write a data item X only after the transaction that last wrote X has committed or aborted. Strictness implies cascadelessness, which implies recoverability.

### 77. Shared Lock (S-lock)
A lock that allows a transaction to **read** a data item but not modify it. Multiple transactions can hold shared locks on the same item simultaneously — shared locks are compatible with each other.

### 78. Exclusive Lock (X-lock)
A lock that allows a transaction to both **read and write** a data item. Only one transaction can hold an exclusive lock on an item at a time — exclusive locks are incompatible with all other locks.

### 79. Two-Phase Locking Protocol (2PL)
A concurrency control protocol that divides a transaction's locking behavior into two phases:
1. **Growing Phase:** Acquire locks; cannot release any.
2. **Shrinking Phase:** Release locks; cannot acquire any new ones.

2PL **guarantees conflict serializability**. The point where the last lock is acquired is the **lock point**.

**Variants:**
- **Basic 2PL:** Follows growing/shrinking. Ensures conflict serializability but not cascadelessness.
- **Strict 2PL:** Holds all X-locks until commit/abort. Prevents cascading rollbacks.
- **Rigorous 2PL:** Holds ALL locks (S and X) until commit/abort.

### 80. Deadlock
A situation where two or more transactions are each waiting for the other to release a lock, creating a circular dependency where none can proceed.
**Detection:** Using a Wait-For Graph — if it contains a cycle, a deadlock exists.

### 81. Wait-Die Scheme
A deadlock prevention scheme: the **older** transaction waits for the younger one. The **younger** transaction is aborted (dies) if it requests a lock held by the older one.

### 82. Wound-Wait Scheme
A deadlock prevention scheme: the **older** transaction forces the younger one to abort (wounds it). The **younger** transaction waits for the older one.

### 83. Write-Ahead Logging (WAL)
A recovery protocol that requires: before any modification is written to the database on disk, the corresponding **log record** must first be written to **stable storage**. This ensures that the system can always recover to a consistent state after a crash.

### 84. Buffer Manager
A DBMS component responsible for managing the transfer of data blocks between disk (secondary storage) and main memory (buffer pool). It decides which blocks to cache in memory and when to flush (write back) modified blocks to disk.

### 85. Tree Protocol (Graph-Based Protocol)
An alternative to lock-based protocols when data access order is known (data items organized as a tree):
1. First lock can be on any data item.
2. Subsequent locks only if parent is already locked.
3. Items can be unlocked at any time.
4. Once unlocked, an item cannot be re-locked by the same transaction.
**Advantage:** Deadlock-free. **Disadvantage:** May lock items unnecessarily early.

### 86. CAP Theorem
In a distributed system, it is impossible to simultaneously guarantee all three:
- **Consistency (C):** Every read returns the most recent write.
- **Availability (A):** Every request gets a response (even if not the latest data).
- **Partition Tolerance (P):** The system works despite network failures.

At most **two of three** can be achieved. In practice, P is mandatory for distributed systems, so the real choice is between C and A.

### 87. Eventual Consistency
A consistency model used by AP systems where replicas are allowed to temporarily diverge, but all replicas will **eventually** converge to the same value when updates stop. Used by Cassandra, DynamoDB, and CouchDB.

### 88. Sharding
A horizontal partitioning strategy where data is distributed across multiple servers (shards). Each shard holds a subset of the total data. Used for scalability in large-scale databases like MongoDB and Cassandra.

### 89. Replication
The process of maintaining copies of data across multiple servers. Purposes: high availability (if one server fails, others serve requests), improved read performance (distribute reads), and disaster recovery.

---

# PART B: KEY DIFFERENCES (Exam-Relevant Comparisons)

---

## Difference 1: DBMS vs. File System

| Feature | File System | DBMS |
| :--- | :--- | :--- |
| **Data Redundancy** | High — same data in multiple files | Low — normalization reduces redundancy |
| **Data Inconsistency** | High — updates may miss copies | Low — single source of truth |
| **Data Isolation** | Data scattered in different formats | Centralized, uniform access |
| **Concurrent Access** | Not supported or very limited | Full concurrency control (locks, MVCC) |
| **Security** | Weak — OS-level only | Strong — role-based access (GRANT/REVOKE) |
| **Crash Recovery** | No automatic recovery mechanism | Built-in recovery (WAL, checkpoints, logs) |
| **Data Integrity** | No constraint enforcement | Enforced constraints (PK, FK, CHECK, NOT NULL) |
| **Atomicity** | Not supported | Guaranteed via transactions (COMMIT/ROLLBACK) |
| **Query Language** | No standard query language | SQL — powerful, standardized query language |
| **Cost** | Low initial cost | Higher cost (software, maintenance, expertise) |

---

## Difference 2: Schema vs. Instance

| Aspect | Schema | Instance |
| :--- | :--- | :--- |
| **Definition** | The overall design/structure of the database | The actual data at a given point in time |
| **Analogy** | Blueprint of a building | The actual building at a given moment |
| **Frequency of Change** | Rarely changes | Changes with every INSERT/UPDATE/DELETE |
| **Example** | `STUDENT(RollNo, Name, Age)` | `{(1, "Alice", 20), (2, "Bob", 22)}` |
| **Also Known As** | Intension | Extension |

---

## Difference 3: Logical Data Independence vs. Physical Data Independence

| Aspect | Logical Data Independence | Physical Data Independence |
| :--- | :--- | :--- |
| **Definition** | Ability to change conceptual schema without affecting external views | Ability to change internal schema without affecting conceptual schema |
| **Between Levels** | Conceptual ↔ External | Internal ↔ Conceptual |
| **Example** | Adding a new column doesn't break user views | Changing B-Tree to Hash index doesn't affect tables |
| **Difficulty** | **Harder** to achieve | **Easier** to achieve |
| **Why Harder?** | Applications depend heavily on logical structure | Applications rarely depend on storage details |

---

## Difference 4: Super Key vs. Candidate Key vs. Primary Key

| Aspect | Super Key | Candidate Key | Primary Key |
| :--- | :--- | :--- | :--- |
| **Definition** | Any set of attributes that uniquely identifies tuples | Minimal super key (no redundant attributes) | The chosen candidate key |
| **Minimality** | Not necessarily minimal | Minimal | Minimal |
| **Number per Table** | Many possible | One or more | Exactly one |
| **NULL Allowed** | Depends | No | No |
| **Redundant Attributes** | May have extra attributes | No extra attributes | No extra attributes |
| **Example** | `{RollNo}`, `{RollNo, Name}` | `{RollNo}`, `{Email}` | `{RollNo}` (if chosen) |

---

## Difference 5: Primary Key vs. Foreign Key

| Aspect | Primary Key | Foreign Key |
| :--- | :--- | :--- |
| **Purpose** | Uniquely identifies each row in own table | Creates a referential link to another table |
| **NULL** | Never NULL | Can be NULL (if relationship is optional) |
| **Uniqueness** | Must be unique | Need not be unique (can have duplicates) |
| **Count per Table** | Exactly one | Can have multiple |
| **Table** | Defined in own table | References PK of another table |

---

## Difference 6: Entity Integrity vs. Referential Integrity

| Aspect | Entity Integrity | Referential Integrity |
| :--- | :--- | :--- |
| **Applies To** | Primary Key | Foreign Key |
| **Rule** | PK cannot be NULL | FK must match an existing PK or be NULL |
| **Purpose** | Ensures every entity is uniquely identifiable | Ensures relationships between tables are valid |
| **Example** | `StudentID` can never be NULL | `DeptID` in STUDENT must exist in DEPARTMENT |

---

## Difference 7: Procedural DML vs. Non-Procedural (Declarative) DML

| Aspect | Procedural DML | Non-Procedural (Declarative) DML |
| :--- | :--- | :--- |
| **User specifies** | WHAT data is needed AND HOW to get it | Only WHAT data is needed |
| **Control** | User controls the retrieval strategy | DBMS optimizes the retrieval strategy |
| **Example** | Relational Algebra | SQL, Relational Calculus |
| **Complexity** | Harder for users | Easier for users |
| **Optimization** | By the programmer | By the DBMS query optimizer |

---

## Difference 8: Selection (σ) vs. Projection (π)

| Aspect | Selection (σ) | Projection (π) |
| :--- | :--- | :--- |
| **Filters** | **Rows** (horizontal filter) | **Columns** (vertical filter) |
| **Based On** | A condition/predicate | List of desired attributes |
| **Duplicates** | Does not remove duplicates | Removes duplicate rows from result |
| **Cardinality** | Cardinality ≤ original | Cardinality ≤ original |
| **Degree** | Same as original | ≤ original (only selected attributes) |
| **Example** | $σ_{Age>20}(STUDENT)$ | $π_{Name, Age}(STUDENT)$ |

---

## Difference 9: Relational Algebra vs. Relational Calculus

| Aspect | Relational Algebra | Relational Calculus |
| :--- | :--- | :--- |
| **Type** | Procedural | Non-Procedural (Declarative) |
| **Specifies** | What + How (sequence of operations) | Only What (desired result) |
| **Foundation** | Set theory + operations | Predicate logic |
| **Types** | One standard form | TRC (Tuple) and DRC (Domain) |
| **Used In** | DBMS internal query processing | Theoretical specification |
| **Equivalence** | They are equivalent in expressive power (Codd's Theorem) | Same |

---

## Difference 10: Strong Entity vs. Weak Entity

| Aspect | Strong Entity | Weak Entity |
| :--- | :--- | :--- |
| **Own Key** | Has its own primary key | Does NOT have a sufficient primary key |
| **Dependence** | Independent existence | Depends on a strong (owner) entity |
| **PK Formation** | Own key attribute | Owner's PK + Partial Key (Discriminator) |
| **ER Notation** | Single Rectangle | **Double Rectangle** |
| **Relationship** | Regular relationship | Identifying relationship (**Double Diamond**) |
| **Participation** | Can be partial | Always total participation with owner |
| **Example** | BUILDING | ROOM (depends on BUILDING) |

---

## Difference 11: Total Participation vs. Partial Participation

| Aspect | Total Participation | Partial Participation |
| :--- | :--- | :--- |
| **Definition** | Every entity MUST participate in the relationship | Some entities MAY NOT participate |
| **Also Called** | Existence Dependency | — |
| **ER Notation** | **Double Line** | Single Line |
| **Example** | Every EMPLOYEE must work in a DEPARTMENT | Not every EMPLOYEE manages a DEPARTMENT |
| **Minimum Cardinality** | ≥ 1 | 0 (can be zero) |

---

## Difference 12: Specialization vs. Generalization

| Aspect | Specialization | Generalization |
| :--- | :--- | :--- |
| **Direction** | **Top-Down** | **Bottom-Up** |
| **Process** | Create sub-classes from a super-class | Combine entity types into a super-class |
| **Based On** | Distinguishing characteristics | Common features |
| **Example** | PERSON → {EMPLOYEE, STUDENT} | CAR + TRUCK → VEHICLE |
| **Notation** | ISA triangle (from parent to children) | ISA triangle (from children to parent) |
| **Attribute Inheritance** | Sub-classes inherit parent attributes | Super-class gets common attributes |
| **Relationship** | They are conceptual inverses of each other | Same |

---

## Difference 13: Aggregation vs. Association (UML)

| Aspect | Association | Aggregation | Composition |
| :--- | :--- | :--- | :--- |
| **Type** | General relationship | "Has-a" (weak) | "Has-a" (strong) |
| **Part Existence** | Independent | Part CAN exist without whole | Part CANNOT exist without whole |
| **Lifetime** | No dependency | Independent lifetimes | Dependent lifetimes |
| **Example** | Student enrolls in Course | Department has Employees | Building has Rooms |
| **UML Symbol** | Plain line | Open diamond | Filled diamond |

---

## Difference 14: 1NF vs. 2NF vs. 3NF vs. BCNF

| Normal Form | Prerequisite | Key Requirement | Eliminates |
| :--- | :--- | :--- | :--- |
| **1NF** | — | All attribute values must be atomic | Multi-valued/composite attribute values |
| **2NF** | Must be in 1NF | No partial dependency on composite PK | Partial dependencies |
| **3NF** | Must be in 2NF | No transitive dependency | Transitive dependencies |
| **BCNF** | Must be in 3NF | Every determinant must be a superkey | All FD-based anomalies |

---

## Difference 15: 3NF vs. BCNF

| Aspect | 3NF | BCNF |
| :--- | :--- | :--- |
| **Condition** | For $X → A$: X is a superkey OR A is a prime attribute | For $X → Y$: X **must** be a superkey (no exceptions) |
| **Strictness** | Less strict | **More strict** |
| **Relaxation** | Allows non-superkey determinants if dependent is prime | No relaxation — determinant must always be a superkey |
| **Dependency Preservation** | Decomposition **always** preserves FDs | May **not** preserve all FDs |
| **Lossless Join** | Always lossless | Always lossless |
| **Relationship** | Every BCNF is in 3NF | Not every 3NF is in BCNF |
| **Preferred When** | Dependency preservation is critical | Eliminating all FD anomalies is critical |

---

## Difference 16: Lossless Join vs. Dependency Preservation

| Aspect | Lossless Join | Dependency Preservation |
| :--- | :--- | :--- |
| **Definition** | Joining decomposed tables yields exactly the original data | All original FDs can be enforced without joining |
| **Importance** | **Mandatory** — must always be ensured | **Desirable** — preferred but not always achievable |
| **BCNF Decomposition** | ✅ Always guaranteed | ❌ May NOT be guaranteed |
| **3NF Decomposition** | ✅ Always guaranteed | ✅ Always guaranteed |
| **Test** | $R1 ∩ R2 → R1$ or $R1 ∩ R2 → R2$ | Check if closure of projected FDs = original closure |

---

## Difference 17: DELETE vs. TRUNCATE vs. DROP

| Aspect | DELETE | TRUNCATE | DROP |
| :--- | :--- | :--- | :--- |
| **Type** | DML | DDL | DDL |
| **What it does** | Removes specific rows | Removes ALL rows (resets table) | Removes entire table (structure + data) |
| **WHERE clause** | ✅ Supported | ❌ Not supported | ❌ Not applicable |
| **Rollback** | ✅ Yes (can be rolled back) | ❌ No (auto-committed) | ❌ No (auto-committed) |
| **Triggers fired** | ✅ Yes (row-level triggers) | ❌ No | ❌ No |
| **Speed** | Slower (logs each row) | Fast (minimal logging) | Fast |
| **Table exists after** | ✅ Yes (with remaining rows) | ✅ Yes (empty table) | ❌ No (table is gone) |
| **Storage released** | Row space may not be freed | Resets storage | Fully released |

---

## Difference 18: INNER JOIN vs. OUTER JOIN

| Aspect | INNER JOIN | LEFT OUTER JOIN | RIGHT OUTER JOIN | FULL OUTER JOIN |
| :--- | :--- | :--- | :--- | :--- |
| **Returns** | Only matching rows | All LEFT + matching RIGHT | All RIGHT + matching LEFT | All rows from BOTH |
| **Non-matching rows** | Excluded | RIGHT side → NULL | LEFT side → NULL | Both sides → NULL where no match |
| **Result size** | ≤ min(R, S) | ≥ |R| | ≥ |S| | ≥ max(R, S) |
| **Use case** | Standard matching | Preserve all records from main table | Preserve all records from referenced table | Complete picture of both tables |

---

## Difference 19: Correlated vs. Uncorrelated Subquery

| Aspect | Uncorrelated Subquery | Correlated Subquery |
| :--- | :--- | :--- |
| **Independence** | Runs independently of outer query | References columns from outer query |
| **Execution** | Executes **once** | Executes **once per row** of outer query |
| **Performance** | Generally faster | Generally slower |
| **Example** | `WHERE DeptID = (SELECT DeptID FROM ...)` | `WHERE Age > (SELECT AVG(Age) FROM ... WHERE S2.DeptID = S.DeptID)` |
| **Also Called** | Non-correlated / Independent subquery | Dependent subquery |

---

## Difference 20: View vs. Table

| Aspect | Table (Base Relation) | View (Virtual Relation) |
| :--- | :--- | :--- |
| **Data Storage** | Physically stored on disk | NOT stored — computed from base tables on query |
| **Creation** | `CREATE TABLE` | `CREATE VIEW ... AS SELECT ...` |
| **Modification** | Directly modifiable (INSERT/UPDATE/DELETE) | Limited modifications (simple views only) |
| **Persistence** | Data persists | Only definition persists; data is derived |
| **Use Case** | Core data storage | Simplifying queries, security, abstraction |
| **Performance** | Direct access | May be slower (needs to execute underlying query) |

---

## Difference 21: RANK() vs. DENSE_RANK() vs. ROW_NUMBER()

| Aspect | RANK() | DENSE_RANK() | ROW_NUMBER() |
| :--- | :--- | :--- | :--- |
| **Skips ranks after ties** | ✅ Yes | ❌ No | N/A (no ties) |
| **Consecutive** | Not always (gaps after ties) | Always consecutive | Always consecutive |
| **Duplicates allowed** | ✅ Yes (tied rows get same rank) | ✅ Yes (tied rows get same rank) | ❌ No (each row is unique) |
| **Example (3 vals: 90, 90, 80)** | 1, 1, **3** | 1, 1, **2** | 1, 2, 3 |

---

## Difference 22: Trigger vs. Stored Procedure

| Aspect | Trigger | Stored Procedure |
| :--- | :--- | :--- |
| **Invocation** | Automatically fired on event (INSERT/UPDATE/DELETE) | Explicitly called by user/application (`CALL`) |
| **Purpose** | Enforce rules, maintain audit trails | Encapsulate reusable business logic |
| **Parameters** | Cannot accept parameters | Can accept IN/OUT parameters |
| **Return Value** | Does not return a value | Can return values or result sets |
| **Control** | Cannot be directly called | Full control over when to execute |

---

## Difference 23: GRANT vs. REVOKE

| Aspect | GRANT | REVOKE |
| :--- | :--- | :--- |
| **Purpose** | Gives permissions to a user/role | Removes permissions from a user/role |
| **Type** | DCL | DCL |
| **Syntax** | `GRANT SELECT ON table TO user` | `REVOKE SELECT ON table FROM user` |
| **Effect** | Adds access rights | Takes away access rights |

---

## Difference 24: Serial Schedule vs. Concurrent Schedule

| Aspect | Serial Schedule | Concurrent Schedule |
| :--- | :--- | :--- |
| **Interleaving** | None — transactions run one at a time | Instructions from different transactions interleaved |
| **Correctness** | Always correct | May or may not be correct (must test serializability) |
| **Performance** | Slow (no parallelism) | Fast (utilizes CPU/IO parallelism) |
| **Practical Use** | Not practical for real systems | Used in all real DBMS with concurrency control |
| **Number of Schedules** | n! for n transactions | Very large (exponential possibilities) |

---

## Difference 25: Conflict Serializability vs. View Serializability

| Aspect | Conflict Serializability | View Serializability |
| :--- | :--- | :--- |
| **Definition** | Schedule is conflict equivalent to a serial schedule | Schedule is view equivalent to a serial schedule |
| **Test** | Precedence Graph — check for cycles | Check 3 conditions (initial read, updated read, final write) |
| **Testing Complexity** | Polynomial time (efficient) | NP-Complete (computationally hard) |
| **Relationship** | CS ⊂ VS (every CS is VS) | VS ⊃ CS (VS is a larger set) |
| **Blind Writes** | Cannot handle blind writes | Can handle blind writes |
| **Practical Use** | Standard approach in real DBMS | Mostly theoretical |

---

## Difference 26: Recoverable vs. Cascadeless vs. Strict Schedule

| Aspect | Recoverable | Cascadeless | Strict |
| :--- | :--- | :--- | :--- |
| **Rule** | If Tj reads Ti's data → Ti commits before Tj | Tj reads X only after Ti commits | Tj reads/writes X only after Ti commits |
| **Prevents** | Irrecoverable schedules | Cascading rollbacks | Both cascading rollbacks + simpler recovery |
| **Hierarchy** | Strict ⊂ Cascadeless ⊂ Recoverable ⊂ All Schedules | — | — |
| **Strength** | Weakest of the three | Middle | Strongest |

---

## Difference 27: Shared Lock vs. Exclusive Lock

| Aspect | Shared Lock (S-lock) | Exclusive Lock (X-lock) |
| :--- | :--- | :--- |
| **Permission** | Read only | Read AND Write |
| **Compatibility with S-lock** | ✅ Compatible (multiple readers allowed) | ❌ Not compatible |
| **Compatibility with X-lock** | ❌ Not compatible | ❌ Not compatible |
| **Concurrency** | High (multiple holders) | Low (single holder) |
| **When Used** | When a transaction only needs to read | When a transaction needs to modify data |

---

## Difference 28: Basic 2PL vs. Strict 2PL vs. Rigorous 2PL

| Aspect | Basic 2PL | Strict 2PL | Rigorous 2PL |
| :--- | :--- | :--- | :--- |
| **Lock Release** | After shrinking phase begins | X-locks held until commit/abort | ALL locks held until commit/abort |
| **Conflict Serializable** | ✅ Yes | ✅ Yes | ✅ Yes |
| **Cascadeless** | ❌ No | ✅ Yes | ✅ Yes |
| **Deadlock-Free** | ❌ No | ❌ No | ❌ No |
| **Practicality** | Rarely used alone | Most commonly used in practice | Simplest to implement |

---

## Difference 29: Wait-Die vs. Wound-Wait

| Aspect | Wait-Die | Wound-Wait |
| :--- | :--- | :--- |
| **Based On** | Non-preemptive — older waits, younger dies | Preemptive — older wounds (kills) younger |
| **Older requests lock held by Younger** | Older **waits** patiently | Older **aborts (wounds)** younger |
| **Younger requests lock held by Older** | Younger **is aborted (dies)** | Younger **waits** patiently |
| **Who is aggressive?** | Younger (but it dies) | Older (it wounds younger) |
| **Rollback tendency** | Younger transactions are rolled back more | Younger transactions are rolled back more |
| **Memory Trick** | "Old waits, young dies" | "Old wounds, young waits" |

---

## Difference 30: Deadlock Prevention vs. Deadlock Detection

| Aspect | Deadlock Prevention | Deadlock Detection |
| :--- | :--- | :--- |
| **Approach** | Proactive — prevent deadlocks from occurring | Reactive — allow deadlocks, then find and fix |
| **Mechanism** | Rules (Wait-Die, Wound-Wait, Timeouts) | Wait-For Graph (check for cycles periodically) |
| **Overhead** | May abort transactions unnecessarily | Graph maintenance + periodic cycle checking |
| **When Used** | When deadlocks are frequent | When deadlocks are rare |
| **Recovery** | Built into the prevention scheme | Requires victim selection + rollback |

---

## Difference 31: Precedence Graph vs. Wait-For Graph

| Aspect | Precedence Graph | Wait-For Graph |
| :--- | :--- | :--- |
| **Purpose** | Test Conflict Serializability | Detect Deadlocks |
| **Nodes** | Transactions | Transactions |
| **Edges** | Ti → Tj if Ti has a conflicting operation before Tj | Ti → Tj if Ti is waiting for Tj to release a lock |
| **Cycle Meaning** | NOT conflict serializable | Deadlock exists |
| **No Cycle Meaning** | Conflict serializable (topological sort = serial order) | No deadlock |

---

## Difference 32: SQL (RDBMS) vs. NoSQL

| Aspect | SQL / RDBMS | NoSQL |
| :--- | :--- | :--- |
| **Data Model** | Tables with rows and columns (structured) | Documents, Key-Value, Column-Family, Graph |
| **Schema** | Fixed, predefined schema (schema-on-write) | Dynamic, flexible schema (schema-on-read) |
| **Scalability** | Vertical (scale up — bigger server) | Horizontal (scale out — more servers) |
| **ACID** | Full ACID compliance | Often BASE (Basically Available, Soft state, Eventual consistency) |
| **Query Language** | SQL (standardized) | Varies (MongoDB query, CQL, etc.) |
| **Joins** | Supported natively (complex joins) | Limited or no join support |
| **Best For** | Structured data, complex queries, transactions | Unstructured/semi-structured data, high throughput, scalability |
| **Examples** | MySQL, PostgreSQL, Oracle | MongoDB, Cassandra, Redis, DynamoDB |

---

## Difference 33: MongoDB vs. Cassandra vs. Redis

| Aspect | MongoDB | Cassandra | Redis |
| :--- | :--- | :--- | :--- |
| **Type** | Document Store | Wide-Column Store | Key-Value Store |
| **Data Format** | BSON (JSON-like) | Column Families | Key-Value pairs |
| **Storage** | Disk-based | Disk-based | **In-Memory** (RAM) |
| **CAP** | CP | AP | AP |
| **Schema** | Flexible (schema-less) | Flexible (dynamic columns) | Schema-less |
| **Best For** | Content management, rapid prototyping | Time-series, write-heavy workloads | Caching, sessions, real-time analytics |
| **Consistency** | Strong (configurable) | Tunable (eventual to strong) | Eventual |
| **Scalability** | Sharding | Distributed (masterless) | Clustering |
| **Query Language** | MongoDB Query Language | CQL (SQL-like) | Commands (GET, SET, etc.) |

---

## Difference 34: CAP Trade-offs — CA vs. CP vs. AP

| Trade-off | Sacrifices | Examples | Behavior During Partition |
| :--- | :--- | :--- | :--- |
| **CA** | Partition Tolerance | MySQL, PostgreSQL (single-node) | System stops working during partition |
| **CP** | Availability | MongoDB, HBase | System may refuse requests to maintain consistency |
| **AP** | Consistency | Cassandra, DynamoDB, CouchDB, Redis | System serves requests but may return stale data |

---

## Difference 35: ER Diagram vs. UML Class Diagram

| Aspect | ER Diagram | UML Class Diagram |
| :--- | :--- | :--- |
| **Focus** | Data and relationships only | Data (attributes) + Behavior (methods) |
| **Origin** | Database design (Chen, 1976) | Software engineering (OOP modeling) |
| **Entities** | Rectangles | Class boxes (Name / Attributes / Methods) |
| **Relationships** | Diamonds | Lines with multiplicity labels |
| **Inheritance** | ISA triangle | Open arrow to parent class |
| **Scope** | Database design only | Full system modeling (classes, objects, behaviors) |
| **Key Difference** | Data-centric | Object-oriented |

---

## Difference 36: Chen's Notation vs. Crow's Foot Notation

| Aspect | Chen's Notation | Crow's Foot Notation |
| :--- | :--- | :--- |
| **Origin** | Academic / Textbooks (Peter Chen, 1976) | Industry tools (ERwin, Lucidchart, etc.) |
| **Entities** | Rectangles | Rectangles |
| **Attributes** | Ovals connected to entities | Listed inside entity boxes |
| **Relationships** | Diamonds | Lines between entities |
| **Cardinality** | Numbers on lines (1, N, M) | Symbols at line ends: ‖ (one), ‖< (many) |
| **Readability** | More verbose / visual | Compact / space-efficient |
| **Use** | Teaching, exams, textbooks | Real-world database design tools |

---

## Difference 37: HAVING vs. WHERE

| Aspect | WHERE | HAVING |
| :--- | :--- | :--- |
| **Filters** | Individual rows | Groups (after GROUP BY) |
| **Used with** | Any SELECT query | Only with GROUP BY |
| **Aggregate Functions** | ❌ Cannot use | ✅ Can use (COUNT, SUM, AVG, etc.) |
| **Execution Order** | Before GROUP BY | After GROUP BY |
| **Example** | `WHERE Age > 20` | `HAVING COUNT(*) > 5` |

---

## Difference 38: Volatile vs. Non-Volatile vs. Stable Storage

| Aspect | Volatile Storage | Non-Volatile Storage | Stable Storage |
| :--- | :--- | :--- | :--- |
| **Data on Crash** | **Lost** | Survives | Theoretically **never lost** |
| **Speed** | Very Fast | Moderate | Slow |
| **Example** | RAM, Cache | HDD, SSD | RAID, Mirrored Disks, Tape Backups |
| **Used For** | Buffer pool, temp data | Permanent storage | Logs, recovery data |
| **Cost** | Expensive per GB | Moderate | Very expensive |

---

## Difference 39: COMMIT vs. ROLLBACK

| Aspect | COMMIT | ROLLBACK |
| :--- | :--- | :--- |
| **Purpose** | Makes all changes permanent | Undoes all changes since last COMMIT |
| **Type** | TCL | TCL |
| **Effect on Transaction** | Ends transaction successfully | Ends transaction by reverting all modifications |
| **Durability** | Changes survive crashes | Changes are discarded |
| **When Used** | When all operations succeed | When an error occurs or intentional undo needed |

---

## Difference 40: Normalization vs. Denormalization

| Aspect | Normalization | Denormalization |
| :--- | :--- | :--- |
| **Process** | Decomposing tables to reduce redundancy | Combining tables to introduce controlled redundancy |
| **Goal** | Eliminate anomalies, ensure data integrity | Improve read/query performance |
| **Redundancy** | ↓ Reduced | ↑ Increased (intentionally) |
| **Anomalies** | Eliminated | May reintroduce anomalies (controlled trade-off) |
| **Write Performance** | Better (smaller tables, fewer anomalies) | Worse (must update multiple copies) |
| **Read Performance** | Worse (more joins needed) | Better (fewer joins needed) |
| **Used In** | OLTP (transactional) systems | OLAP, Data Warehouses, Reporting systems |

---

> [!TIP]
> **Exam Strategy:** When asked to "Differentiate between X and Y" or "Compare X and Y," draw a comparison table with 5–7 relevant aspects. Start with **Definition**, then distinguish on **Purpose**, **Characteristics**, **Example**, and **When to Use**. This structured approach guarantees full marks.

---

*(End of Definitions & Differences File)*
