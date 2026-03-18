# DBMS Exam Preparation: Unit 1
# Fundamentals, Relational Data Model & Entity-Relationship Design

---

## 1. Introduction: Overview of DBMS Fundamentals

### 1.1 What is a Database?
A **database** is an organized collection of logically related data. It is designed so that relevant information can be stored, retrieved, and utilized efficiently.

### 1.2 What is a DBMS?
A **Database Management System (DBMS)** is a collection of interrelated programs that enables users to **create, maintain, and control access** to a database. It acts as a mediator between the end user and the database.

**Examples:** MySQL, PostgreSQL, Oracle, SQL Server, MongoDB.

### 1.3 Why DBMS Over File Systems? (Exam Favorite)

| Feature | Traditional File System | DBMS |
| :--- | :--- | :--- |
| **Data Redundancy** | High — same data in many files | Low — normalization controls it |
| **Data Inconsistency** | High — updates may miss copies | Low — single source of truth |
| **Data Isolation** | Data scattered in different files/formats | Centralized, uniform access |
| **Concurrent Access** | Not supported or very limited | Built-in concurrency control |
| **Security** | Weak, OS-level only | Strong, role-based access (GRANT/REVOKE) |
| **Crash Recovery** | No automatic recovery | Built-in recovery (logs, checkpoints) |
| **Data Integrity** | No constraint enforcement | Constraints enforced (PK, FK, CHECK) |
| **Atomicity** | Not guaranteed | Guaranteed via Transactions |

> [!IMPORTANT]
> **Exam Question:** "Explain the advantages of DBMS over the file system."
> Cover ALL the points above — Data Redundancy, Inconsistency, Isolation, Concurrent Access, Security, Integrity, and Atomicity.

### 1.4 Three-Schema Architecture (ANSI-SPARC)
The Three-Schema Architecture defines three levels of abstraction to separate user applications from the physical database.

![Three-Schema Architecture](./images/dbms_three_schema_architecture_1773846978915.png)

| Level | Also Called | Description | Example |
| :--- | :--- | :--- | :--- |
| **External Level** | View Level | Shows only the part of the database relevant to a specific user group. | A student sees their grades only. |
| **Conceptual Level** | Logical Level | Describes the entire database structure (tables, relationships, constraints). | The full schema of a university database. |
| **Internal Level** | Physical Level | Describes HOW data is physically stored (indexes, file organization). | B-Trees, Hash indexes, data blocks. |

**Data Independence (Very Important for Exams):**
- **Logical Data Independence:** The capacity to change the conceptual schema without changing the external schema or application programs.
  - *Example:* Adding a new column to a table should not break existing user views.
- **Physical Data Independence:** The capacity to change the internal schema without changing the conceptual schema.
  - *Example:* Changing from a B-Tree index to a Hash index should not require changes to table definitions.

> [!TIP]
> **Exam Tip:** Physical Data Independence is easier to achieve than Logical Data Independence, because applications depend more on logical structure than physical storage.

### 1.5 Database Languages & Interfaces

