# DBMS Previous Year Questions (PYQ) — 2022, 2023, 2024
# Complete Solutions with Detailed Explanations

---
---

# 📘 2024 PAPER

---

## Q1. Objective Questions (MCQs)

**(i) Which type of data can be stored in the database?**
- (a) Image oriented data
- (b) Data in the form of audio or video
- (c) Text, files containing data
- ✅ **(d) All of these**

> **Explanation:** Modern databases (especially RDBMS and NoSQL) can store all types of data — structured text, images (BLOB), audio, video, and files.

---

**(ii) In SQL the command 'Insert' is:**
- ✅ **(a) Data Manipulation Language command**
- (b) Data Query Language command
- (c) Data Definition Language command
- (d) Data Control Language command

> **Explanation:** `INSERT` adds data (rows) into a table. It manipulates data, not the schema. Hence, it is a DML command. DML = `INSERT`, `UPDATE`, `DELETE`, `SELECT`.

---

**(iii) What is information about data called?**
- (a) Hyper data
- ✅ **(b) Meta data**
- (c) Tera data
- (d) Relations

> **Explanation:** Metadata is "data about data." It describes the structure, type, constraints, and relationships of data in the database (e.g., table names, column types, primary keys).

---

**(iv) Transaction processing is associated with everything below except:**
- ✅ **(a) Producing detail summary or exception reports**
- (b) Confirming an action or triggering a response
- (c) Recording a business activity
- (d) Maintaining a data

> **Explanation:** Producing reports is a function of a **reporting/analytics system**, not transaction processing. Transaction processing deals with recording, confirming, and maintaining business activities (OLTP).

---

**(v) The uniqueness of each row in a database table is ensured by:**
- ✅ **(a) Primary Key**
- (b) Super key
- (c) Foreign key
- (d) Candidate key

> **Explanation:** While both Super Keys and Candidate Keys provide uniqueness, the **Primary Key** is the specific key chosen and enforced by the DBMS to guarantee the uniqueness of each row. It also enforces NOT NULL.

---

**(vi) Identify the characteristics of transactions:**
- (a) Atomicity
- (b) Durability
- (c) Isolation
- ✅ **(d) All of the mentioned**

> **Explanation:** Transactions follow the ACID properties — Atomicity, Consistency, Isolation, and Durability. All the listed options are characteristics.

---

**(vii) Which of the following is a correct syntax to select all columns from a table named "Employee"?**
- ✅ **(a) SELECT * FROM Employee**
- (b) SELECT all FROM Employee
- (c) SELECT Employee
- (d) GET * FROM Employee

> **Explanation:** The asterisk `*` is a wildcard meaning "all columns." The correct SQL syntax is `SELECT * FROM table_name;`.

---
---

## Q2. Subjective Questions — 2024

### Q2(a): What are the basic objectives of a Database?

**Answer:**

The basic objectives of a database system are:

1. **Data Availability:** Ensure that the data is readily available to authorized users whenever required.

2. **Data Integrity:** Maintain accuracy and consistency of data throughout its lifecycle. The DBMS enforces integrity constraints (Domain, Entity, Referential, Key constraints).

3. **Data Security:** Protect data from unauthorized access, modification, or destruction. Implemented through authentication, authorization (`GRANT`/`REVOKE`), and encryption.

4. **Data Independence:** Ensure that changes to the storage structure (physical) or logical structure (conceptual) do not require changes to application programs. This includes:
   - *Physical Data Independence:* Changing storage media or indexing without affecting the logical schema.
   - *Logical Data Independence:* Adding/removing columns without breaking existing applications.

5. **Reduced Data Redundancy:** Minimize the unnecessary duplication of data by organizing it into well-designed normalized tables.

6. **Concurrent Access:** Allow multiple users to access and modify data simultaneously without conflicts, using concurrency control mechanisms (locking, 2PL).

7. **Crash Recovery:** Provide mechanisms to restore the database to a consistent state after hardware or software failures, using transaction logs and checkpoints.

8. **Data Sharing:** Enable different applications and users to share the same data from a centralized source.

---

### Q2(b): What are the advantages of DBMS over conventional file system?

**Answer:**

| Feature | File System | DBMS |
| :--- | :--- | :--- |
| **Data Redundancy** | High — same data stored in multiple files | Controlled — normalization minimizes duplication |
| **Data Inconsistency** | High — updating one file may miss others | Low — centralized data ensures consistency |
| **Data Isolation** | Data scattered across files in different formats | Centralized; uniform query language (SQL) |
| **Concurrent Access** | Difficult; no built-in mechanisms | Built-in concurrency control (locks, 2PL) |
| **Data Security** | Only OS-level file permissions | Role-based access control (`GRANT`, `REVOKE`) |
| **Integrity Constraints** | Must be coded in every application | Enforced by DBMS (PK, FK, CHECK, NOT NULL) |
| **Atomicity Problems** | No guarantee; partial updates possible | Transactions ensure all-or-nothing (ACID) |
| **Crash Recovery** | No automatic recovery; data may be lost | Built-in recovery (WAL, checkpoints, logs) |
| **Data Abstraction** | None — applications deal with raw files | Three-schema architecture provides abstraction |
| **Backup** | Manual | Automated backup and restore |

---

### Q3(a): Explain the Database Architecture with its various levels.

**Answer:**

The **Three-Schema Architecture (ANSI-SPARC)** divides the database into three levels to separate user applications from the physical database:

**1. External Level (View Level):**
- The highest level of abstraction.
- Describes the part of the database that is relevant to a particular user group.
- Different users can have different views of the same database.
- *Example:* A student sees only their enrollment and grades. A professor sees all students' grades for their courses.

**2. Conceptual Level (Logical Level):**
- Describes the structure of the **entire** database for a community of users.
- Defines **what** data is stored, the relationships among data, constraints, and security policies.
- Hides details of physical storage.
- *Example:* The complete schema — `STUDENT(SID, Name, Age)`, `COURSE(CID, CName)`, `ENROLLMENT(SID, CID, Grade)`.

**3. Internal Level (Physical Level):**
- The lowest level of abstraction.
- Describes **how** data is physically stored — file organization, indexing (B-Trees, Hash), data compression, and encryption.
- *Example:* Student data stored using clustered B-Tree index on SID, in 4KB data blocks.

**Mappings:**
- **External/Conceptual Mapping:** Translates user views to the conceptual schema. Provides *Logical Data Independence*.
- **Conceptual/Internal Mapping:** Translates the conceptual schema to the internal schema. Provides *Physical Data Independence*.

---

### Q3(b): What is the difference between 2NF, 3NF and BCNF? Explain with an example.

**Answer:**

| Normal Form | Condition | Eliminates |
| :--- | :--- | :--- |
| **2NF** | 1NF + No partial dependencies | Partial dependency on composite PK |
| **3NF** | 2NF + No transitive dependencies | Transitive dependencies |
| **BCNF** | Every determinant is a superkey | ALL FD-based anomalies |

