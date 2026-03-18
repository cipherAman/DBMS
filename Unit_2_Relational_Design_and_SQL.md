# DBMS Exam Preparation: Unit 2
# Relational Database Design, Normalization & SQL

---

## 1. Features of Good Relational Designs

A well-designed database should:
1. **Minimize Data Redundancy:** Avoid storing the same information in multiple places.
2. **Prevent Update Anomalies:** Ensure modifications don't cause inconsistencies.
3. **Preserve Data Integrity:** All constraints (domain, entity, referential) are maintained.
4. **Allow Lossless Decomposition:** Splitting a table and joining it back should yield the original data.

### 1.1 Problems of Bad Design (Anomalies)

Consider a poorly designed table:
**STUDENT_COURSE(SID, SName, CourseID, CourseName, Instructor, InstructorOffice)**

| Anomaly | Description | Example |
| :--- | :--- | :--- |
| **Insertion Anomaly** | Cannot insert data without other unrelated data. | Cannot add a new Course unless a Student enrolls in it. |
| **Deletion Anomaly** | Deleting data causes unintended loss of other data. | If the last student drops "DBMS," the course info (instructor, office) is also lost. |
| **Update Anomaly** | Updating one copy of data may leave other copies inconsistent. | If "Prof. Smith" changes office, you must update EVERY row where he appears. |

> [!CAUTION]
> **These anomalies occur because of REDUNDANCY.** Normalization is the systematic way to eliminate them.

---

## 2. Normalization — Normal Forms

Normalization is the process of organizing data to reduce redundancy and improve data integrity by decomposing tables based on functional dependencies.

### 2.1 Functional Dependencies (FD) — Foundation of Normalization

A **Functional Dependency (FD)** is a constraint: $X \rightarrow Y$ means "if two tuples agree on attributes $X$, they must also agree on attributes $Y$."

- $X$ is called the **Determinant**.
- $Y$ is called the **Dependent**.

**Types:**
- **Trivial FD:** $X \rightarrow Y$ where $Y \subseteq X$. Always true. (e.g., `{A, B} → A`).
- **Non-trivial FD:** $X \rightarrow Y$ where $Y \not\subseteq X$. (e.g., `StudentID → Name`).
- **Completely Non-trivial FD:** $X \rightarrow Y$ where $X \cap Y = \emptyset$.

### 2.2 Atomic Domains and First Normal Form (1NF)

**Definition:** A relation is in **1NF** if and only if:
- Every attribute contains only **atomic (indivisible)** values.
- There are **no repeating groups** or arrays.

**Example — Violates 1NF:**

| SID | Name | PhoneNumbers |
| :--- | :--- | :--- |
| 1 | Alice | 9876543210, 9123456789 |

**Fixed — In 1NF:**

| SID | Name | PhoneNumber |
| :--- | :--- | :--- |
| 1 | Alice | 9876543210 |
| 1 | Alice | 9123456789 |

### 2.3 Second Normal Form (2NF)

**Definition:** A relation is in **2NF** if:
1. It is in 1NF.
2. Every non-prime attribute is **fully functionally dependent** on the **entire** primary key (no **partial dependencies**).

**Partial Dependency:** A non-prime attribute depends on only a **part** of a composite primary key.

> [!IMPORTANT]
> **2NF is only relevant when the Primary Key is COMPOSITE.** If PK is a single attribute, 1NF automatically satisfies 2NF.

**Example — Violates 2NF:**
**Table:** `ENROLLMENT(StudentID, CourseID, StudentName, CourseName, Grade)`
- PK = `{StudentID, CourseID}`
- `StudentName` depends only on `StudentID` → **Partial Dependency!**
- `CourseName` depends only on `CourseID` → **Partial Dependency!**

**Fix (Decompose):**
- `STUDENT(StudentID, StudentName)`
- `COURSE(CourseID, CourseName)`
- `ENROLLMENT(StudentID, CourseID, Grade)`

### 2.4 Third Normal Form (3NF)

**Definition:** A relation is in **3NF** if:
1. It is in 2NF.
2. No non-prime attribute is **transitively dependent** on the primary key.