| Language | Full Form | Purpose | Commands |
| :--- | :--- | :--- | :--- |
| **DDL** | Data Definition Language | Define/modify database structure (schema) | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| **DML** | Data Manipulation Language | Access and manipulate data | `SELECT`, `INSERT`, `UPDATE`, `DELETE` |
| **DCL** | Data Control Language | Control access permissions | `GRANT`, `REVOKE` |
| **TCL** | Transaction Control Language | Manage transactions | `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

**Types of DML:**
- **Procedural DML:** User specifies WHAT data is needed AND HOW to get it. (e.g., Relational Algebra).
- **Non-Procedural (Declarative) DML:** User specifies WHAT data is needed but NOT how to get it. (e.g., SQL).

### 1.6 Database Users & Their Roles

| User Type | Role |
| :--- | :--- |
| **Database Administrator (DBA)** | Manages the entire database system — schema definition, storage, access, performance tuning, backup/recovery. |
| **Application Programmer** | Writes programs that interact with the database using DML embedded in a host language (C, Java, Python). |
| **End User** | Uses the database through forms, reports, or queries. Can be casual or naive. |

---

## 2. Overview of Relational Databases and Keys

### 2.1 The Relational Model
Proposed by **E.F. Codd** in 1970. Data is represented as a collection of **relations** (tables).

**Key Terminology:**
- **Relation:** A table with rows and columns.
- **Tuple:** A single row in a table. Each tuple represents one record.
- **Attribute:** A column header (e.g., `Name`, `Age`, `RollNo`).
- **Domain:** The set of permissible values for an attribute (e.g., Age ∈ {0, 1, 2, ..., 150}).
- **Degree (Arity):** The number of attributes (columns) in a relation.
- **Cardinality:** The number of tuples (rows) in a relation.
- **Schema:** The logical design of a relation — `STUDENT(RollNo, Name, Age, Branch)`.
- **Instance:** The actual data (snapshot) at a given point in time.

### 2.2 Relational Keys (Very Frequently Asked)

| Key Type | Definition | Can be NULL? | Example (STUDENT Table) |
| :--- | :--- | :--- | :--- |
| **Super Key** | Any set of attributes that uniquely identifies a tuple. | Depends | `{RollNo}`, `{RollNo, Name}`, `{RollNo, Age}` |
| **Candidate Key** | A **minimal** Super Key (no proper subset is a super key). | No | `{RollNo}`, `{Email}` |
| **Primary Key** | The candidate key **chosen** by the DB designer. One per table. | **Never NULL** | `{RollNo}` |
| **Alternate Key** | Candidate keys that are NOT selected as the Primary Key. | No | `{Email}` (if RollNo is PK) |
| **Foreign Key** | An attribute in one table that references the Primary Key of another table. | Can be NULL | `DeptID` in STUDENT referencing `DeptID` in DEPARTMENT |
| **Composite Key** | A key made up of two or more attributes. | No | `{CourseID, StudentID}` in ENROLLMENT |

> [!IMPORTANT]
> **Exam Question:** "Differentiate between Super Key, Candidate Key, and Primary Key with an example."
> - **Super Key** = Any combination that gives uniqueness (can have extra attributes).
> - **Candidate Key** = Minimal super key (remove any attribute and it loses uniqueness).
> - **Primary Key** = The chosen candidate key (one per table, cannot be NULL).

### 2.3 Integrity Constraints

1. **Domain Constraint:** Every attribute value must belong to its defined domain.
2. **Entity Integrity Constraint:** The Primary Key of any relation **cannot be NULL**.
3. **Referential Integrity Constraint:** If a Foreign Key exists, its value must either:
   - Match an existing Primary Key value in the referenced table, OR
   - Be NULL (if the FK attribute allows NULLs).
4. **Key Constraint:** No two tuples can have the same value for the Primary Key.

---

## 3. Structure of Relational Databases & Relational Algebra

### 3.1 Database Schema vs. Database Instance

| Concept | Description |
| :--- | :--- |
| **Schema** | The overall design/structure of the database. Rarely changes. Like a "blueprint." |
| **Instance** | The actual data stored at a particular moment. Changes frequently. Like a "snapshot." |

### 3.2 Formal Relational Query Languages
There are two formal query languages:
1. **Relational Algebra:** Procedural — specifies a sequence of operations to compute the desired result.
2. **Relational Calculus:** Declarative — specifies what the result should look like without specifying how.
   - *Tuple Relational Calculus (TRC):* Variables range over tuples. `{t | COND(t)}`
   - *Domain Relational Calculus (DRC):* Variables range over domain values.

### 3.3 Relational Algebra — Fundamental Operations

#### 1. Selection (σ — sigma)
**Purpose:** Select specific **rows** (tuples) that satisfy a condition.
**Syntax:** $\sigma_{\text{condition}}(R)$

**Example:** Find all employees with salary > 50000:
$\sigma_{Salary > 50000}(EMPLOYEE)$

| EmpID | Name | Salary |
| :--- | :--- | :--- |
| 101 | Alice | 60000 |
| 103 | Charlie | 75000 |

#### 2. Projection (π — pi)
**Purpose:** Select specific **columns** (attributes), removing duplicates.
**Syntax:** $\pi_{\text{attributes}}(R)$

**Example:** Get only the names and salaries:
$\pi_{Name, Salary}(EMPLOYEE)$

#### 3. Union (∪)
**Purpose:** Combines all tuples from two **union-compatible** relations (same number and types of attributes).
**Syntax:** $R \cup S$

**Condition:** R and S must have the same degree (number of columns) and compatible domains.

#### 4. Set Difference (−)
**Purpose:** Tuples in R but **not** in S.
**Syntax:** $R - S$

#### 5. Cartesian Product (×)
**Purpose:** Combines every tuple of R with every tuple of S.
**Syntax:** $R \times S$

**Result:** If R has $m$ tuples and S has $n$ tuples, the result has $m \times n$ tuples.

#### 6. Rename (ρ — rho)
**Purpose:** Renames relations or attributes.
**Syntax:** $\rho_{NewName}(R)$ or $\rho_{NewName(A1, A2, ...)}(R)$

### 3.4 Relational Algebra — Additional/Derived Operations

#### 7. Intersection (∩)
Tuples present in **both** R and S.
$R \cap S = R - (R - S)$

#### 8. Join (⋈)
**Natural Join ($\bowtie$):** Combines R and S on their **common attributes**, removing duplicate columns.
$EMPLOYEE \bowtie DEPARTMENT$ (join on common attribute `DeptID`)

**Theta Join:** Join with an arbitrary condition: $R \bowtie_{\theta} S = \sigma_{\theta}(R \times S)$

**Equi-Join:** A Theta Join where the condition ($\theta$) uses only the equality operator (=).

#### 9. Division (÷)
Used for "for all" type queries.
**Example:** "Find students who have enrolled in ALL courses offered by the CS department."

> [!TIP]
> **Exam Tip on Relational Algebra:**
> - **Selection** = horizontal filter (rows).
> - **Projection** = vertical filter (columns).
> - Union, Intersection, Difference require **union compatibility**.
> - Cartesian Product produces a very large result — always filter with Selection afterwards to get a meaningful Join.

---

## 4. Database Design: The E-R Model

### 4.1 Overview of the Design Process
1. **Requirements Analysis:** Understand what data needs to be stored and how it will be used.
2. **Conceptual Design:** Create a high-level model (E-R Diagram) independent of any DBMS.
3. **Logical Design:** Convert the E-R model to a relational schema (tables).
4. **Physical Design:** Decide on storage structures, indexing, and file organization.

### 4.2 The Entity-Relationship (E-R) Model — Core Concepts

#### Entities and Entity Sets
- **Entity:** A distinguishable real-world object (e.g., a specific student "Rahul").
- **Entity Set:** A collection of similar entities sharing the same attributes (e.g., all STUDENTS).
- **Notation:** Rectangle.

#### Attributes — Types and Notations

![ER Model Symbols](./images/dbms_er_model_symbols_1773846996181.png)

| Attribute Type | Description | Notation | Example |
| :--- | :--- | :--- | :--- |
| **Simple** | Cannot be divided further. | Oval | `Age`, `Gender` |
| **Composite** | Can be divided into sub-parts. | Oval with sub-ovals | `Name` → (FirstName, LastName) |
| **Single-valued** | Has exactly one value per entity. | Oval | `DateOfBirth` |
| **Multi-valued** | Can have multiple values per entity. | **Double Oval** | `PhoneNumbers`, `Skills` |
| **Derived** | Value can be calculated from other attributes. | **Dashed Oval** | `Age` (derived from DOB) |
| **Key Attribute** | Uniquely identifies an entity. | **Underlined text** in Oval | `StudentID` |
| **Stored** | The attribute from which derived attributes are computed. | Oval | `DateOfBirth` |

#### Relationships and Relationship Sets
- **Relationship:** An association between two or more entities.
- **Relationship Set:** A set of similar relationships.
- **Notation:** Diamond.

**Relationship Degree:**
- **Unary (Degree 1):** Entity related to itself (e.g., Employee "manages" Employee).
- **Binary (Degree 2):** Between two entity sets (most common).
- **Ternary (Degree 3):** Among three entity sets.

### 4.3 Constraints in E-R Model

#### Mapping Cardinalities (Cardinality Ratios)
Describes the number of entities to which another entity can be associated.

| Cardinality | Description | Example |
| :--- | :--- | :--- |
| **One-to-One (1:1)** | One entity in A associates with at most one entity in B, and vice versa. | Person ↔ Passport |
| **One-to-Many (1:N)** | One entity in A can associate with many in B, but each in B associates with at most one in A. | Department → Employees |
| **Many-to-One (N:1)** | Many entities in A can associate with one entity in B. | Employees → Department |
| **Many-to-Many (M:N)** | Many in A can associate with many in B. | Students ↔ Courses |

#### Participation Constraints
- **Total Participation (Existence Dependency):** Every entity in the set **must** participate in at least one relationship. Shown with a **double line**.
  - *Example:* Every EMPLOYEE must work in some DEPARTMENT.
- **Partial Participation:** Some entities **may not** participate in any relationship. Shown with a **single line**.
  - *Example:* Some EMPLOYEEs may not manage any DEPARTMENT.

### 4.4 Removing Redundant Attributes in Entity Sets
When designing an E-R model, if an attribute of an entity set can be determined (derived) by the relationship it participates in, it should be removed to avoid redundancy.

**Example:** If EMPLOYEE has `DeptName` as an attribute AND there is a "works_in" relationship to DEPARTMENT (which already has `DeptName`), then `DeptName` should be **removed** from EMPLOYEE.

### 4.5 E-R Diagrams — Drawing Rules Summary

| Component | Symbol |
| :--- | :--- |
| Strong Entity | Rectangle |
| Weak Entity | **Double Rectangle** |
| Attribute | Oval |
| Key Attribute | Oval with underlined text |
| Multi-valued Attribute | **Double Oval** |
| Derived Attribute | **Dashed Oval** |
| Composite Attribute | Oval connected to sub-ovals |
| Relationship | Diamond |
| Identifying Relationship | **Double Diamond** |
| Total Participation | **Double Line** |
| Partial Participation | Single Line |

### 4.6 Weak Entity Types
A **Weak Entity** does not have a sufficient set of attributes to form a primary key on its own. It **depends** on a strong (identifying/owner) entity.

- **Partial Key (Discriminator):** The attribute that partially identifies the weak entity (shown with a **dashed underline**).
- **Identifying Relationship:** The relationship between weak and strong entity (shown as a **Double Diamond**).
- The **Primary Key of a Weak Entity** = PK of Owner Entity + Partial Key of Weak Entity.

**Example:**
- BUILDING (Strong Entity) — has `BuildingName` as PK.
- ROOM (Weak Entity) — has `RoomNumber` as partial key.
- PK of ROOM = `{BuildingName, RoomNumber}`.

### 4.7 Reduction to Relational Schemas (Step-by-Step)

This is the process of converting an ER diagram into actual database tables.

| E-R Component | Relational Schema Rule |
| :--- | :--- |
| **Strong Entity** | Create a table. All attributes become columns. Key attribute becomes PK. |
| **Weak Entity** | Create a table. PK = Owner's PK + Partial Key. Add FK referencing owner. |
| **1:1 Relationship** | Add PK of one side as FK in the other (prefer the side with total participation). |
| **1:N Relationship** | Add PK of the "1" side as a FK in the "N" side table. |
| **M:N Relationship** | Create a **new table**. Columns = PKs of both entities (composite PK) + any relationship attributes. |
| **Multi-valued Attribute** | Create a separate table with the PK of the entity + the multi-valued attribute. |
| **Composite Attribute** | Store only the simple component attributes (flatten it). |
| **Derived Attribute** | Generally NOT stored in the table (computed on the fly). |

> [!IMPORTANT]
> **Exam Question:** "Convert the following ER Diagram to Relational Schema." — Always follow the rules above systematically.

### 4.8 Entity-Relationship Design Issues

1. **Entity vs. Attribute:** Should "phone number" be an entity or an attribute? If it has its own properties (type, country code), make it an entity.
2. **Entity vs. Relationship:** If a concept involves attributes of its own (e.g., enrollment date of a student in a course), model it as a relationship with attributes, or even as an entity (Aggregation).
3. **Binary vs. n-ary Relationships:** Prefer binary relationships when possible. Use ternary only when the relationship inherently involves three entities.

### 4.9 Extended E-R Features

#### Specialization (Top-Down)
The process of defining sub-groupings (sub-classes) from an entity type based on distinguishing characteristics.
- **Example:** PERSON → {EMPLOYEE, STUDENT}
- Notation: _Triangle/ISA_ connecting the super-class to sub-classes.
- Sub-classes **inherit** all attributes of the parent.

#### Generalization (Bottom-Up)
The reverse of specialization — combining multiple entity types into a single, higher-level entity type.
- **Example:** CAR + TRUCK → VEHICLE.

#### Constraints on Specialization/Generalization:
- **Disjoint (d):** An entity can belong to **at most one** sub-class. (A person is EITHER Employee OR Student).
- **Overlapping (o):** An entity can belong to **multiple** sub-classes. (A person can be BOTH Employee AND Student).
- **Total Specialization:** Every entity in the super-class **must** belong to at least one sub-class.
- **Partial Specialization:** Some entities in the super-class **may not** belong to any sub-class.

#### Aggregation
Used when a relationship itself needs to participate in another relationship. You treat the entire relationship (along with its participating entities) as a single higher-level entity.

**Example:** "A manager monitors the works_on relationship between Employee and Project." Here, `works_on` is aggregated and `monitors` is a relationship between `Manager` and the aggregated `works_on`.

### 4.10 Alternative E-R Notations

| Notation | Description |
| :--- | :--- |
| **Chen's Notation** | Original notation (rectangles, ovals, diamonds). Most common in textbooks. |
| **Crow's Foot Notation** | Uses symbols at line ends to show cardinality (one, many). Most common in industry tools. |
| **Min-Max Notation** | Uses `(min, max)` pairs on relationship lines (e.g., `(0, *)` means partial participation, zero to many). |
| **UML Notation** | Uses class diagrams with association lines, multiplicity labels, and methods. |

### 4.11 Overview of Unified Modeling Language (UML)

| Feature | ER Diagram | UML Class Diagram |
| :--- | :--- | :--- |
| **Focus** | Data relationships only | Data (attributes) + Behavior (methods) |
| **Entities** | Rectangles | Class boxes (Name / Attributes / Methods) |
| **Relationships** | Diamonds | Lines with multiplicity labels (1, 0..*, 1..*) |
| **Inheritance** | ISA triangle | Open-arrow line pointing to parent |
| **Use Case** | Database design | Full software system modeling |

**UML Association Types:**
- **Association:** A general relationship between two classes. *(Student enrolls in Course)*
- **Aggregation:** "Has-a" relationship (part can exist without whole). *(Department has Employees)*
- **Composition:** Strong "Has-a" (part CANNOT exist without whole). *(Building has Rooms — delete Building, Rooms are gone)*

> [!TIP]
> **Exam Tip:** When asked to compare ER and UML, emphasize that **ER is data-centric** while **UML is object-oriented** (includes methods/behavior). UML is more general and can model an entire software system, not just the database.

---

## 📝 Unit 1 — Quick Revision Checklist

- [ ] DBMS vs File System (7+ differences)
- [ ] Three-Schema Architecture + Data Independence
- [ ] DDL, DML, DCL, TCL (with example commands)
- [ ] All types of Keys (Super, Candidate, Primary, Alternate, Foreign, Composite)
- [ ] Integrity Constraints (Domain, Entity, Referential, Key)
- [ ] All 6 Fundamental Relational Algebra Operations + Derived Operations
- [ ] ER Model: Entity types, Attribute types (7 types), Relationship types
- [ ] Cardinality Ratios (1:1, 1:N, N:1, M:N)
- [ ] Participation Constraints (Total vs Partial)
- [ ] Weak Entity (Partial Key, Identifying Relationship)
- [ ] ER-to-Relational Schema Conversion (all rules)
- [ ] Extended ER: Specialization, Generalization, Aggregation
- [ ] Constraints on Specialization (Disjoint/Overlapping, Total/Partial)
- [ ] ER vs UML comparison

---
*(End of Unit 1)*