**Worked Example:**

**Original Table (1NF):** `STUDENT_COURSE(SID, CourseID, SName, CourseName, Instructor, InstructorOffice)`
- PK = `{SID, CourseID}`
- FDs: `SID → SName`, `CourseID → CourseName, Instructor`, `Instructor → InstructorOffice`

**Step 1: Convert to 2NF (Remove Partial Dependencies):**
- `SName` depends only on `SID` (partial dependency).
- `CourseName, Instructor` depend only on `CourseID` (partial dependency).
- **Decompose:**
  - `STUDENT(SID, SName)`
  - `COURSE(CourseID, CourseName, Instructor, InstructorOffice)`
  - `ENROLLMENT(SID, CourseID)` ← No partial dependencies now.

**Step 2: Convert to 3NF (Remove Transitive Dependencies):**
- In `COURSE`: `CourseID → Instructor` and `Instructor → InstructorOffice`. This is a transitive dependency.
- **Decompose:**
  - `COURSE_INFO(CourseID, CourseName, Instructor)`
  - `INSTRUCTOR(Instructor, InstructorOffice)`

**Step 3: Check BCNF:**
- In `COURSE_INFO`: `CourseID → CourseName, Instructor`. CourseID is a superkey ✅.
- In `INSTRUCTOR`: `Instructor → InstructorOffice`. Instructor is a superkey ✅.
- All tables are now in BCNF.

---

### Q4(a): What is Decomposition in DBMS? Explain types.

**Answer:**

**Decomposition** is the process of breaking a relation (table) into two or more smaller relations to eliminate redundancy and anomalies while preserving data.

**Types of Decomposition:**

**1. Lossless-Join Decomposition (Lossless Decomposition):**
- When we decompose R into R1 and R2, joining them back (`R1 ⋈ R2`) gives **exactly** the original table R — no extra (spurious) tuples.
- **Condition:** $R1 \cap R2 \rightarrow R1$ OR $R1 \cap R2 \rightarrow R2$ (the common attributes must be a superkey of at least one sub-relation).
- **This property is MANDATORY** — a decomposition that is not lossless is useless.

**2. Lossy Decomposition:**
- Joining the decomposed tables produces **extra/spurious tuples** that were not in the original table.
- This must be **avoided**.

**3. Dependency-Preserving Decomposition:**
- All functional dependencies of the original relation can be enforced by checking constraints on the individual decomposed tables, **without needing to join** them.
- **This property is DESIRABLE but not always achievable** (especially with BCNF decomposition).

---

### Q4(b): Explain about attributes to relationships in ER Model.

**Answer:**

In the ER Model, **relationships can also have attributes** — these are called **Descriptive Attributes** or **Relationship Attributes**. They describe properties of the association, not of the individual entities.

**When to use Relationship Attributes:**
- When an attribute depends on the combination of entities, not on any single entity alone.

**Example:**
- Entities: `STUDENT` and `COURSE`
- Relationship: `ENROLLS_IN`
- Attribute on relationship: `Grade`, `EnrollmentDate`
  - `Grade` does not belong to STUDENT alone or COURSE alone — it belongs to the specific combination of a student enrolled in a course.

**Types of Attributes (Review):**

| Type | Description | Notation |
| :--- | :--- | :--- |
| Simple | Atomic, indivisible | Oval |
| Composite | Can be divided | Oval with sub-ovals |
| Single-valued | One value per entity | Oval |
| Multi-valued | Multiple values | Double Oval |
| Derived | Computed from others | Dashed Oval |
| Key Attribute | Uniquely identifies entity | Underlined Oval |

---

### Q5(a): Explain about data model, schema and instance.

**Answer:**

**1. Data Model:**
A data model is a collection of concepts, tools, and rules that describe:
- The **structure** of the database (how data is organized).
- The **operations** allowed on the data.
- The **constraints** the data must satisfy.

**Types of Data Models:**

| Data Model | Description | Example |
| :--- | :--- | :--- |
| **Hierarchical** | Data organized as a tree (parent-child). | IBM IMS |
| **Network** | Data organized as a graph (many-to-many). | CODASYL |
| **Relational** | Data organized as tables (relations). | MySQL, PostgreSQL |
| **Object-Oriented** | Data modeled as objects with attributes and methods. | ObjectDB |
| **ER Model** | Conceptual model using Entities and Relationships. | Used in design phase |

**2. Schema:**
The **logical structure** or design of the database. It defines tables, columns, data types, constraints, and relationships. It is like a "blueprint" and **rarely changes**.
- *Example:* `STUDENT(SID INT PK, Name VARCHAR(50), Age INT)`

**3. Instance:**
The **actual data** stored in the database at a particular moment in time. It is like a "snapshot" and **changes frequently** as data is inserted, updated, or deleted.
- *Example:* `{(1, 'Alice', 20), (2, 'Bob', 22)}` — this instance may look different tomorrow.

---

### Q5(b): Explain types of keys with example.

**Answer:**

Consider the table: `STUDENT(RollNo, Name, Email, Phone, DeptID)`

| Key Type | Definition | Example |
| :--- | :--- | :--- |
| **Super Key** | Any set of attributes that uniquely identifies a tuple. Can have extra attributes. | `{RollNo}`, `{RollNo, Name}`, `{Email}`, `{RollNo, Email}` |
| **Candidate Key** | A minimal super key — removing any attribute would lose uniqueness. | `{RollNo}`, `{Email}` |
| **Primary Key** | The candidate key chosen by the designer. One per table. Cannot be NULL. | `{RollNo}` (chosen as PK) |
| **Alternate Key** | Candidate keys NOT chosen as the primary key. | `{Email}` |
| **Foreign Key** | An attribute that references the PK of another table. Maintains referential integrity. | `DeptID` → references `DEPARTMENT(DeptID)` |
| **Composite Key** | A key made of two or more attributes. | `{StudentID, CourseID}` in ENROLLMENT |
| **Unique Key** | Similar to PK but allows one NULL value. Ensures uniqueness. | `{Email}` with UNIQUE constraint |

---

### Q6(a): Explain the properties of Transaction. Also explain the states of Transaction.

**Answer:**

**ACID Properties:**

1. **Atomicity ("All or Nothing"):**
   - A transaction is treated as an indivisible unit. Either ALL its operations are executed successfully, or NONE are (rollback).
   - *Example:* In a bank transfer, both debit and credit must happen, or neither.

2. **Consistency:**
   - A transaction transforms the database from one consistent state to another. All integrity constraints remain satisfied.
   - *Example:* Total money in the bank (Account A + Account B) must remain the same before and after the transfer.

3. **Isolation:**
   - Changes made by one transaction are not visible to other concurrent transactions until the first transaction commits.
   - *Example:* While transferring money, another transaction reading Account A should not see the partially debited amount.