**Transitive Dependency:** $A \rightarrow B$ and $B \rightarrow C$, where B is non-prime. This means $A \rightarrow C$ transitively.

**Example — Violates 3NF:**
**Table:** `EMPLOYEE(EmpID, DeptID, DeptName, DeptHead)`
- PK = `EmpID`
- `EmpID → DeptID` and `DeptID → DeptName, DeptHead`
- `DeptName` and `DeptHead` are **transitively dependent** on `EmpID` through `DeptID`.

**Fix (Decompose):**
- `EMPLOYEE(EmpID, DeptID)`
- `DEPARTMENT(DeptID, DeptName, DeptHead)`

**Formal Definition of 3NF:**
For every non-trivial FD $X \rightarrow A$, at least one of the following holds:
- $X$ is a superkey, OR
- $A$ is a prime attribute (part of some candidate key).

### 2.5 Boyce-Codd Normal Form (BCNF)

**Definition:** A relation is in **BCNF** if:
For every non-trivial FD $X \rightarrow Y$, $X$ **must be a superkey**.

> [!IMPORTANT]
> **BCNF vs 3NF:**
> - BCNF is **stricter** than 3NF. Every BCNF relation is in 3NF, but not vice versa.
> - The difference: 3NF allows $X \rightarrow A$ if A is a prime attribute. BCNF does **not** — X must always be a superkey.
> - **BCNF may not always preserve all FDs** during decomposition. 3NF decomposition **always preserves dependencies**.

**Example — In 3NF but NOT in BCNF:**
**Table:** `TEACH(Student, Course, Instructor)`
- FDs: `{Student, Course} → Instructor` and `Instructor → Course`
- Candidate Keys: `{Student, Course}` and `{Student, Instructor}`
- `Instructor → Course`: Instructor is NOT a superkey → **Violates BCNF**.
- But `Course` is a prime attribute → **Satisfies 3NF**.

### 2.6 Comparison Table — All Normal Forms

| Normal Form | Condition | Eliminates |
| :--- | :--- | :--- |
| **1NF** | All attributes are atomic | Multi-valued/composite attributes |
| **2NF** | 1NF + No partial dependencies | Partial dependency on composite PK |
| **3NF** | 2NF + No transitive dependencies | Transitive dependencies |
| **BCNF** | Every determinant is a superkey | ALL anomalies from FDs |
| **4NF** | BCNF + No multi-valued dependencies | Multi-valued dependencies |

![Normalization Flow](./images/dbms_normalization_flow_1773847116381.png)

---

## 3. Functional Dependency Theory

### 3.1 Armstrong's Axioms (Must Memorize)
These are **sound and complete** inference rules for FDs.

| Axiom | Rule | Example |
| :--- | :--- | :--- |
| **Reflexivity** | If $Y \subseteq X$, then $X \rightarrow Y$ | `{A, B} → A` (trivial) |
| **Augmentation** | If $X \rightarrow Y$, then $XZ \rightarrow YZ$ | If `A → B`, then `AC → BC` |
| **Transitivity** | If $X \rightarrow Y$ and $Y \rightarrow Z$, then $X \rightarrow Z$ | If `A → B` and `B → C`, then `A → C` |

### 3.2 Additional Rules (Derived from Armstrong's Axioms)

| Rule | Statement | Proof |
| :--- | :--- | :--- |
| **Union** | If $X \rightarrow Y$ and $X \rightarrow Z$, then $X \rightarrow YZ$ | Augment + Transitivity |
| **Decomposition** | If $X \rightarrow YZ$, then $X \rightarrow Y$ and $X \rightarrow Z$ | Reflexivity |
| **Pseudo-Transitivity** | If $X \rightarrow Y$ and $WY \rightarrow Z$, then $WX \rightarrow Z$ | Augment X→Y to WX→WY, then Transitivity |

### 3.3 Attribute Closure ($X^+$) — Algorithm

The **closure** of a set of attributes X under a set of FDs F is the set of ALL attributes that can be functionally determined by X.

**Algorithm:**
1. Start with $X^+ = X$
2. For each FD $A \rightarrow B$ in F:
   - If $A \subseteq X^+$, then add $B$ to $X^+$
3. Repeat step 2 until no more attributes can be added.