4. **Durability:**
   - Once a transaction commits, its changes are permanent and survive any subsequent system failures.
   - *Example:* After the bank transfer commits, even if the server crashes, the transfer is permanent.

**Transaction States:**

| State | Description |
| :--- | :--- |
| **Active** | Transaction is executing its operations. |
| **Partially Committed** | Final statement executed, but changes not yet written to disk permanently. |
| **Committed** | All changes are made durable (permanent). Transaction completed successfully. |
| **Failed** | An error occurred; normal execution cannot continue. |
| **Aborted** | Transaction rolled back; database restored to its pre-transaction state. Options: Restart or Kill. |

**State Transition Diagram:**
```
Active → Partially Committed → Committed
Active → Failed → Aborted
Partially Committed → Failed → Aborted
```

---

### Q6(b): What is Serializability? Explain different types with example.

**Answer:**

**Serializability** is the property of a concurrent schedule that guarantees the final result is the same as if the transactions were executed serially (one after another). It is the gold standard for correctness in concurrent execution.

**Types of Serializability:**

**1. Conflict Serializability:**
Two operations **conflict** if they: (a) belong to different transactions, (b) access the same data item, and (c) at least one is a Write.

A schedule is **Conflict Serializable** if it can be transformed into a serial schedule by swapping non-conflicting adjacent instructions.

**Test: Precedence Graph Method:**
1. Create a node for each transaction.
2. Add edge $T_i → T_j$ if a conflicting pair exists where $T_i$'s operation comes before $T_j$'s.
3. If the graph is **acyclic** → Schedule is Conflict Serializable.
4. **Topological sort** of the acyclic graph gives the equivalent serial order.

**Example:**
```
Schedule S: r1(A), r2(A), w1(A), w2(A)
- Conflict: r1(A) before w2(A) → T1 → T2
- Conflict: r2(A) before w1(A) → T2 → T1
- Precedence Graph: T1 → T2 and T2 → T1 → CYCLE!
- Result: NOT Conflict Serializable.
```

**2. View Serializability:**
A schedule S is View Serializable if it is view equivalent to a serial schedule S'. Two schedules are view equivalent when:
1. **Initial Read:** Same transaction reads the initial value of each data item.
2. **Updated Read:** If Ti reads data written by Tj in S, the same holds in S'.
3. **Final Write:** Same transaction performs the final write on each data item.

> **Important:** Every Conflict Serializable schedule is View Serializable, but not vice versa. (View Serializability is a broader/weaker condition.)

---

### Q7. Short Notes (any four) — 2024

#### (a) Entity
An **Entity** is a real-world object or concept that has an independent existence and can be distinctly identified. Entities with similar attributes are grouped into **Entity Sets**.
- *Example:* A specific student "Rahul" is an entity. All students form the STUDENT entity set.
- **Strong Entity:** Has its own key attribute (e.g., STUDENT with StudentID).
- **Weak Entity:** Does not have its own key; depends on a strong entity (e.g., DEPENDENT depends on EMPLOYEE). Shown as a Double Rectangle.

#### (b) Foreign Key
A **Foreign Key** is an attribute (or set of attributes) in one table that references the Primary Key of another table. It establishes a link/relationship between two tables and enforces **Referential Integrity**.
- *Example:* `DeptID` in `EMPLOYEE` table referencing `DeptID` in `DEPARTMENT` table.
- FK values must either match an existing PK value in the referenced table or be NULL.
- **Referential Actions:** `ON DELETE CASCADE`, `ON DELETE SET NULL`, `ON DELETE RESTRICT`.

#### (c) Data Warehouse
A **Data Warehouse** is a large, centralized repository of integrated data collected from multiple sources, designed for analytical querying and reporting (OLAP — Online Analytical Processing).
- **Characteristics:** Subject-oriented, Integrated, Time-variant, Non-volatile.
- Unlike operational databases (OLTP), data warehouses are optimized for **read-heavy queries** (aggregations, trends, reports).
- Uses **ETL (Extract, Transform, Load)** processes to gather data from operational databases.

#### (d) Database Schema
The **Schema** is the logical structure or design of a database. It defines tables, columns, data types, primary keys, foreign keys, constraints, and relationships. It acts as a "blueprint" of the database.
- **Physical Schema:** Describes how data is stored on disk (file structures, indexing).
- **Logical Schema:** Describes the structure (tables, columns, relationships).
- **View Schema (External):** Describes specific user views.
- The schema **rarely changes** while the data (instance) changes frequently.

#### (e) Data Mining
**Data Mining** is the process of discovering patterns, correlations, anomalies, and useful knowledge from large datasets using statistical, mathematical, and computational techniques.
- **Techniques:** Classification, Clustering, Association Rules, Regression, Anomaly Detection.
- *Example:* Discovering that "customers who buy bread also tend to buy butter" (Market Basket Analysis).
- Often applied on data stored in a Data Warehouse.
- Used in: Fraud detection, recommendation systems, customer segmentation.

---
---

# 📘 2023 PAPER

---

## Q1. Objective Questions (MCQs)

**(i) Which of the following is Database Language?**
- ✅ **(d) All of these** — DDL, DML, and Query Language are all database languages.

**(ii) Tables in second normal form (2NF):**
- ✅ **(d) Have all non-key fields depend on the whole primary key** — 2NF eliminates partial dependencies.

**(iii) What does the data dictionary identify?**
- ✅ **(d) All of these** — The data dictionary stores field names, types, formats, constraints.

**(iv) The minimal set of super key is called:**
- ✅ **(c) Candidate key** — A candidate key is a minimal super key (remove any attribute and it loses uniqueness).

**(v) A type of query placed within WHERE or HAVING is called:**
- ✅ **(b) Sub query** — A subquery (nested query) is a SELECT within another SELECT.

**(vi) An operation that will increase the length of a list is:**
- ✅ **(a) Insert** — Insert adds a new element, increasing the length.

**(vii) Which command removes an index from the database?**
- ✅ **(b) DROP INDEX** — SQL uses `DROP` to remove database objects (tables, indexes, views).

---

## Q2-Q8. Subjective Questions — 2023

### Q2(a): How does DBMS provide data abstraction? Explain data independence.

**Answer:**

**Data Abstraction** is the process of hiding the complexity of data storage from users by providing simplified views at different levels. DBMS achieves this through the **Three-Schema Architecture:**

1. **Physical Level (Internal):** How data is stored (file structures, indexes). Hidden from users.
2. **Logical Level (Conceptual):** What data is stored (tables, relationships, constraints). Hidden from end users but visible to designers.
3. **View Level (External):** What each specific user sees (customized views). A cashier sees only transaction data, not salary data.

**Data Independence:**

| Type | Definition | Example |
| :--- | :--- | :--- |
| **Physical Data Independence** | Ability to change physical schema without affecting logical schema. | Changing from HDD to SSD, adding an index, reorganizing files — no application changes needed. |
| **Logical Data Independence** | Ability to change logical schema without affecting external schemas/applications. | Adding a new column, removing a table — existing user views remain unchanged. |