**Example:**
- FDs: `A → B`, `B → C`, `A → D`
- Find $\{A\}^+$:
  1. $A^+ = \{A\}$
  2. `A → B`: A ⊆ {A} → $A^+ = \{A, B\}$
  3. `B → C`: B ⊆ {A, B} → $A^+ = \{A, B, C\}$
  4. `A → D`: A ⊆ {A, B, C} → $A^+ = \{A, B, C, D\}$
- **Result:** $A^+ = \{A, B, C, D\}$
- Since $A^+$ contains all attributes, **A is a Candidate Key**.

> [!TIP]
> **Exam Tip:** To check if X is a candidate key, compute $X^+$. If $X^+$ = all attributes of the relation, then X is a superkey. If no proper subset of X has this property, then X is a candidate key.

### 3.4 Canonical Cover (Minimal Cover)
A **Canonical Cover** $F_c$ of a set of FDs $F$ is a minimal equivalent set where:
1. No FD in $F_c$ has an **extraneous attribute** (on either left or right side).
2. Each left side of FDs in $F_c$ is **unique**.

**Steps to find Canonical Cover:**
1. Combine FDs with same left side using Union rule.
2. Remove extraneous attributes from the left side.
3. Remove extraneous attributes from the right side.
4. Remove any trivial FDs.

---

## 4. Algorithms for Decomposition

### 4.1 Properties of Good Decomposition

| Property | Description |
| :--- | :--- |
| **Lossless-Join** | Re-joining the decomposed tables gives back the original table (no spurious/extra tuples). **MANDATORY.** |
| **Dependency Preservation** | All original FDs can be enforced in the decomposed tables without needing to join. **DESIRABLE.** |

**Lossless-Join Test:** A decomposition of R into R1 and R2 is lossless if:
$R1 \cap R2 \rightarrow R1$ OR $R1 \cap R2 \rightarrow R2$
(The common attributes must be a superkey of at least one of the decomposed tables.)

### 4.2 BCNF Decomposition Algorithm
```
Input: Relation R, set of FDs F
While there exists a non-trivial FD X → Y that violates BCNF:
    1. Decompose R into:
       - R1 = X ∪ Y (with FDs that only involve attributes in R1)
       - R2 = R - Y + X (remaining attributes + X)
    2. Replace R with R1 and R2
    3. Repeat for each new relation
```

> [!WARNING]
> **BCNF decomposition is ALWAYS lossless but may NOT preserve all functional dependencies.**

### 4.3 3NF Decomposition (Synthesis Algorithm)
```
Input: Relation R, set of FDs F
1. Find the Canonical Cover Fc of F.
2. For each FD X → Y in Fc:
   - Create a relation Ri = X ∪ Y with PK = X.
3. If no relation contains a candidate key of R:
   - Add a relation with the candidate key attributes.
4. Remove any relation Ri that is a subset of another relation Rj.
```

> [!TIP]
> **3NF decomposition is ALWAYS lossless AND dependency-preserving.** This is why 3NF is sometimes preferred over BCNF in practice.

---

## 5. Multi-Valued Dependencies and 4NF

### 5.1 Multi-Valued Dependency (MVD)
$X \twoheadrightarrow Y$ (X multi-determines Y) means:
For a given value of X, there is a well-defined set of values for Y, and this set is **independent** of the values of other attributes $Z = R - X - Y$.

**Example — MVD Violation:**
**Table:** `EMPLOYEE_SKILLS_LANGUAGES(EmpID, Skill, Language)`

| EmpID | Skill | Language |
| :--- | :--- | :--- |
| E1 | Java | English |
| E1 | Java | Hindi |
| E1 | Python | English |
| E1 | Python | Hindi |

Here, `EmpID →→ Skill` and `EmpID →→ Language` (Skills and Languages are independent of each other).

### 5.2 Fourth Normal Form (4NF)

**Definition:** A relation is in **4NF** if:
1. It is in BCNF.
2. For every non-trivial MVD $X \twoheadrightarrow Y$, $X$ is a superkey.

**4NF Decomposition:**
Split the above table into:
- `EMPLOYEE_SKILLS(EmpID, Skill)`
- `EMPLOYEE_LANGUAGES(EmpID, Language)`

---

## 6. Database Design Process and Its Issues

### 6.1 Overall Process
1. Requirements gathering
2. Conceptual design (ER diagram)
3. Logical design (Convert ER to relational schema, normalize)
4. Physical design (Choose storage, indexing)

### 6.2 Common Issues
- **Over-normalization:** Too many small tables → excessive joins → poor performance.
- **Under-normalization:** Large tables with redundancy → anomalies.
- **Denormalization:** Intentionally introducing redundancy for **performance** (e.g., in data warehouses). This is a conscious trade-off.

---

## 7. SQL — Review, Intermediate & Advanced

### 7.1 Review of SQL (Basic)

**Data Definition Language (DDL):**
```sql
-- Create a table
CREATE TABLE STUDENT (
    SID INT PRIMARY KEY,
    Name VARCHAR(50) NOT NULL,
    Age INT CHECK (Age >= 18),
    DeptID INT,
    FOREIGN KEY (DeptID) REFERENCES DEPARTMENT(DeptID)
);

-- Modify a table
ALTER TABLE STUDENT ADD COLUMN Email VARCHAR(100);
ALTER TABLE STUDENT DROP COLUMN Age;

-- Delete a table
DROP TABLE STUDENT;
```

**Data Manipulation Language (DML):**
```sql
-- Insert
INSERT INTO STUDENT VALUES (1, 'Alice', 20, 101);

-- Update
UPDATE STUDENT SET Name = 'Bob' WHERE SID = 1;

-- Delete specific rows
DELETE FROM STUDENT WHERE SID = 1;

-- Select (Query)
SELECT Name, Age FROM STUDENT WHERE DeptID = 101 ORDER BY Name ASC;
```

> [!IMPORTANT]
> **Exam Comparison: DELETE vs TRUNCATE vs DROP**
> | Command | Type | What it does | Rollback? | WHERE clause? |
> | :--- | :--- | :--- | :--- | :--- |
> | `DELETE` | DML | Removes specific rows | ✅ Yes | ✅ Yes |
> | `TRUNCATE` | DDL | Removes ALL rows (resets table) | ❌ No | ❌ No |
> | `DROP` | DDL | Removes the entire table (structure + data) | ❌ No | ❌ No |

### 7.2 Intermediate SQL

#### Aggregate Functions
```sql
SELECT DeptID, COUNT(*) AS TotalStudents, AVG(Age) AS AvgAge
FROM STUDENT
GROUP BY DeptID
HAVING COUNT(*) > 5;
```

| Function | Description |
| :--- | :--- |
| `COUNT(*)` | Number of rows |
| `SUM(col)` | Total of a numeric column |
| `AVG(col)` | Average value |
| `MAX(col)` | Maximum value |
| `MIN(col)` | Minimum value |

#### Joins

![SQL Joins Venn Diagram](./images/dbms_joins_venn_diagram_1773847094670.png)

```sql
-- Inner Join (only matching rows)
SELECT S.Name, D.DeptName
FROM STUDENT S
INNER JOIN DEPARTMENT D ON S.DeptID = D.DeptID;

-- Left Outer Join (all from left + matching from right)
SELECT S.Name, D.DeptName
FROM STUDENT S
LEFT JOIN DEPARTMENT D ON S.DeptID = D.DeptID;

-- Right Outer Join (all from right + matching from left)
SELECT S.Name, D.DeptName
FROM STUDENT S
RIGHT JOIN DEPARTMENT D ON S.DeptID = D.DeptID;

-- Full Outer Join (all from both)
SELECT S.Name, D.DeptName
FROM STUDENT S
FULL OUTER JOIN DEPARTMENT D ON S.DeptID = D.DeptID;
```

#### Subqueries (Nested Queries)
```sql
-- Uncorrelated Subquery (runs once)
SELECT Name FROM STUDENT
WHERE DeptID = (SELECT DeptID FROM DEPARTMENT WHERE DeptName = 'CS');

-- Correlated Subquery (runs once per outer row)
SELECT S.Name FROM STUDENT S
WHERE S.Age > (SELECT AVG(Age) FROM STUDENT S2 WHERE S2.DeptID = S.DeptID);
```