Physical Data Independence is **easier to achieve** than Logical because user applications depend more on logical structure than physical storage.

---

### Q2(b): Describe the overall system structure of DBMS.

**Answer:**

The DBMS system structure consists of several interrelated components:

**1. Query Processor Components:**
- **DDL Interpreter:** Processes DDL statements and records definitions in the data dictionary.
- **DML Compiler / Query Parser:** Translates DML statements into low-level instructions. Includes query optimization.
- **Query Evaluation Engine:** Executes the low-level instructions generated by the DML compiler.

**2. Storage Manager Components:**
- **Authorization & Integrity Manager:** Checks permissions and integrity constraints.
- **Transaction Manager:** Ensures ACID properties. Manages concurrent execution.
- **File Manager:** Manages allocation of disk space and file structures.
- **Buffer Manager:** Manages the transfer of data between disk and main memory (buffer pool).

**3. Disk Storage:**
- **Data Files:** Store the actual database data.
- **Data Dictionary:** Stores metadata (schema definitions, constraints, statistics).
- **Indices:** Speed up data retrieval (B-Tree, Hash indexes).
- **Statistical Data:** Information used by the query optimizer.

---

### Q3(a): Given FDs for R(A,B,C,D), determine normal form.

**Answer:**

*Note: The specific FDs were not fully reproduced in the user's question. Below is a general approach.*

**Method to determine the normal form of R(A,B,C,D) given FDs:**

1. **Find all Candidate Keys:** Compute the closure of all attribute combinations.
2. **Check 1NF:** Are all attributes atomic? (Usually assumed yes.)
3. **Check 2NF:** Are there partial dependencies? (If PK is composite, check if any non-prime attribute depends on part of the PK.)
4. **Check 3NF:** For every non-trivial FD $X → A$: Is X a superkey, OR is A a prime attribute?
5. **Check BCNF:** For every non-trivial FD $X → A$: Is X a superkey?

**The answer is the HIGHEST normal form that the relation satisfies.**

---

### Q3(b): What is Redundancy? Explain anomalies.

**Answer:**

**Redundancy** is the unnecessary duplication of data in a database. It occurs when the same piece of information is stored in multiple places.

**Problems caused by redundancy (Anomalies):**

1. **Insertion Anomaly:** Cannot insert new data without other unrelated data present.
   - *Example:* Cannot add a new department unless an employee is assigned to it.

2. **Deletion Anomaly:** Deleting data causes unintended loss of other information.
   - *Example:* Deleting the last employee in a department loses the department's information.

3. **Update Anomaly:** Changing data in one place requires updating it in ALL copies.
   - *Example:* Changing a department name requires updating every employee row in that department. Missing one creates inconsistency.

**Solution:** Normalization — decompose tables into smaller, well-structured relations based on functional dependencies to eliminate redundancy.

---

### Q4(a): SQL Queries for Supplier-Parts-Supply Schema

**Schema:**
- `SUPPLIER(SID, SName, City)`
- `PARTS(PID, PName, Color)`
- `SUPPLY(SID, PID, Cost)`

**(i) Find names of parts supplied by 'RamRaj':**
```sql
SELECT P.PName
FROM PARTS P
JOIN SUPPLY SP ON P.PID = SP.PID
JOIN SUPPLIER S ON SP.SID = S.SID
WHERE S.SName = 'RamRaj';
```

**(ii) Find names of suppliers who supply 'Nuts':**
```sql
SELECT S.SName
FROM SUPPLIER S
JOIN SUPPLY SP ON S.SID = SP.SID
JOIN PARTS P ON SP.PID = P.PID
WHERE P.PName = 'Nuts';
```

**(iii) Find cost of bolts supplied by Nagpur suppliers:**
```sql
SELECT SP.Cost
FROM SUPPLY SP
JOIN SUPPLIER S ON SP.SID = S.SID
JOIN PARTS P ON SP.PID = P.PID
WHERE P.PName = 'Bolts' AND S.City = 'Nagpur';
```

---

### Q4(b): Data types supported by SQL

**Answer:**

| Category | Data Type | Description |
| :--- | :--- | :--- |
| **Numeric** | `INT`, `SMALLINT`, `BIGINT` | Whole numbers |
| | `DECIMAL(p,s)`, `NUMERIC(p,s)` | Fixed-point (exact) |
| | `FLOAT`, `REAL`, `DOUBLE` | Floating-point (approximate) |
| **String** | `CHAR(n)` | Fixed-length string |
| | `VARCHAR(n)` | Variable-length string |
| | `TEXT` | Large text data |
| **Date/Time** | `DATE` | Date (YYYY-MM-DD) |
| | `TIME` | Time (HH:MM:SS) |
| | `DATETIME`, `TIMESTAMP` | Date + Time |
| **Binary** | `BLOB` | Binary Large Object (images, files) |
| | `CLOB` | Character Large Object |
| **Boolean** | `BOOLEAN` | TRUE / FALSE |

---

### Q5(a): What is functional dependency? Its use in database design.

**Answer:**

A **Functional Dependency (FD)** is a constraint between two sets of attributes in a relation. Written as $X → Y$, it means: "The value of $X$ uniquely determines the value of $Y$."

- If two tuples have the same value for $X$, they must also have the same value for $Y$.
- *Example:* `StudentID → StudentName` (Given a student ID, the name is uniquely determined.)

**Use in Database Design:**
1. **Identifying Keys:** If $X^+$ (closure of X) = all attributes of R, then X is a superkey. Minimal such X is a candidate key.
2. **Normalization:** FDs are used to detect partial and transitive dependencies, which guide the decomposition of tables into 2NF, 3NF, and BCNF.
3. **Schema Refinement:** FDs help identify redundancy and guide the decomposition to eliminate anomalies.
4. **Constraint Enforcement:** FDs serve as integrity constraints that the DBMS can enforce.

---

### Q5(b): Give relation schemas: (i) 2NF but not 3NF, (ii) 3NF but not BCNF.

**Answer:**

**(i) In 2NF but NOT in 3NF:**
- **Schema:** `R(A, B, C)` with FDs: `A → B`, `B → C`. PK = `{A}`.
- **2NF?** Yes — PK is a single attribute, so no partial dependencies possible.
- **3NF?** No — `B → C` is a transitive dependency (`A → B → C`), and B is not a superkey, and C is not a prime attribute.

**(ii) In 3NF but NOT in BCNF:**
- **Schema:** `R(Student, Course, Instructor)` with FDs: `{Student, Course} → Instructor`, `Instructor → Course`.
- **Candidate Keys:** `{Student, Course}` and `{Student, Instructor}`.
- **3NF?** Yes — In `Instructor → Course`, Course is a **prime attribute** (part of candidate key `{Student, Course}`).
- **BCNF?** No — In `Instructor → Course`, Instructor is NOT a superkey.