#### Views
A virtual table based on a SELECT query. Does not store data physically.
```sql
CREATE VIEW CS_STUDENTS AS
SELECT SID, Name FROM STUDENT WHERE DeptID = 101;

-- Query the view like a table
SELECT * FROM CS_STUDENTS;
```

#### Integrity Constraints in SQL
```sql
CREATE TABLE EMPLOYEE (
    EmpID INT PRIMARY KEY,                  -- Entity Integrity
    Name VARCHAR(50) NOT NULL,              -- Not Null Constraint
    Email VARCHAR(100) UNIQUE,              -- Uniqueness
    Age INT CHECK (Age >= 18 AND Age <= 65), -- Domain Constraint
    DeptID INT DEFAULT 1,                   -- Default Value
    FOREIGN KEY (DeptID) REFERENCES DEPARTMENT(DeptID)
        ON DELETE CASCADE                   -- Referential Integrity Action
        ON UPDATE SET NULL
);
```

**Referential Actions (ON DELETE / ON UPDATE):**

| Action | Behavior |
| :--- | :--- |
| `CASCADE` | Automatically delete/update matching rows in child table. |
| `SET NULL` | Set FK to NULL in child table. |
| `SET DEFAULT` | Set FK to default value. |
| `RESTRICT` / `NO ACTION` | Prevent the delete/update if child rows exist. |

### 7.3 Advanced SQL

#### Triggers
Automatically execute a block of SQL when a specific event occurs.
```sql
CREATE TRIGGER salary_check
BEFORE INSERT ON EMPLOYEE
FOR EACH ROW
BEGIN
    IF NEW.Salary < 0 THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Salary cannot be negative';
    END IF;
END;
```

#### Stored Procedures & Functions
```sql
-- Stored Procedure
CREATE PROCEDURE GetStudentsByDept(IN dept_id INT)
BEGIN
    SELECT * FROM STUDENT WHERE DeptID = dept_id;
END;

CALL GetStudentsByDept(101);
```

#### Window Functions (Ranking)
```sql
-- Rank students by age within each department
SELECT Name, DeptID, Age,
    RANK() OVER (PARTITION BY DeptID ORDER BY Age DESC) AS AgeRank,
    DENSE_RANK() OVER (PARTITION BY DeptID ORDER BY Age DESC) AS DenseRank,
    ROW_NUMBER() OVER (PARTITION BY DeptID ORDER BY Age DESC) AS RowNum
FROM STUDENT;
```

| Function | Behavior for Ties |
| :--- | :--- |
| `RANK()` | Skips ranks after ties (1, 1, 3, 4...) |
| `DENSE_RANK()` | Does NOT skip (1, 1, 2, 3...) |
| `ROW_NUMBER()` | Always unique (1, 2, 3, 4...) |

#### Authorization (DCL)
```sql
-- Grant permissions
GRANT SELECT, INSERT ON STUDENT TO user1;

-- Revoke permissions
REVOKE INSERT ON STUDENT FROM user1;
```

---

## 📝 Unit 2 — Quick Revision Checklist

- [ ] All 3 Anomalies (Insertion, Deletion, Update) with examples
- [ ] Functional Dependencies (Trivial, Non-trivial, definitions)
- [ ] 1NF through BCNF (definitions, examples, how to fix violations)
- [ ] Difference between 3NF and BCNF
- [ ] Armstrong's Axioms (3 primary + 3 derived rules)
- [ ] Attribute Closure algorithm with worked example
- [ ] Canonical Cover (steps to compute)
- [ ] Lossless-Join condition and Dependency Preservation
- [ ] BCNF Decomposition Algorithm
- [ ] 3NF Synthesis Algorithm
- [ ] Multi-valued Dependencies and 4NF
- [ ] DELETE vs TRUNCATE vs DROP
- [ ] All 4 types of Joins with SQL examples
- [ ] Subqueries (Correlated vs Uncorrelated)
- [ ] Views, Triggers, Stored Procedures
- [ ] Window Functions (RANK, DENSE_RANK, ROW_NUMBER)
- [ ] Referential Actions (CASCADE, SET NULL, RESTRICT)

---
*(End of Unit 2)*