---

### Q6(a): Why we need locks in DBMS? Explain shared and exclusive locks.

**Answer:**

**Need for Locks:**
Locks are needed to ensure **data consistency** when multiple transactions access the same data concurrently. Without locks, concurrent transactions can cause: Lost Updates, Dirty Reads, Unrepeatable Reads, and Phantom Reads.

**Types of Locks:**

| Lock Type | Symbol | Permission | Compatibility |
| :--- | :--- | :--- | :--- |
| **Shared Lock (S)** | `Lock-S(X)` | Transaction can **Read** X only | Compatible with other S-locks ✅ |
| **Exclusive Lock (X)** | `Lock-X(X)` | Transaction can **Read AND Write** X | Not compatible with any lock ❌ |

**Compatibility Matrix:**

|  | S-lock requested | X-lock requested |
| :--- | :---: | :---: |
| **S-lock held** | ✅ Grant | ❌ Wait |
| **X-lock held** | ❌ Wait | ❌ Wait |

**Example:**
```
T1: Lock-S(A); Read(A); Unlock(A);
T2: Lock-X(A); Read(A); A=A+100; Write(A); Unlock(A);
```
- If T1 holds S-lock on A, T2 requesting X-lock must **wait** until T1 releases.
- Multiple transactions CAN hold S-locks simultaneously (allowed for reading).

---

### Q6(b): Describe different methods of defining indexes on multiple keys.

**Answer:**

**Indexes** are data structures that speed up data retrieval by providing quick access paths.

**1. Single-Level Indexes:**
- **Primary Index:** Built on the ordering key field (usually PK) of a sorted file. One entry per data block.
- **Clustering Index:** Built on a non-key ordering field. One entry per distinct value.
- **Secondary Index:** Built on a non-ordering field. One entry per data record (dense index).

**2. Multi-Level Indexes:**
When a single-level index itself becomes too large, create an index on the index — forming a tree structure.

**3. Composite Indexes (Multiple Keys):**
An index on multiple columns: `CREATE INDEX idx ON EMPLOYEE(DeptID, Salary);`
- The order matters: this index is efficient for queries filtering by DeptID first.

**4. B-Tree / B+ Tree Indexes:**
The most common index structure. Balanced tree with logarithmic search time.
- **B+ Tree:** All data pointers are at leaf nodes, connected in a linked list for efficient range queries.

---

### Q7(a): What is database Recovery? Explain Shadow Paging.

**Answer:**

**Database Recovery** is the process of restoring the database to a consistent state after a failure (transaction failure, system crash, media failure).

**Shadow Paging:**
A recovery technique that uses two page tables:
1. **Current Page Table:** Points to the most recent (possibly modified) pages on disk.
2. **Shadow Page Table:** A copy of the page table made at the start of a transaction. Points to the original (unmodified) pages.

**How it works:**
1. At transaction start, copy the Current Page Table → Shadow Page Table.
2. During the transaction, modifications are made to **new pages** (the current page table is updated to point to new pages; original pages remain untouched).
3. **On Commit:** The Shadow Page Table is discarded. Current Page Table becomes the permanent version.
4. **On Abort/Crash:** Discard the Current Page Table. Restore the Shadow Page Table as the current one — this restores the database to the pre-transaction state.

**Advantages:** No undo/redo logging needed. Simple recovery.
**Disadvantages:** Fragmentation (modified pages stored in new locations). Not efficient for large transactions.

---

### Q7(b): Explain read-only, write-only and read-before-write protocols.

**Answer:**

These protocols define how transactions interact with data items:

**1. Read-Only Protocol:**
- Transactions only read data, never modify it.
- Such transactions never conflict with each other (multiple reads are always compatible).
- They only need **Shared Locks**.
- *Example:* Generating a report from the database.

**2. Write-Only Protocol:**
- Transactions only write data without reading it first (blind writes).
- Needs **Exclusive Lock** on each data item before writing.
- Rarely used in practice since most writes depend on the current value.
- Can cause "lost update" if not handled properly.

**3. Read-Before-Write Protocol (Most Common):**
- A transaction reads a data item, modifies it in memory, and then writes it back.
- This is the standard model: `Read(X) → X = X + 100 → Write(X)`
- Requires appropriate locking: first acquire S-lock for read, then upgrade to X-lock for write (or directly acquire X-lock).
- Two-Phase Locking (2PL) is typically used with this protocol.

---

### Q8. Short Notes (any two) — 2023

#### (a) ACID Properties
- **Atomicity:** All or nothing — transaction completes fully or is rolled back entirely.
- **Consistency:** Database moves from one valid state to another. All constraints are satisfied.
- **Isolation:** Concurrent transactions don't interfere with each other. Each transaction appears to execute alone.
- **Durability:** Once committed, changes survive any failure (assured by Write-Ahead Logging).
- *Example:* Bank transfer — both debit and credit must succeed (Atomicity). Total money stays same (Consistency). Other readings don't see partial transfer (Isolation). After commit, transfer is permanent (Durability).

#### (b) Armstrong's Axioms
**Sound and complete** inference rules for deriving new functional dependencies:
1. **Reflexivity:** If Y ⊆ X, then X → Y (trivial).
2. **Augmentation:** If X → Y, then XZ → YZ.
3. **Transitivity:** If X → Y and Y → Z, then X → Z.

**Derived rules:** Union (X→Y, X→Z ⟹ X→YZ), Decomposition (X→YZ ⟹ X→Y, X→Z), Pseudo-transitivity (X→Y, WY→Z ⟹ WX→Z).

These axioms are used to: compute attribute closures, find candidate keys, determine canonical covers, and guide normalization.

#### (c) Data Independence
The capacity to change the schema at one level without changing the schema at the next higher level.
- **Physical Data Independence:** Change internal schema (storage, indexes) without affecting conceptual schema. Easier to achieve.
- **Logical Data Independence:** Change conceptual schema (add/remove tables, columns) without affecting external schemas (user views). Harder to achieve.
- Enabled by the Three-Schema Architecture and the mappings between levels.

#### (d) Serializability
A concurrent schedule is **serializable** if its result is identical to some serial schedule.
- **Conflict Serializability:** Test using Precedence Graph — if acyclic, schedule is conflict serializable.
- **View Serializability:** Checks initial reads, updated reads, and final writes match some serial schedule.
- Every Conflict Serializable ⊂ View Serializable ⊂ All Schedules.
- Serializability is the gold standard for concurrent transaction correctness.

---
---

# 📘 2022 PAPER

---

## Q1. Objective Questions (MCQs)

**(i) Relation R has eight attributes ABCDEFGH. How many candidate keys?**
- ✅ **(b) 4**

> **Explanation:** Without the specific FDs, based on the standard textbook problem, the answer is 4 candidate keys.

**(ii) Any non-serial interleaving of T1 and T2 leads to:**
- ✅ **(c) A conflict serializable schedule** (closest correct option for two transactions)

> **Explanation:** For exactly two transactions, any non-serial interleaving is always conflict serializable (the precedence graph can only have two nodes and at most one directed edge, so no cycle is possible — though this depends on the specific operations).

**(iii) Which command deletes a table in SQL?**
- ✅ **(d) DROP** — `DROP TABLE tablename` removes the entire table structure and data.

**(iv) Select operation in SQL is equivalent to:**
- ✅ **(d) Projection except SQL retains duplicates** — SQL `SELECT` projects columns but does NOT automatically remove duplicates (need `DISTINCT` for that). In relational algebra, projection removes duplicates by definition.

**(v) Different classes of relations are created using _____ technique to prevent modification anomalies:**
- ✅ **(d) Normal Forms** — Normalization creates different classes (1NF, 2NF, 3NF, BCNF) to prevent anomalies.

**(vi) Information about data in a database is called:**
- ✅ **(a) Meta data** — Metadata = data about data (schema definitions, column types, constraints).

**(vii) A normal form in which every determinant is a key:**
- ✅ **(d) BCNF** — Boyce-Codd Normal Form requires that for every non-trivial FD X→Y, X is a superkey (i.e., every determinant is a key).

---

## Q2-Q7. Subjective Questions — 2022

### Q2(a): How do application programs access a database?

**Answer:**

Application programs access a database through several mechanisms:

1. **Embedded SQL:** SQL statements are written directly inside a host programming language (C, Java, Python). A pre-compiler converts embedded SQL to API calls.
   ```c
   EXEC SQL SELECT Name INTO :emp_name FROM EMPLOYEE WHERE EmpID = :id;
   ```

2. **ODBC/JDBC (Database APIs):**
   - **ODBC (Open Database Connectivity):** A standard C API that allows applications to connect to any DBMS.
   - **JDBC (Java Database Connectivity):** A Java API for connecting to databases.
   ```java
   Connection conn = DriverManager.getConnection("jdbc:mysql://...");
   Statement stmt = conn.createStatement();
   ResultSet rs = stmt.executeQuery("SELECT * FROM EMPLOYEE");
   ```

3. **ORM (Object-Relational Mapping):** Frameworks like Hibernate (Java), SQLAlchemy (Python) map database tables to objects in code, abstracting SQL.

4. **Stored Procedures:** Pre-compiled SQL code stored on the server. Applications call these procedures.

5. **Web APIs / REST:** Modern applications access databases through backend services that expose RESTful APIs.

---

### Q2(b): Responsibilities of a DBA. Does DBA need query optimization knowledge? Why?

**Answer:**

**Responsibilities of a Database Administrator (DBA):**

| Responsibility | Description |
| :--- | :--- |
| **Schema Definition** | Defines the database structure using DDL. |
| **Storage Structure Design** | Decides on physical storage, file organization, and indexing strategies. |
| **Access Control** | Grants and revokes permissions to users (`GRANT`, `REVOKE`). |
| **Backup & Recovery** | Plans and performs regular backups; manages recovery procedures. |
| **Performance Monitoring** | Monitors database performance; tunes queries, indexes, and configurations. |
| **Integrity Maintenance** | Defines and maintains integrity constraints (PK, FK, CHECK). |
| **Data Migration** | Manages schema changes, data migration between systems. |
| **Capacity Planning** | Plans for future growth (storage, connections, throughput). |

**Does DBA need query optimization knowledge? Yes.**
- The DBA is responsible for **performance tuning**. Understanding how queries are executed (query plans, cost estimation) allows the DBA to:
  1. Create appropriate **indexes** to speed up slow queries.
  2. Identify and rewrite **poorly performing queries**.
  3. Analyze **execution plans** (`EXPLAIN` command) to find bottlenecks.
  4. Configure DBMS parameters (buffer sizes, parallel execution) optimally.
  5. Advise developers on efficient query patterns.

---

### Q2(c): Discuss different keys used in database design with examples.

**Answer:**

Consider: `EMPLOYEE(EmpID, Name, Email, Phone, DeptID)`

| Key | Definition | Example |
| :--- | :--- | :--- |
| **Super Key** | Any set of attributes that uniquely identify a tuple. | `{EmpID}`, `{EmpID, Name}`, `{Email}` |
| **Candidate Key** | Minimal super key. | `{EmpID}`, `{Email}` |
| **Primary Key** | Chosen candidate key. Cannot be NULL. | `{EmpID}` |
| **Alternate Key** | Candidate keys not chosen as PK. | `{Email}` |
| **Foreign Key** | References PK of another table. | `DeptID` → references `DEPARTMENT(DeptID)` |
| **Composite Key** | Key with 2+ attributes. | `{EmpID, ProjectID}` in ASSIGNMENT |

---

### Q3(a): Discuss the use of rename operation.

**Answer:**

The **Rename Operation** ($\rho$) in Relational Algebra is used to:

1. **Rename a relation:** Give a temporary name to the result of an expression.
   - $\rho_{S}(R)$ — renames relation R to S.

2. **Rename attributes:** Change column names in the result.
   - $\rho_{S(A1, A2, A3)}(R)$ — renames relation to S and its attributes to A1, A2, A3.

3. **Self-Join (Critical Use):** When a table needs to be joined with itself, rename is essential to distinguish the two copies.
   - *Example:* Find all employees who earn more than their manager:
   ```
   ρ_E1(EMPLOYEE) ⋈ ρ_E2(EMPLOYEE)
   σ(E1.ManagerID = E2.EmpID AND E1.Salary > E2.Salary)
   ```

4. **Set Operations:** When performing Union or Difference, the schemas must match. Rename ensures attribute names are compatible.

---

### Q3(b): Distinguish strong entity set from weak entity set. Draw ER diagram.

**Answer:**

| Feature | Strong Entity | Weak Entity |
| :--- | :--- | :--- |
| **Key Attribute** | Has its own Primary Key | Does NOT have its own key. Uses Partial Key (Discriminator). |
| **Existence** | Exists independently | Depends on a strong entity for identification |
| **Notation** | Single Rectangle | **Double Rectangle** |
| **Relationship** | Regular relationship | **Identifying Relationship** (Double Diamond) |
| **PK Formation** | Own key attribute | PK of Owner Entity + Partial Key |
| **Participation** | Can be partial or total | Always **Total** in the identifying relationship |
| **Example** | EMPLOYEE (EmpID) | DEPENDENT (DependentName) — depends on EMPLOYEE |

**ER Diagram Example:**

```
╔══════════════╗          ╔═══════════════╗         ╔════════════════════╗
║   EMPLOYEE   ║══════════╠═══  HAS  ═══╣═════════║    DEPENDENT       ║
║ (Strong)     ║ 1      N ║ (Identifying)║         ║ (Weak Entity)      ║
╠══════════════╣          ╠═══════════════╣         ╠════════════════════╣
║ EmpID (PK)   ║          ║               ║         ║ DependentName (PK*)║
║ Name         ║          ║               ║         ║ Relationship       ║
║ Salary       ║          ║               ║         ║ BirthDate          ║
╚══════════════╝          ╚═══════════════╝         ╚════════════════════╝
                                                    * Partial Key (dashed underline)
                                                    Full PK = {EmpID, DependentName}
```

---

### Q3(c): Develop ER diagram for hospital system.

**Answer:**

**Entities:** PATIENT, DOCTOR, TEST, WARD

**ER Description:**
```
PATIENT (PatientID, Name, Age, Gender, Address, Phone)
    - Admitted_To → WARD  (N:1)
    - Consults → DOCTOR   (M:N, with attributes: Date, Diagnosis)

DOCTOR (DoctorID, Name, Specialization, Phone)
    - Conducts → TEST     (1:N)

TEST (TestID, TestName, Date, Result)
    - Taken_By → PATIENT  (N:1)

WARD (WardID, WardName, Capacity)
```

**Key Relationships:**
- A Patient can consult multiple Doctors; a Doctor can consult multiple Patients → **M:N relationship** (CONSULTS).
- A Doctor can conduct multiple Tests, but each Test is conducted by one Doctor → **1:N**.
- A Patient can take multiple Tests; each Test is for one Patient → **N:1**.
- Multiple Patients can be admitted to one Ward → **N:1**.

---

### Q4(a): Explain two aggregate functions of SQL with example.

**Answer:**

**1. COUNT()** — Returns the number of rows matching a condition.
```sql
-- Count total employees in each department
SELECT DeptID, COUNT(*) AS TotalEmployees
FROM EMPLOYEE
GROUP BY DeptID;
```
| DeptID | TotalEmployees |
| :--- | :--- |
| 101 | 5 |
| 102 | 3 |

**2. AVG()** — Returns the average value of a numeric column.
```sql
-- Average salary per department
SELECT DeptID, AVG(Salary) AS AvgSalary
FROM EMPLOYEE
GROUP BY DeptID
HAVING AVG(Salary) > 50000;
```
| DeptID | AvgSalary |
| :--- | :--- |
| 101 | 65000.00 |

---

### Q4(b): SQL Queries for Employee & Department tables.

**Assumed Schema:**
- `EMPLOYEE(EmpID, Name, Age, Gender, Salary, DeptID, Designation)`
- `DEPARTMENT(DeptID, DeptName)`

**(i) Age of male employees:**
```sql
SELECT Name, Age FROM EMPLOYEE WHERE Gender = 'Male';
```

**(ii) Employees in 'Marketing':**
```sql
SELECT E.Name
FROM EMPLOYEE E
JOIN DEPARTMENT D ON E.DeptID = D.DeptID
WHERE D.DeptName = 'Marketing';
```

**(iii) Highest salary female employee:**
```sql
SELECT Name, Salary
FROM EMPLOYEE
WHERE Gender = 'Female'
ORDER BY Salary DESC
LIMIT 1;

-- OR using subquery:
SELECT Name, Salary
FROM EMPLOYEE
WHERE Gender = 'Female' AND Salary = (SELECT MAX(Salary) FROM EMPLOYEE WHERE Gender = 'Female');
```

**(iv) Oldest manager:**
```sql
SELECT Name, Age
FROM EMPLOYEE
WHERE Designation = 'Manager'
ORDER BY Age DESC
LIMIT 1;
```

**(v) Department of 'SMITH':**
```sql
SELECT D.DeptName
FROM EMPLOYEE E
JOIN DEPARTMENT D ON E.DeptID = D.DeptID
WHERE E.Name = 'SMITH';
```

---

### Q5(a): Define Join. Explain different types in relational algebra.

**Answer:**

A **Join** combines tuples from two or more relations based on a related attribute.

**Types of Joins in Relational Algebra:**

**1. Theta Join ($\bowtie_\theta$):**
Combines tuples from R and S that satisfy condition θ.
$R \bowtie_\theta S = \sigma_\theta(R \times S)$
- *Example:* $EMPLOYEE \bowtie_{Salary > Budget} PROJECT$

**2. Equi-Join:**
A Theta Join where θ uses only the equality (=) operator.
- *Example:* $EMPLOYEE \bowtie_{E.DeptID = D.DeptID} DEPARTMENT$

**3. Natural Join ($\bowtie$):**
An equi-join on ALL common attributes, with duplicate columns removed.
- *Example:* $EMPLOYEE \bowtie DEPARTMENT$ (automatically joins on `DeptID`)

**4. Outer Joins:**
- **Left Outer Join (⟕):** All tuples from R + matching from S. Non-matching R tuples have NULLs for S attributes.
- **Right Outer Join (⟖):** All tuples from S + matching from R.
- **Full Outer Join (⟗):** All tuples from both. Non-matching tuples padded with NULLs.

**5. Semi-Join (⋉):**
Returns tuples from R that have a matching tuple in S (only R's attributes in result).

---

### Q5(b): Difference between Relational Algebra and Relational Calculus.

**Answer:**

| Feature | Relational Algebra | Relational Calculus |
| :--- | :--- | :--- |
| **Type** | Procedural | Non-procedural (Declarative) |
| **Specifies** | HOW to get the result (sequence of operations) | WHAT result is needed |
| **Operations** | σ, π, ∪, −, ×, ρ, ⋈ | Uses formulas with variables and quantifiers |
| **Types** | — | Tuple Relational Calculus (TRC), Domain Relational Calculus (DRC) |
| **Used by** | Foundation for query optimization | Foundation for SQL |
| **Expressive Power** | Equivalent to Relational Calculus (Codd's Theorem) | Equivalent to Relational Algebra |
| **Example** | $\pi_{Name}(\sigma_{Salary>50000}(EMP))$ | $\{t.Name \mid t \in EMP \wedge t.Salary > 50000\}$ |

---

### Q5(c): Given FDs: A→B, BC→E, ED→A — Is R in 3NF?

**Answer:**

**Relation:** R(A, B, C, D, E)
**FDs:** A→B, BC→E, ED→A

**Step 1: Find Candidate Keys.**
- Try `{A, C, D}`: A→B, so ACD→ABCD. BC→E, and we have B,C → ABCDE. So ACD+ = {A,B,C,D,E} ✅
- Try `{C, D, E}`: ED→A, so CDE→ACDE. A→B → ABCDE. CDE+ = {A,B,C,D,E} ✅
- Try `{B, C, D}`: BC→E, so BCD→BCDE. ED→A → ABCDE. BCD+ = {A,B,C,D,E} ✅

Candidate Keys include: `{ACD}`, `{BCD}`, `{CDE}` (and possibly others).

**Step 2: Identify Prime and Non-Prime Attributes.**
Prime attributes (part of some CK): A, B, C, D, E — **All attributes are prime!**

**Step 3: Check 3NF.**
For 3NF, for every non-trivial FD X→Y: X is a superkey OR Y is a prime attribute.
- A→B: A is not a superkey, BUT B is a prime attribute ✅
- BC→E: BC is not a superkey, BUT E is a prime attribute ✅
- ED→A: ED is not a superkey, BUT A is a prime attribute ✅

**Result: R IS in 3NF** (because all dependent attributes are prime).

**Is it in BCNF?** No — because A, BC, and ED are not superkeys. So R is in **3NF but not BCNF**.

---

### Q6(a): Problems caused by redundancy & purpose of normalization.

**Answer:**

**Problems (Anomalies):**
1. **Insertion Anomaly:** Cannot insert data about one entity without data about another.
2. **Deletion Anomaly:** Deleting data about one entity causes loss of data about another.
3. **Update Anomaly:** Changing redundant data requires multiple updates; missing one causes inconsistency.
4. **Storage Waste:** Same data stored multiple times wastes disk space.

**Purpose of Normalization:**
- **Eliminate Redundancy** by decomposing large tables into smaller, well-structured ones.
- **Prevent Anomalies** (insertion, deletion, update).
- **Ensure Data Integrity** by organizing data based on functional dependencies.
- Achieve **Lossless-Join** and (ideally) **Dependency-Preserving** decompositions.

---

### Q6(b): Define transaction and explain ACID properties.

**Answer:**

A **Transaction** is a logical unit of work consisting of one or more database operations (reads and writes) that must be executed as a single, indivisible unit.

*Refer to 2024 Q6(a) above for the detailed ACID explanation with bank transfer example.*

---

### Q6(c): Closure of FD, explain 3NF & BCNF and difference.

**Answer:**

**Closure of FD ($F^+$):** The complete set of all functional dependencies that can be derived from a given set of FDs F using Armstrong's Axioms.

**Attribute Closure ($X^+$):** The set of all attributes functionally determined by X under F.
- *Algorithm:* Start with X+ = X. For each FD A→B, if A ⊆ X+, add B to X+. Repeat until no change.

**3NF:** For every non-trivial FD X→A: X is a superkey OR A is a prime attribute.
**BCNF:** For every non-trivial FD X→A: X is a superkey (stricter — no exception for prime attributes).

| Feature | 3NF | BCNF |
| :--- | :--- | :--- |
| Condition | X is superkey OR A is prime | X must always be superkey |
| Decomposition | Always lossless + dependency preserving | Always lossless, may NOT preserve dependencies |
| Strictness | Less strict | More strict |
| Redundancy | Some redundancy may remain | Minimal redundancy |

---

### Q7(a): What is ACID property?

**Answer:**

*Refer to 2024 Q6(a) and 2023 Q8(a) above for the comprehensive answer with examples.*

---

### Q7(b): Explain concurrency control with locking methods.

**Answer:**

**Concurrency Control** ensures that concurrent transactions produce correct results, equivalent to some serial execution.

**Locking Methods:**

1. **Shared Lock (S):** Multiple transactions can read the same item simultaneously. `Lock-S(X)`.
2. **Exclusive Lock (X):** Only one transaction can read AND write the item. `Lock-X(X)`.

**Lock Compatibility:**
- S + S = ✅ | S + X = ❌ | X + X = ❌

**Two-Phase Locking (2PL):**
- **Growing Phase:** Acquire locks, release none.
- **Shrinking Phase:** Release locks, acquire none.
- Guarantees **Conflict Serializability**.

**Variants:**
- **Strict 2PL:** Hold all X-locks until commit/abort. Prevents cascading rollbacks.
- **Rigorous 2PL:** Hold ALL locks (S and X) until commit/abort.

---

### Q7(c): Does 2PL ensure conflict serializability? Justify with example.

**Answer:**

**Yes, Two-Phase Locking (2PL) ensures Conflict Serializability.** This is a proven theorem.

**Proof (by contradiction — informal):**
- In 2PL, the **Lock Point** of a transaction is the moment it acquires its last lock.
- If we order transactions by their lock points, the resulting order is a valid serial schedule.
- Why? Because if $T_i$'s lock point comes before $T_j$'s, then for any conflicting pair of operations, $T_i$'s operation must come before $T_j$'s (since $T_i$ held the lock when $T_j$ was still in its growing phase).
- Therefore, the precedence graph is acyclic → the schedule is conflict serializable.

**Example:**
```
T1:                          T2:
Lock-X(A)                    
Read(A)                      
A = A - 100                  
Write(A)                     
Lock-X(B)    ← Lock Point T1
                             Lock-X(A)    ← Waits (T1 holds X on A)
Unlock(A)                    
Read(B)                      
B = B + 100                  Lock-X(A) granted
Write(B)                     Read(A)
Unlock(B)    ← Shrinking     A = A + 50
                             Write(A)
                             Lock-X(B)    ← Lock Point T2
                             Unlock(A)
                             Read(B)
                             B = B - 50
                             Write(B)
                             Unlock(B)
```

- T1's lock point is before T2's → Equivalent serial order: **T1, T2**.
- Result is the same as executing T1 first, then T2 → **Conflict Serializable ✅**.

**However**, basic 2PL does **NOT** prevent **Deadlocks**. Example: T1 locks A, T2 locks B, then T1 requests B and T2 requests A → Deadlock. Strict 2PL + deadlock detection handles this.

---

## 📝 PYQ Summary — Frequently Asked Topics

| Topic | 2024 | 2023 | 2022 |
| :---: | :---: | :---: | :---: |
| ACID Properties | ✅ Q6a | ✅ Q8a | ✅ Q6b, Q7a |
| Normalization (2NF/3NF/BCNF) | ✅ Q3b | ✅ Q5b | ✅ Q5c, Q6c |
| Keys (types, differences) | ✅ Q5b | ✅ MCQ | ✅ Q2c |
| SQL Queries | ✅ MCQ | ✅ Q4a | ✅ Q4b |
| ER Model / Diagram | ✅ Q4b | — | ✅ Q3b, Q3c |
| Serializability | ✅ Q6b | ✅ Q8d | ✅ Q7c |
| Locking / 2PL | — | ✅ Q6a | ✅ Q7b, Q7c |
| DBMS vs File System | ✅ Q2b | — | — |
| Three-Schema Architecture | ✅ Q3a | ✅ Q2a | — |
| Functional Dependencies | — | ✅ Q5a | ✅ Q6c |

> [!TIP]
> **Top 5 Most Repeated Topics (Focus on these!):**
> 1. ACID Properties (asked every year)
> 2. Normalization (2NF, 3NF, BCNF with examples)
> 3. Types of Keys
> 4. SQL Queries (Joins, Aggregate functions)
> 5. Serializability & Locking (2PL)

---
*(End of PYQ Solutions)*
