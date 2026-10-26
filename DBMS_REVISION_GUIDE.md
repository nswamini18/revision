# Database Management Systems — Complete Revision Guide

> A single, integrated revision resource for college examinations, technical interviews, placements and long-term reference. It merges a personal Word revision document with a full set of subject notes (PDF) into one learning sequence.

## Purpose of This Document

This guide combines two sources into one coherent resource:

- **Personal revision document (Word)** — interview-focused explanations, worked examples, workflows and flowcharts.
- **Complete subject notes (PDF, 49 pages)** — the broader syllabus: DBMS architecture, ER model, relational model, SQL, normalisation, transactions, recovery, indexing, NoSQL, database types, clustering, partitioning, sharding, scaling patterns, CAP theorem and master–slave replication.

Overlapping topics are merged into one explanation; distinct examples from both sources are kept.

## How to Use This Guide

| Goal | Where to go |
| --- | --- |
| Last-minute revision | [Part X — Quick Revision and Interview Preparation](#part-x--quick-revision-and-interview-preparation) |
| Learning a topic properly | Read the matching Part in order (I → IX) |
| Interview answers | Look for **Interview takeaway** boxes in each section, then Part X |
| Solving normalisation problems | [Part IV](#part-iv--functional-dependencies-and-normalization) |
| Checking what is *not* covered | [Appendix — Topics Not Covered by the Sources](#appendix--topics-not-covered-by-the-sources) |

### Source Tags and Notation

| Tag | Meaning |
| --- | --- |
| **[W]** | Content from the Word revision document |
| **[P: LEC-n]** | Content from the PDF notes (lecture number given) |
| **Added clarification** | A short explanation added to make source material understandable. **Not** from either source. |
| **Review note Dn** | A discrepancy, ambiguity or possible error in the sources. Details are in `SOURCE_COVERAGE_REPORT.md` (item Dn). |
| **Gap** | A topic that neither source covers |

> **Important:** SQL examples follow the **MySQL** dialect used in the PDF. Where a source example had a syntax problem, the corrected version is shown with a note.

## Table of Contents

- [Part I — DBMS Fundamentals](#part-i--dbms-fundamentals)
  - [1.1 Data and Information](#11-data-and-information)
  - [1.2 Database and DBMS](#12-database-and-dbms)
  - [1.3 DBMS vs File System](#13-dbms-vs-file-system)
  - [1.4 Three-Schema Architecture (View of Data)](#14-three-schema-architecture-view-of-data)
  - [1.5 Schema vs Instance](#15-schema-vs-instance)
  - [1.6 Data Independence](#16-data-independence)
  - [1.7 Data Models](#17-data-models)
  - [1.8 Database Languages (Concepts)](#18-database-languages-concepts)
  - [1.9 Accessing a Database from Application Programs](#19-accessing-a-database-from-application-programs)
  - [1.10 Database Administrator (DBA)](#110-database-administrator-dba)
  - [1.11 DBMS Application Architectures (T1, T2, T3)](#111-dbms-application-architectures-t1-t2-t3)
- [Part II — ER Model and Relational Model](#part-ii--er-model-and-relational-model)
  - [2.1 Entity-Relationship (ER) Model](#21-entity-relationship-er-model)
  - [2.2 Attributes](#22-attributes)
  - [2.3 Relationships](#23-relationships)
  - [2.4 ER Diagram Notation](#24-er-diagram-notation)
  - [2.5 Extended ER Features](#25-extended-er-features)
  - [2.6 ER-to-Relational Mapping](#26-er-to-relational-mapping)
  - [2.7 Relational Model — Terminology](#27-relational-model--terminology)
  - [2.8 Keys](#28-keys)
  - [2.9 Integrity Constraints](#29-integrity-constraints)
- [Part III — SQL and Relational Operations](#part-iii--sql-and-relational-operations)
  - [3.1 SQL, RDBMS and MySQL](#31-sql-rdbms-and-mysql)
  - [3.2 SQL Data Types](#32-sql-data-types)
  - [3.3 SQL Command Categories](#33-sql-command-categories)
  - [3.4 Managing Databases (DDL)](#34-managing-databases-ddl)
  - [3.5 SELECT Queries and Filtering (DQL)](#35-select-queries-and-filtering-dql)
  - [3.6 Aggregation: GROUP BY and HAVING](#36-aggregation-group-by-and-having)
  - [3.7 Joins](#37-joins)
  - [3.8 Constraints (DDL)](#38-constraints-ddl)
  - [3.9 ALTER Operations](#39-alter-operations)
  - [3.10 DML: INSERT, UPDATE, DELETE, REPLACE](#310-dml-insert-update-delete-replace)
  - [3.11 DELETE vs TRUNCATE vs DROP](#311-delete-vs-truncate-vs-drop)
  - [3.12 Set Operations](#312-set-operations)
  - [3.13 Subqueries](#313-subqueries)
  - [3.14 Views (pointer)](#314-views-pointer)
- [Part IV — Functional Dependencies and Normalization](#part-iv--functional-dependencies-and-normalization)
  - [4.1 Functional Dependencies (FDs)](#41-functional-dependencies-fds)
  - [4.2 Why Normalise? Anomalies](#42-why-normalise-anomalies)
  - [4.3 First Normal Form (1NF)](#43-first-normal-form-1nf)
  - [4.4 Second Normal Form (2NF)](#44-second-normal-form-2nf)
  - [4.5 Third Normal Form (3NF)](#45-third-normal-form-3nf)
  - [4.6 Boyce–Codd Normal Form (BCNF)](#46-boycecodd-normal-form-bcnf)
  - [4.7 Normalisation Decision Flow](#47-normalisation-decision-flow)
  - [4.8 Quick Comparison of the Normal Forms](#48-quick-comparison-of-the-normal-forms)
- [Part V — Transactions and ACID Properties](#part-v--transactions-and-acid-properties)
  - [5.1 What Is a Transaction?](#51-what-is-a-transaction)
  - [5.2 ACID Properties](#52-acid-properties)
  - [5.3 Transaction States](#53-transaction-states)
  - [5.4 COMMIT, ROLLBACK and SAVEPOINT](#54-commit-rollback-and-savepoint)
  - [5.5 Implementing Atomicity and Durability (Recovery)](#55-implementing-atomicity-and-durability-recovery)
- [Part VI — Concurrency Control and Serializability](#part-vi--concurrency-control-and-serializability)
  - [6.1 Roadmap of Concurrency Topics](#61-roadmap-of-concurrency-topics)
  - [6.2 Concurrency Problems (Anomalies)](#62-concurrency-problems-anomalies)
  - [6.3 Isolation Levels](#63-isolation-levels)
  - [6.4 Concurrency-Control Mechanisms](#64-concurrency-control-mechanisms)
  - [6.5 Deadlock](#65-deadlock)
- [Part VII — Indexing and Query Performance](#part-vii--indexing-and-query-performance)
  - [7.1 Why Indexing?](#71-why-indexing)
  - [7.2 Primary (Clustering) Index](#72-primary-clustering-index)
  - [7.3 Secondary (Non-Clustering) Index](#73-secondary-non-clustering-index)
  - [7.4 Clustered vs Non-Clustered Index](#74-clustered-vs-non-clustered-index)
  - [7.5 Composite Index and Column Order](#75-composite-index-and-column-order)
  - [7.6 When Indexes Help and When They Hurt](#76-when-indexes-help-and-when-they-hurt)
  - [7.7 Query Optimisation](#77-query-optimisation)
  - [7.8 Connection Pooling](#78-connection-pooling)
  - [7.9 Caching](#79-caching)
  - [7.10 Normalisation vs Denormalisation](#710-normalisation-vs-denormalisation)
- [Part VIII — Scaling and Distributed Databases](#part-viii--scaling-and-distributed-databases)
  - [8.1 Vertical vs Horizontal Scaling](#81-vertical-vs-horizontal-scaling)
  - [8.2 Replication and Primary–Replica (Master–Slave) Databases](#82-replication-and-primaryreplica-masterslave-databases)
  - [8.3 Clustering and High Availability](#83-clustering-and-high-availability)
  - [8.4 Partitioning](#84-partitioning)
  - [8.5 Sharding](#85-sharding)
  - [8.6 Distributed Databases](#86-distributed-databases)
  - [8.7 Replication vs Clustering vs Partitioning vs Sharding](#87-replication-vs-clustering-vs-partitioning-vs-sharding)
  - [8.8 Database Scaling Patterns (Step by Step)](#88-database-scaling-patterns-step-by-step)
- [Part IX — Advanced DBMS Concepts](#part-ix--advanced-dbms-concepts)
  - [9.1 Types of Databases](#91-types-of-databases)
  - [9.2 NoSQL Databases](#92-nosql-databases)
  - [9.3 Views](#93-views)
  - [9.4 CAP Theorem](#94-cap-theorem)
  - [9.5 Stored Procedures and Functions](#95-stored-procedures-and-functions)
  - [9.6 Triggers](#96-triggers)
  - [9.7 SQL Injection](#97-sql-injection)
  - [9.8 OLTP vs OLAP](#98-oltp-vs-olap)
  - [9.9 Row-Oriented vs Column-Oriented Storage](#99-row-oriented-vs-column-oriented-storage)
- [Part X — Quick Revision and Interview Preparation](#part-x--quick-revision-and-interview-preparation)
  - [10.1 Important Definitions](#101-important-definitions)
  - [10.2 Frequently Confused Concepts](#102-frequently-confused-concepts)
  - [10.3 Key Rules and Conditions](#103-key-rules-and-conditions)
  - [10.4 Important SQL Syntax](#104-important-sql-syntax)
  - [10.5 Essential Notation](#105-essential-notation)
  - [10.6 Common Mistakes and Misconceptions](#106-common-mistakes-and-misconceptions)
  - [10.7 Interview-Ready Explanations](#107-interview-ready-explanations)
  - [10.8 Scenario-Based Questions and Answers](#108-scenario-based-questions-and-answers)
  - [10.9 Final Revision Checklist](#109-final-revision-checklist)
- [Appendix — Topics Not Covered by the Sources](#appendix--topics-not-covered-by-the-sources)

---

## Part I — DBMS Fundamentals

### 1.1 Data and Information

*Source: [P: LEC-1]*

**Data** is a collection of raw, unorganised facts and details such as text, observations, figures, symbols and descriptions of things. Data has no specific purpose or significance by itself and has no meaning unless processed. In computers it is measured in bits and bytes.

| Type of data | Form | Examples |
| --- | --- | --- |
| Quantitative | Numerical | Weight, volume, cost of an item |
| Qualitative | Descriptive, not numerical | Name, gender, hair colour of a person |

**Information** is processed, organised and structured data. It provides the context of the data and enables decision making. It is extracted from data by analysing and interpreting it.

**Example (from the notes):** data about all the people in a locality is just data. After analysis you conclude "there are 100 senior citizens", "the sex ratio is 1.1", "newborn babies are 100" — these are information.

| Data | Information |
| --- | --- |
| Collection of facts | Puts those facts into context |
| Raw and unorganised | Organised |
| Individual points, sometimes unrelated | Maps the data to give the big-picture view |
| Meaningless on its own | Meaningful once analysed and interpreted |
| Does not depend on information | Depends on data |
| Typically graphs, numbers, figures, statistics | Typically words, language, thoughts, ideas |
| Not sufficient for decision making | Decisions can be made from it |

**Interview takeaway:** *Data is raw facts; information is data that has been processed and put in context so decisions can be made.*

### 1.2 Database and DBMS

*Source: [W] + [P: LEC-1]*

- **Database:** an electronic place/system where data is stored so that it can be easily accessed, managed and updated.
- **DBMS (Database Management System):** a collection of interrelated data and a set of programs to access that data. Its primary goal is to store and retrieve database information in a way that is **convenient and efficient**.
- A DBMS lets users **store, retrieve, insert, update and delete** data while maintaining **consistency, security, integrity and controlled access** for multiple users **[W]**.

```mermaid
flowchart LR
    DB[("Database")] --> DBMS(("DBMS"))
    DBMS -- "API" --> A1["App"]
    DBMS -- "API" --> U["User"]
    DBMS -- "API" --> A2["App"]
```

*How to read it:* applications and users never touch the stored data directly; they go through the DBMS using an API.

### 1.3 DBMS vs File System

*Source: [P: LEC-1]*

File-processing systems have seven major disadvantages. **The same seven points are the advantages of a DBMS** — they are the answer to "Why use a DBMS?".

| # | File-system problem | Meaning *(Added clarification — standard textbook sense)* |
| --- | --- | --- |
| 1 | Data redundancy and inconsistency | Same data is duplicated across files and copies can disagree |
| 2 | Difficulty in accessing data | A new kind of query needs a new program |
| 3 | Data isolation | Data is scattered across files/formats |
| 4 | Integrity problems | Constraints are buried in application code |
| 5 | Atomicity problems | A failure mid-operation can leave partial updates |
| 6 | Concurrent-access anomalies | Simultaneous users can interfere with each other's updates |
| 7 | Security problems | Hard to enforce per-user access rules |

### 1.4 Three-Schema Architecture (View of Data)

*Source: [W] + [P: LEC-2]*

**Definition:** The major purpose of a DBMS is to give users an **abstract view** of data — the system hides details of how data is stored and maintained. Abstraction is applied through several levels.

**Main objective:** let multiple users access the same data with a personalised view while the underlying data is stored only once.

| Level | Also called | What it describes | Schema | Main users / goal |
| --- | --- | --- | --- | --- |
| Physical | Internal level (lowest) | **How** data is stored: low-level data structures, storage allocation (N-ary tree etc.), compression, encryption, indexing | Physical schema | Handled mainly by the DBMS engine. Goal: algorithms for efficient access |
| Logical | Conceptual level | **What** data is stored and **what relationships** exist: tables, attributes, relationships, constraints | Conceptual schema | DBAs and developers. Goal: ease of use. Users here need not know physical structures |
| View | External level (highest) | The part of the database a particular user group is interested in; hides the rest | View schemas (also called **subschemas**) | End users. Also acts as a **security** mechanism |

```mermaid
flowchart TD
    E1["External level<br/>(view for user group 1)"] <-->|"external / conceptual mapping"| C["Conceptual level<br/>(logical schema)"]
    E2["External level<br/>(view for user group 2)"] <-->|"external / conceptual mapping"| C
    C <-->|"conceptual / internal mapping"| I["Internal level<br/>(physical schema)"]
    I --> D[("Database")]
```

*How to read it:* each user group sees its own external view; mappings translate between levels, so only the internal level touches the stored database.

**Interview takeaway:** *Three-schema architecture separates what users see (view), what the database logically contains (conceptual) and how it is physically stored (internal), so each can change without breaking the others.*

### 1.5 Schema vs Instance

*Source: [W] + [P: LEC-2]*

| | Schema | Instance |
| --- | --- | --- |
| Meaning | Overall design / blueprint of the database: table names, columns, data types, relationships, constraints | The information actually stored in the database at a particular moment |
| Changes | Rarely | Frequently (insert / update / delete) |
| Programming analogy **[P]** | Variable declarations (with type) in a program | The values held in those variables at an instant |

- Three kinds of schema: **physical schema**, **logical schema**, and several **view schemas** (subschemas).
- The logical schema is the most important in terms of its effect on application programs, because programmers build applications using it **[P]**.

### 1.6 Data Independence

*Source: [W] + [P: LEC-2]*

**Definition:** changes at one level of the database should not affect the higher levels or the application programs.

| Type | Statement | Example *(Interview gold)* **[W]** |
| --- | --- | --- |
| Physical data independence | Changes to physical storage (indexes, file organisation, compression, encryption, storage allocation) do not affect the logical schema or applications | Adding a B-tree index to the Student table: queries get faster but table design and application code are unchanged |
| Logical data independence | Changes to the logical schema (adding an attribute, splitting a table, modifying relationships) do not affect external views or user applications | Adding an `Email` column to Student, or splitting `Address` into Street, City, PIN: user views can remain the same |

> **Important distinction [W]:** physical data independence is **easier** to achieve than logical data independence, because storage changes are usually hidden by the DBMS, while logical changes can affect views and applications.

### 1.7 Data Models

*Source: [P: LEC-2]*

A **data model** is a collection of conceptual tools for describing **data, data relationships, data semantics and consistency constraints**. It provides a way to describe the design of a database at the logical level. Examples: ER model, relational model, object-oriented model, object-relational model.

### 1.8 Database Languages (Concepts)

*Source: [P: LEC-2]*

- **DDL (Data Definition Language)** specifies the database schema. Consistency constraints are specified here and are checked every time the database is updated.
- **DML (Data Manipulation Language)** expresses queries and updates: retrieval, insertion, deletion and updating. The **query language** is the part of DML that requests retrieval of information.
- In practice both are features of a single language, e.g. SQL.

Command-level detail (DDL/DML/DQL/DCL/TCL) is in [Part III](#part-iii--sql-and-relational-operations).

### 1.9 Accessing a Database from Application Programs

*Source: [P: LEC-2]*

Applications written in host languages (C/C++, Java) interact with the database by executing DML/DDL statements through an API, e.g. a banking module generating payrolls. Two standard APIs:

- **ODBC** (Open Database Connectivity) — Microsoft, for "C".
- **JDBC** (Java Database Connectivity) — for Java.

### 1.10 Database Administrator (DBA)

*Source: [P: LEC-2]*

The DBA has **central control** of both the data and the programs that access it.

- Schema definition
- Storage structure and access methods
- Schema and physical-organisation modifications
- Authorisation control
- Routine maintenance: periodic backups, security patches, upgrades

> **Gap:** a formal classification of database *users* (naive users, application programmers, sophisticated users, etc.) is not in either source. The sources mention only end users (view level), application programmers (logical schema) and the DBA.

### 1.11 DBMS Application Architectures (T1, T2, T3)

*Source: [P: LEC-2]*

| Architecture | Description |
| --- | --- |
| **T1 (single tier)** | Client, server and database all on the same machine |
| **T2 (two tier)** | App is split into 2 components. The client invokes DB functionality on the server through query-language statements. APIs such as ODBC and JDBC connect client and server |
| **T3 (three tier)** | App is split into 3 logical components. The client is only a front end with no direct DB calls; it talks to an **application server**, which talks to the database. **Business logic** lives in the app server. Best suited to WWW applications |

**Advantages of T3:** **scalability** (distributed application servers), **data integrity** (the app server is a middle layer that minimises chances of corruption), **security** (the client cannot access the DB directly).

```mermaid
flowchart TD
    subgraph two["Two-tier architecture"]
        U2["user"] --- AP["application"]
        AP ---|"network"| DS2[("database system")]
    end
    subgraph three["Three-tier architecture"]
        U3["user"] --- AC["application client"]
        AC ---|"network"| AS["application server"]
        AS --- DS3[("database system")]
    end
```

*How to read it:* in two-tier the application talks to the database over the network; in three-tier an application server sits between client and database.

---

## Part II — ER Model and Relational Model

### 2.1 Entity-Relationship (ER) Model

*Source: [W] + [P: LEC-3]*

**Definition:** the ER model is a high-level data model based on a perception of the real world as a collection of basic objects called **entities** and of **relationships** among them. Its graphical form, the **ER diagram**, acts as a **blueprint** of the database.

| Term | Meaning |
| --- | --- |
| **Entity** | A "thing" or "object" in the real world that is distinguishable from all other objects and can be uniquely identified (by a primary attribute / primary key). Example: Swamini with Student ID 101 is one entity **[W]**; each student in a college is an entity **[P]** |
| **Entity set** | A set of entities of the **same type** sharing the same properties/attributes. Example: the Student entity set; customers of a bank |
| **Strong entity** | Can be uniquely identified on its own |
| **Weak entity** | Cannot be uniquely identified by its own attributes (no sufficient attributes for a key); **depends on a strong (owner) entity for existence** |

**Weak-entity example [P]:** Loan is a strong entity; Payment is weak because instalments are a sequential number counter generated separately for each loan.

### 2.2 Attributes

*Source: [W] + [P: LEC-3]*

An entity is represented by a set of attributes; each entity has a value for each attribute. Every attribute has a set of permitted values called its **domain** (value set). Example attributes of a Student entity: Student_ID, Name, Standard, Course, Batch, Contact number, Address.

| Type | Meaning | Examples |
| --- | --- | --- |
| **Simple** | Cannot be divided further | Account number, Student ID, Roll number |
| **Composite** | Can be divided into sub-attributes; lets users refer to the whole or just a part | Name → first, middle, last; Address → street, city, state, PIN |
| **Single-valued** | Only one value per entity | Student ID, loan number |
| **Multi-valued** | More than one value per entity; upper/lower limits may be applied | Phone numbers, email IDs, nominee names, dependent names |
| **Derived** | Value can be derived from other attributes | Age (from date of birth), loan-age, membership-period |

**NULL value [P]:** an attribute is NULL when an entity has no value for it. It can mean:

- **Not applicable** — the value does not exist (a person with no middle name).
- **Unknown** — either *missing* (a customer's name must exist but is not recorded) or *not known yet* (an employee's salary).

### 2.3 Relationships

*Source: [W] + [P: LEC-3]*

A **relationship** is an association among two or more entities (Person has Vehicle, Parent has Child, Customer borrows Loan).

- **Strong relationship:** between two independent entities.
- **Weak (identifying) relationship:** between a weak entity and its owner/strong entity, e.g. Loan ⟨instalment-payments⟩ Payment.

#### Degree of a relationship

Number of entity sets participating.

| Degree | Participants | Example |
| --- | --- | --- |
| Unary | 1 entity set | An employee manages another employee |
| Binary (most common) | 2 | A student takes/enrols in a course |
| Ternary | 3 | Employee works-on branch and job **[P]**; a doctor treats a patient in a hospital **[W]** |

#### Mapping cardinality (cardinality ratio)

The number of entities to which another entity can be associated via a relationship.

| Cardinality | Meaning | Examples |
| --- | --- | --- |
| **1:1** | An entity in A is associated with at most one entity in B and vice versa | Citizen ↔ Aadhaar card **[P]**; Person ↔ Passport **[W]** |
| **1:N** | An entity in A is associated with N entities in B; an entity in B with at most one in A | Citizen → Vehicle **[P]**; Department → Employees **[W]** |
| **N:1** | An entity in A is associated with at most one in B; an entity in B with N in A | Course taken by Professor **[P]**; Employees → Department **[W]** |
| **M:N** | Many on both sides | Customer buys Product, Student attends Course **[P]**; Students ↔ Courses **[W]** |

> **Important distinction:** *Degree* = number of participating entity sets. *Mapping cardinality* = how many entities of one set relate to entities of the other.

#### Participation constraints

Also called the **minimum cardinality constraint**.

| Type | Meaning | Notation |
| --- | --- | --- |
| **Partial participation** | Not every entity takes part in the relationship | Single line |
| **Total participation** | Every entity must take part in at least one relationship instance | Double line |

**Example:** in a bank, Customer *borrows* Loan — Loan has **total** participation (a loan cannot exist without a customer); Customer has **partial** participation. A weak entity always has total participation; a strong entity need not.

### 2.4 ER Diagram Notation

*Source: [P: LEC-3] (symbol sheet)*

| Symbol | Represents |
| --- | --- |
| Rectangle | Entity |
| Double rectangle | Weak entity |
| Ellipse | Attribute |
| Double ellipse | Multi-valued attribute |
| Ellipse with underlined name | Primary key attribute |
| Ellipse with dotted underline | Weak key (partial discriminator) attribute |
| Dashed ellipse | Derived attribute |
| Diamond | Relationship |
| Double diamond | Weak (identifying) relationship |
| Double line from entity to relationship | Total participation |
| Triangle | "is-a" (specialisation/generalisation) — see [2.5](#25-extended-er-features) |

> **Added illustration (not in sources):** the Customer–Loan–Payment examples above drawn as a Mermaid `erDiagram`. Mermaid cannot draw Chen-style double lines, so total/partial participation is shown with crow's-foot minimums (`|` = at least one, `o` = zero).

```mermaid
erDiagram
    CUSTOMER }|--o{ LOAN : "borrows"
    LOAN ||--o{ PAYMENT : "instalment-payments"
    LOAN {
        string loan_number PK
    }
    PAYMENT {
        string loan_number PK, FK
        int instalment_no PK "partial discriminator"
    }
    CUSTOMER {
        string customer_id PK
    }
```

*How to read it:* every loan has at least one customer (total participation of Loan); a customer may have zero or more loans (partial). Payment cannot exist without its Loan, and its key is the loan's key plus the instalment number.

### 2.5 Extended ER Features

*Source: [W] + [P: LEC-4]*

Basic ER features can model most databases; as complexity grows, extended features refine the schema.

| Feature | Direction | Meaning | Example | Why |
| --- | --- | --- | --- | --- |
| **Specialisation** | Top-down | Split an entity set into sub-entity sets by functionality, speciality, features. Superclass → subclasses with an **"is-a"** relationship (triangle) | Person → Customer, Student, Employee | Some attributes apply only to a few entities; shows distinctive features of sub-entities; refines the blueprint |
| **Generalisation** | Bottom-up | Reverse of specialisation: combine entities with overlapping properties into a new generalised superclass | Car, Jeep, Bus → Vehicle | Simpler, more refined DB; common attributes not repeated |
| **Aggregation** | — | Treat a **relationship** as a higher-level (abstract) entity so relationships among relationships can be shown | — | Avoids redundancy by aggregating a relationship as an entity set |

- **Attribute inheritance:** attributes of the higher-level entity set are inherited by lower-level sets (Customer and Employee inherit Person's attributes). Applies to both specialisation and generalisation.
- **Participation inheritance:** if a parent entity set participates in a relationship, its child entity sets also participate.

```mermaid
flowchart TD
    P["Person (superclass)"] -->|"is-a"| C["Customer"]
    P -->|"is-a"| S["Student"]
    P -->|"is-a"| E["Employee"]
    V["Vehicle (generalised superclass)"] -->|"is-a"| CA["Car"]
    V -->|"is-a"| J["Jeep"]
    V -->|"is-a"| B["Bus"]
```

*How to read it:* going **down** the arrows is specialisation (top-down); going **up** from Car/Jeep/Bus to Vehicle is generalisation (bottom-up).

### 2.6 ER-to-Relational Mapping

*Source: [P: LEC-8]*

ER and relational models are both abstract logical representations of real-world enterprises with similar design principles, so an ER design can be converted into a relational design (tables).

| ER element | Relational representation |
| --- | --- |
| **Strong entity** | Own table; attributes become columns; entity PK becomes the table's PK; FKs are added to establish relationships |
| **Weak entity** | Table with all the entity's attributes; the PK of the corresponding strong entity is added as an **FK**; table PK = composite **{FK + partial discriminator}** |
| **Single-valued attribute** | A column |
| **Composite attribute** | Each component becomes its own column in the original table; the composite itself is ignored (e.g. Address → `address_street_name`, `address_house_no`) |
| **Multi-valued attribute** | A **new table** named after the attribute; the entity's PK is its FK; includes a column for the attribute value; PK = {FK + multi-valued attribute} |
| **Derived attribute** | Not stored in tables |
| **Generalisation** | Two methods — see below |
| **Aggregation** | Table for the relationship set with the PKs of the entity set and of the aggregated set's entities, plus any descriptive attribute of the relationship |

**Multi-valued example:** Employee has multi-valued `dependent-name` → new table `dependent_name(emp_id, dname)`, PK `{emp_id, dname}`, FK `{emp_id}`.

#### Generalisation mapping (Banking: Account → Savings, Current)

**Method 1** — a table for the higher-level set, plus one table per lower-level set holding that set's own attributes and the higher-level PK:

| Table | Columns |
| --- | --- |
| `account` | **account_number**, balance |
| `savings_account` | **account_number**, interest_rate, daily_withdrawal_limit |
| `current_account` | **account_number**, overdraft_amount, per_transaction_charges |

**Method 2** — usable only if the generalisation is **disjoint and complete** (no entity belongs to two lower-level sets, and every higher-level entity belongs to one). No table for the higher-level set; each lower-level table includes all attributes of both:

| Table | Columns |
| --- | --- |
| `savings_account` | **account_number**, balance, interest_rate, daily_withdrawal_limit |
| `current_account` | **account_number**, balance, overdraft_amount, per_transaction_charges |

> **Drawbacks of Method 2 [P]:** with an *overlapping* generalisation, values such as `balance` get stored twice unnecessarily. If the generalisation is *not complete* (some accounts are neither savings nor current), those accounts cannot be represented.

> **Gap:** mapping of ordinary relationship sets (1:1, 1:N, M:N) to tables is not detailed in the sources beyond "FKs are added to establish relationships". *Added clarification:* a many-to-many relationship is normally given its own table containing the PKs of both participating entity sets.

### 2.7 Relational Model — Terminology

*Source: [W] + [P: LEC-7]*

**Definition:** the relational model organises data as **relations (tables)** of rows and columns; each table has a unique name; tables are connected using keys. A row represents a relationship among a set of values.

| Term | Meaning | Example |
| --- | --- | --- |
| **Relation** | The complete table | `Student` |
| **Tuple** | One row / one record | `(101, Swamini, ENTC)` |
| **Attribute** | One column | `ID`, `Name`, `Branch` |
| **Domain** | Permitted values of an attribute | CGPA between 0 and 10 |
| **Relation schema** | Name of the relation plus all its attributes (design/structure) | `Student(ID, Name, Branch)` |
| **Degree** | Number of attributes (columns) | 3 |
| **Cardinality** | Number of tuples (rows) | Number of students |

Common RDBMS products: Oracle, IBM, MySQL, MS Access (also MS SQL Server, PostgreSQL in other notes).

**Properties of a relation [P]:** relation names are distinct; values are atomic (not further divisible); attribute names are unique within a relation; every tuple is unique; the order of rows and columns has no significance; tables must obey integrity constraints.

### 2.8 Keys

*Source: [W] + [P: LEC-7]*

| Key | Definition |
| --- | --- |
| **Super key (SK)** | Any combination of attributes that uniquely identifies each tuple. May contain extra attributes |
| **Candidate key (CK)** | A **minimal** super key — no attribute can be removed and still identify tuples uniquely. Its value must not be NULL |
| **Primary key (PK)** | The candidate key chosen to identify tuples; unique and NOT NULL. The notes describe it as the one with the fewest attributes |
| **Alternate key (AK)** | All candidate keys except the primary key |
| **Foreign key (FK)** | Attribute(s) in relation r1 that are the PK of another relation r2. r1 is the **referencing (child)** relation, r2 the **referenced (parent)** relation. Cross-references two relations |
| **Composite key** | A key formed from at least two attributes, e.g. `(StudentID, CourseID)` in an Enrollment table |
| **Compound key [P]** | A PK formed from two FKs |
| **Surrogate key [P]** | A synthetic PK generated automatically by the DB, usually an integer |

> **Important:** every candidate key is a super key, but not every super key is a candidate key.

**Worked example (very high yield) [W]:** `Student(RollNo, Aadhaar, Email, Name)`

| Key type | Answer |
| --- | --- |
| Super keys | `RollNo`; `RollNo + Name`; `Email + Aadhaar` (also any set containing a candidate key) |
| Candidate keys | `RollNo`, `Email`, `Aadhaar` |

*Why:* `RollNo + Name` is a super key but not a candidate key because `Name` can be removed. If `RollNo` is chosen as PK, `Email` and `Aadhaar` are the alternate keys.

| Composite attribute | Composite key |
| --- | --- |
| One attribute divided into smaller sub-attributes | Combination of two or more attributes that together identify a tuple |
| Name → First, Middle, Last | `(StudentID, CourseID)` in Enrollment |

> **Review note D16:** the PDF distinguishes *composite key* (PK of ≥2 attributes) from *compound key* (PK of 2 FKs); the Word document uses only "composite key". Textbooks differ on these two terms — use the one your course uses.

### 2.9 Integrity Constraints

*Source: [W] + [P: LEC-7]*

Integrity constraints ensure CRUD operations never accidentally corrupt the database and keep data consistent across tables.

| Constraint | Meaning | Example |
| --- | --- | --- |
| **Domain integrity** | Attribute values must come from the attribute's domain (restricts value and data type) | CGPA between 0 and 10; enrolment only for birth year < 2002 **[P]** |
| **Entity integrity** | Every relation has a PK and PK values cannot be NULL | — |
| **Referential integrity** | Every FK value must match an existing PK in the referenced table, or be NULL (if NULLs are allowed). Maintains consistency between tuples of two relations | `ON DELETE CASCADE`, `ON DELETE SET NULL` are ways the DBMS maintains it after deletion **[W]** |
| **Enterprise (business) integrity [W]** | Business-specific rules defined by the organisation | Student age must be at least 16 |

SQL constraint syntax (`NOT NULL`, `UNIQUE`, `DEFAULT`, `CHECK`, `PRIMARY KEY`, `FOREIGN KEY`) is in [3.8](#38-constraints-ddl).

---

## Part III — SQL and Relational Operations

### 3.1 SQL, RDBMS and MySQL

*Source: [P: LEC-9]*

- **SQL** (Structured Query Language) is used to access and manipulate data. **SQL is not a database; it is a query language.**
- SQL communicates with the DB using **CRUD** operations: **C**reate (INSERT new tuples), **R**ead, **U**pdate, **D**elete.
- **RDBMS** is software that lets us implement a designed relational model (MySQL, MS SQL, Oracle, IBM). A table (relation) is the simplest data-storage object.
- **MySQL** is an open-source RDBMS that uses SQL for all CRUD operations and follows a client–server model (client = CLI or front end; server = MySQL server).

| SQL | MySQL |
| --- | --- |
| Query language used to perform CRUD operations on a relational DB | An RDBMS that stores, manages and administers databases using SQL |

### 3.2 SQL Data Types

*Source: [P: LEC-9]* (reference: w3schools SQL data types)

| Data type | Description |
| --- | --- |
| `CHAR` | String of size 0–255, e.g. `CHAR(251)` |
| `VARCHAR` | String 0–255 (see Review note D9) |
| `TINYTEXT` | String 0–255 |
| `TEXT` / `BLOB` | String 0–65,535 |
| `MEDIUMTEXT` / `MEDIUMBLOB` | String 0–16,777,215 |
| `LONGTEXT` / `LONGBLOB` | String 0–4,294,967,295 |
| `TINYINT` | Integer −128 to 127 |
| `SMALLINT` | Integer −32,768 to 32,767 |
| `MEDIUMINT` | Integer −8,388,608 to 8,388,607 |
| `INT` | Integer −2,147,483,648 to 2,147,483,647 |
| `BIGINT` | Integer −9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 |
| `FLOAT` | Decimal with precision up to 23 digits |
| `DOUBLE` | Decimal with 24 to 53 digits |
| `DECIMAL` | "Double stored as string" |
| `DATE` | `YYYY-MM-DD` |
| `DATETIME` | `YYYY-MM-DD HH:MM:SS` |
| `TIMESTAMP` | `YYYYMMDDHHMMSS` |
| `TIME` | `HH:MM:SS` |
| `ENUM` | One of the preset values |
| `SET` | One or many of the preset values |
| `BOOLEAN` | 0 / 1 |
| `BIT` | `BIT(n)`, n up to 64; stores values in bits |

- Size order: `TINY < SMALL < MEDIUM < INT < BIGINT`.
- Variable-length types such as `VARCHAR` are preferable because they occupy space equal to the actual data size.
- Integers can be unsigned, e.g. `INT UNSIGNED`.

> **Review note D9:** the VARCHAR range, the FLOAT/DOUBLE "digits" wording and the TIMESTAMP display format in the PDF may not match current MySQL versions. Verify against the MySQL documentation before quoting exact limits in an exam or interview.

### 3.3 SQL Command Categories

*Source: [W] + [P: LEC-9]*

| Category | Purpose | Commands |
| --- | --- | --- |
| **DDL** — Data Definition Language | Defines or modifies database structure (relation schema) | `CREATE` (table, DB, view), `ALTER TABLE`, `DROP` (table, DB, view), `TRUNCATE`, `RENAME` |
| **DQL / DRL** — Data Query / Retrieval | Retrieves data | `SELECT` (with `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`) |
| **DML** — Data Manipulation (Modification) | Manipulates data (the *instance*) inside tables | `INSERT`, `UPDATE`, `DELETE` |
| **DCL** — Data Control | Controls user permissions | `GRANT` (access privileges), `REVOKE` (remove them) |
| **TCL** — Transaction Control | Manages transactions | `START TRANSACTION`, `COMMIT` (apply changes and end), `ROLLBACK` (discard changes and end), `SAVEPOINT` |

> **Important distinction:** **DDL** changes the *schema* (tables, columns); **DML** changes the *instance* (the rows stored in those tables).

**ROLLBACK and SAVEPOINT [W]:** `ROLLBACK` undoes the changes made in the current transaction **until the last `COMMIT` or `SAVEPOINT`** — it does not always go back to zero. `SAVEPOINT` creates a checkpoint inside a transaction so that, after a later error, we can roll back only to that savepoint instead of undoing the whole transaction.

### 3.4 Managing Databases (DDL)

*Source: [P: LEC-9]*

```sql
CREATE DATABASE IF NOT EXISTS db_name;
USE db_name;                  -- choose the DB on which CREATE TABLE etc. will run; lets you switch between DBs
DROP DATABASE IF EXISTS db_name;
SHOW DATABASES;               -- list all DBs on the server
SHOW TABLES;                  -- list tables in the selected DB
```

### 3.5 SELECT Queries and Filtering (DQL)

*Source: [W] + [P: LEC-9]*

```sql
SELECT <set of column names> FROM <table_name>;
```

#### SELECT without FROM (the DUAL table)

Yes — MySQL allows `SELECT` without `FROM` to evaluate expressions or built-in functions. Internally this uses the **DUAL** dummy table, which MySQL provides so you can do such actions without referring to a user-defined table.

```sql
SELECT 55 + 11;                 -- returns 66
SELECT 5 + 10;                  -- returns 15 [W]
SELECT 5 + 10 FROM DUAL;        -- same, with DUAL written explicitly
SELECT NOW();
SELECT CURDATE();
SELECT UCASE('swamini');        -- returns SWAMINI
```

> **Review note D10:** the PDF writes `SELECT ucase();` with no argument, which is an error. The Word document's `UCASE('swamini')` is the correct form and is used here.

#### Filtering and pattern matching

| Feature | Syntax / example | Notes |
| --- | --- | --- |
| `WHERE` | `SELECT * FROM customer WHERE age > 18;` | Reduces rows based on conditions |
| `BETWEEN` | `... WHERE age BETWEEN 0 AND 100;` | Both ends are **inclusive** |
| `IN` | `... WHERE officer_name IN ('Lakshay', 'Maharana Pratap', 'Deepika');` | Replaces multiple `OR` conditions |
| `AND` / `OR` / `NOT` | `WHERE cond1 AND cond2`; `WHERE col NOT IN (1,2,3,4);` | |
| `IS NULL` | `... WHERE prime_status IS NULL;` | Use `IS NULL`, not `= NULL` |
| `LIKE` | `... WHERE name LIKE '%p_';` | `%` = any number of characters (0 to n), like `*` in regex; `_` = exactly one character |
| `ORDER BY` | `SELECT * FROM customer ORDER BY name DESC;` | `ASC` (default) / `DESC` |
| `DISTINCT` | `SELECT DISTINCT(col_name) FROM table_name;` | Distinct values |

**`LIKE '%p_'` explained:** matches names whose *second-last* character is `p` (anything before it, then `p`, then exactly one more character).

**DISTINCT vs GROUP BY [P]:** `SELECT col FROM t GROUP BY col;` gives the same output as the `DISTINCT` query. SQL treats `GROUP BY` with no aggregate function as `DISTINCT`.

#### Logical execution order

| Source | Statement |
| --- | --- |
| **[W]** | `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT/OFFSET` |
| **[P]** | "Order of execution from RIGHT to LEFT" |

> **Review note D1 (discrepancy):** the two sources describe execution order differently. The Word document's order is the standard *logical processing order* and is the one to use for exams/interviews. The PDF's "right to left" is a loose description of the `SELECT … FROM …` clause and should be verified with your instructor before use.

### 3.6 Aggregation: GROUP BY and HAVING

*Source: [W] + [P: LEC-9]*

`GROUP BY` collects data from multiple records and groups the result by one or more columns; it is generally used in a `SELECT`. It is used with aggregate functions: `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`.

```sql
SELECT c1, c2, c3 FROM sample_table WHERE cond GROUP BY c1, c2, c3;

-- HAVING filters the groups
SELECT COUNT(cust_id), country
FROM customer
GROUP BY country
HAVING COUNT(cust_id) > 50;
```

*Why it works:* rows are first grouped by `country`; `COUNT(cust_id)` is computed per group; `HAVING` then keeps only the groups with more than 50 customers.

> **Added clarification (D29):** the PDF says *all* columns after `SELECT` must be repeated in `GROUP BY`. More precisely, every **non-aggregated** selected column must appear in `GROUP BY` (aggregate expressions such as `COUNT(cust_id)` need not).

| `WHERE` | `HAVING` |
| --- | --- |
| Filters **rows** from the table | Filters **groups** produced by `GROUP BY` |
| Applied **before** `GROUP BY` | Applied **after** `GROUP BY` |
| Usable with `SELECT`, `UPDATE`, `DELETE` | Used with `SELECT` and needs `GROUP BY` |
| Not used with aggregate functions on groups | Commonly used with `COUNT()`, `SUM()`, `AVG()` |

### 3.7 Joins

*Source: [P: LEC-9]*

All RDBMS are relational: we refer to other tables to get meaningful results, and **foreign keys** are used for that reference.

| Join | Result | Syntax |
| --- | --- | --- |
| **INNER JOIN** | Rows with matching values in both (all) tables | `SELECT cols FROM t1 INNER JOIN t2 ON cond1 INNER JOIN t3 ON cond2;` |
| **LEFT JOIN** | All rows of the left table + matched rows of the right | `SELECT cols FROM t1 LEFT JOIN t2 ON join_cond;` |
| **RIGHT JOIN** | All rows of the right table + matched rows of the left | `SELECT cols FROM t1 RIGHT JOIN t2 ON join_cond;` |
| **FULL JOIN** | All rows when there is a match on either side | Emulated in MySQL: `LEFT JOIN ... UNION ... RIGHT JOIN` |
| **CROSS JOIN** | Cartesian product of both tables (every combination); rarely used | `SELECT cols FROM t1 CROSS JOIN t2;` — 10 rows × 5 rows = **50** rows |
| **SELF JOIN** | A table joined to itself; used rarely; emulated with `INNER JOIN` | `SELECT cols FROM t AS t1 INNER JOIN t AS t2 ON t1.id = t2.id;` |
| **Join without keywords** | Comma-separated tables with a `WHERE` condition | `SELECT * FROM t1, t2 WHERE condition;` |

**Aliases (`AS`)** give a temporary name to a table or column for one query, making it short and neat:

```sql
SELECT col_name AS alias_name FROM table_name;
SELECT col_name1, col_name2 FROM table_name AS alias_name;
```

**FULL JOIN emulation:**

```sql
SELECT columns FROM table1 AS t1 LEFT JOIN table2 AS t2 ON t1.id = t2.id
UNION
SELECT columns FROM table1 AS t1 RIGHT JOIN table2 AS t2 ON t1.id = t2.id;
```

`UNION` removes duplicate rows; `UNION ALL` keeps them.

**Join without keywords (corrected spacing — D10):**

```sql
SELECT artist_name, album_name, year_recorded
FROM artist, album
WHERE artist.id = album.artist_id;
```

> **Added clarification:** the PDF's self-join example joins on `t1.id = t2.id`, which just matches each row with itself. A *meaningful* self-join compares two different rows, e.g. `SELECT e.name, m.name FROM employee e INNER JOIN employee m ON e.manager_id = m.id;` (matches the "employee manages employee" unary relationship in [2.3](#23-relationships)).

### 3.8 Constraints (DDL)

*Source: [P: LEC-7, LEC-9] + [W]*

| Constraint | Rule | Syntax |
| --- | --- | --- |
| `NOT NULL` | Column cannot hold NULL | `age INT NOT NULL` |
| `UNIQUE` | All values in the column are different; **can be NULL**; a table can have **several** unique attributes | `email VARCHAR(1024) UNIQUE` |
| `DEFAULT` | Value used when none is supplied | `saving_rate DOUBLE NOT NULL DEFAULT 4.25` |
| `CHECK` | Condition that must hold when data is changed | `CONSTRAINT age_check CHECK (age > 12)` (the name is optional; MySQL generates one) |
| `PRIMARY KEY` | Unique **and** not null; **only one per table** | see below |
| `FOREIGN KEY` | References the PK of another table; a table can have any number of FKs; prevents actions that break the link between tables | see below |

An attribute can be **both PK and FK** in a table.

```sql
-- Primary key: choose ONE of the two ways
CREATE TABLE customer (
    id        INT PRIMARY KEY,            -- way 1: inline
    branch_id INT,
    firstname CHAR(50),
    lastname  CHAR(50),
    dob       DATE,
    gender    CHAR(6)
    -- way 2 (instead of way 1): PRIMARY KEY (id)  as a table-level line
);

-- Foreign key
CREATE TABLE `order` (                    -- ORDER is a reserved word: needs backticks (D10)
    id                INT PRIMARY KEY,
    delivery_date     DATE,
    order_placed_date DATE,
    cust_id           INT,
    FOREIGN KEY (cust_id) REFERENCES customer(id)
);

-- Check, with and without a constraint name
CREATE TABLE customer2 (
    age INT,
    CONSTRAINT age_check CHECK (age > 12)
);
```

> **Review note D10:** the PDF writes `CREATE TABLE ORDER` and the hyphenated identifier `saving-rate`. In MySQL, `ORDER` is a reserved word and hyphens are not allowed in unquoted identifiers; use backticks or underscores (as above).

### 3.9 ALTER Operations

*Source: [P: LEC-9]*

`ALTER` changes the schema.

| Operation | Purpose | Syntax / example |
| --- | --- | --- |
| `ADD` | Add a new column | `ALTER TABLE customer ADD age INT NOT NULL;` (multiple: `ADD c1 type ADD c2 type`) |
| `MODIFY` | Change a column's data type | `ALTER TABLE customer MODIFY name CHAR(1024);` (VARCHAR → CHAR) |
| `CHANGE COLUMN` | Rename a column (and give its type) | `ALTER TABLE customer CHANGE COLUMN name customer_name VARCHAR(1024);` |
| `DROP COLUMN` | Remove a column completely | `ALTER TABLE customer DROP COLUMN middle_name;` |
| `RENAME` | Rename the table itself | `ALTER TABLE customer RENAME TO customer_details;` |

### 3.10 DML: INSERT, UPDATE, DELETE, REPLACE

*Source: [P: LEC-9]*

```sql
-- INSERT (one or many rows)
INSERT INTO table_name (col1, col2, col3) VALUES (v1, v2, v3), (val1, val2, val3);

-- UPDATE (use WHERE to limit rows; without it all rows are updated)
UPDATE table_name SET col1 = 1, col2 = 'abc' WHERE id = 1;
UPDATE student SET standard = standard + 1;          -- updates every row

-- DELETE
DELETE FROM table_name WHERE id = 1;
DELETE FROM table_name;                              -- all rows deleted
```

#### Referential actions on the foreign key

| Clause | Effect |
| --- | --- |
| `ON UPDATE CASCADE` | If the parent PK is updated, the matching FK in the child table is updated automatically |
| `ON DELETE CASCADE` | If a parent row is deleted, its child rows are deleted too (answers: "what happens to the child entry if the parent entry is deleted?") |
| `ON DELETE SET NULL` | If a parent row is deleted, the child's FK is set to NULL (answers: "can an FK be NULL?") |

```sql
CREATE TABLE `order` (
    order_id      INT PRIMARY KEY,
    delivery_date DATE,
    cust_id       INT,
    FOREIGN KEY (cust_id) REFERENCES customer(id) ON DELETE CASCADE
);

-- or, to keep the order but clear the link:
--   FOREIGN KEY (cust_id) REFERENCES customer(id) ON DELETE SET NULL
-- (the FK column must be nullable)
```

#### REPLACE (MySQL)

Used mainly for tuples that may already exist: with a matching PK/unique value the row is **replaced** (UPDATE-like); if there is no duplicate, a new tuple is **inserted** (INSERT-like).

```sql
REPLACE INTO student (id, class) VALUES (4, 3);
REPLACE INTO student SET id = 4, class = 3;          -- SET form (col = val, ...)
```

> **Added clarification:** in MySQL, `REPLACE` works by deleting the old row and inserting a new one, so columns not listed take their defaults rather than keeping old values.

### 3.11 DELETE vs TRUNCATE vs DROP

*Source: [W]*

| Command | Category | What it does |
| --- | --- | --- |
| `DELETE` | DML | Removes selected rows (or all rows) using an optional `WHERE`; table structure unchanged |
| `TRUNCATE` | DDL | Removes **all** rows; keeps schema, columns and constraints; `WHERE` cannot be used |
| `DROP` | DDL | Removes the entire table: structure, data, indexes and constraints |

**Interview takeaway:** *DELETE removes some or all rows (with WHERE), TRUNCATE empties the table but keeps its structure, DROP removes the table itself.*

### 3.12 Set Operations

*Source: [P: LEC-9]*

Set operations combine multiple `SELECT` statements and **always give distinct rows**. The number, order and corresponding data types of columns must match.

| JOIN | SET operations |
| --- | --- |
| Combines tables based on a matching condition | Combines result sets of two or more `SELECT`s |
| Column-wise combination (horizontal) | Row-wise combination (vertical) |
| Data types of the two tables can differ | Corresponding column data types must be the same |
| Can give distinct **or** duplicate rows | Gives distinct rows |
| Number of selected columns may differ | Number of selected columns must be the same |

```sql
-- UNION
SELECT * FROM table1
UNION
SELECT * FROM table2;

-- INTERSECT (emulated): common rows
SELECT DISTINCT * FROM table1 INNER JOIN table2 USING (id);

-- MINUS (emulated): distinct rows of table1 not in table2
SELECT id FROM table1 LEFT JOIN table2 USING (id) WHERE table2.id IS NULL;
```

> **Review note D10:** the PDF's `INTERSECT` example reads `... ON USING(id)`, which is invalid; `USING (id)` replaces `ON`. The corrected form is shown above. Also verify whether your MySQL version supports `INTERSECT`/`EXCEPT` natively before relying on emulation.

### 3.13 Subqueries

*Source: [P: LEC-9]*

A **subquery** (nested query) is a query inside another query; the outer query depends on the inner query. It is an alternative to joins.

```sql
SELECT column_list FROM table_name
WHERE column_name OPERATOR (SELECT column_list FROM table_name [WHERE ...]);

SELECT * FROM table1 WHERE col1 IN (SELECT col1 FROM table1);
```

| Kind | Where it appears | Example |
| --- | --- | --- |
| In `WHERE` | Inside the `WHERE` clause | `... WHERE col1 IN (SELECT ...)` |
| In `FROM` (derived table) | Inside the `FROM` clause; must be aliased | `SELECT MAX(rating) FROM (SELECT * FROM movie WHERE country = 'India') AS temp;` |
| In `SELECT` | Inside the `SELECT` list | `SELECT (SELECT cols FROM T WHERE cond), cols FROM T2 WHERE cond;` |
| Derived subquery | A subquery in `FROM` treated as a new table | `SELECT cols FROM (SELECT cols FROM t WHERE cond) AS new_table;` |
| **Correlated** | Inner query refers to the outer query's row | see below |

**Normal vs correlated:** with a normal nested subquery the inner `SELECT` runs **once first** and returns values for the main query. A **correlated** subquery runs **once for each candidate row** of the outer query — the inner query is driven by the outer query.

```sql
SELECT column1, column2
FROM table1 AS outer_t
WHERE column1 operator (SELECT column1, column2
                        FROM table2
                        WHERE expr1 = outer_t.expr2);
```

| Joins | Subqueries |
| --- | --- |
| Faster | Slower |
| Maximise the calculation burden on the DBMS | Keep the responsibility of calculation on the user |
| Complex, harder to understand and implement | Comparatively easy to understand and implement |
| Choosing the optimal join for a use case is difficult | Easy |

> **Review note D11:** "joins are faster than subqueries" is a generalisation. A query optimiser (see [7.7](#77-query-optimisation)) may rewrite one into the other. Treat the table as a rule of thumb, not a guarantee.

### 3.14 Views (pointer)

Views are covered in full in [9.3 Views](#93-views) (definition, syntax and use cases).

---

## Part IV — Functional Dependencies and Normalization

### 4.1 Functional Dependencies (FDs)

*Source: [W] + [P: LEC-11]*

**Definition:** a functional dependency describes a relationship between attributes where one attribute (set) determines another. If **X → Y**, then for every value of X there is exactly one corresponding value of Y. Formally: **if two tuples have the same value of X, they must also have the same value of Y** (`T1[X] = T2[X] ⇒ T1[Y] = T2[Y]`).

- In `X → Y`, the left side X is the **determinant**; the right side Y is the **dependent**.
- Example **[W]:** `RollNo → Name`, because one roll number identifies exactly one student's name.
- The notes also describe an FD as a relationship between the primary-key attribute (usually) and the other attributes of a relation **[P]**.

#### Trivial and non-trivial FDs

| Type | Condition | Example |
| --- | --- | --- |
| **Trivial** | Y is a subset of X (so `A → A` is trivial too) | `{RollNo, Name} → Name` |
| **Non-trivial** | Y is **not** a subset of X | `RollNo → Name` |

> **Review note D7:** the PDF adds "[A ∩ B is NULL]" to the non-trivial definition. Strictly, "A ∩ B = ∅" defines a *completely* non-trivial FD; the standard non-trivial condition is only "B is not a subset of A". Use the standard definition above.
>
> The Word document's FD examples lost their commas in the file (e.g. `RollNoName→Name`); they are read here as `{RollNo, Name} → Name`.

#### Armstrong's axioms (rules of FD) **[P]**

| Rule | Statement |
| --- | --- |
| **Reflexivity** | If B is a subset of A, then `A → B` holds (`A ⊇ B ⇒ A → B`) |
| **Augmentation** | If `A → B` holds, then `AX → BX` holds for any attribute set X |
| **Transitivity** | If `A → B` and `B → C`, then `A → C` |

### 4.2 Why Normalise? Anomalies

*Source: [W] + [P: LEC-11]*

**Normalisation** is the process of organising data into well-structured tables to **minimise redundancy**, eliminate undesirable characteristics (insertion, update and deletion anomalies) and improve consistency and integrity. It divides larger tables into smaller ones (and composite attributes into individual attributes) and links them with relationships. Normalisation is a step towards **database optimisation**.

Redundant data causes **anomalies**, which also increase database size and slow performance.

| Anomaly | Definition | Example **[W]** |
| --- | --- | --- |
| **Insert** | Certain data cannot be inserted without the presence of other (unrelated) data | Table `(StudentID, StudentName, Course, Faculty)`. A new course *OS* starts but nobody has enrolled; it cannot be inserted because `StudentID` is required |
| **Delete** | Deleting one record unintentionally loses other useful information | Swamini is the only student in DBMS. Deleting her row also removes the DBMS course and Prof. Shah's information |
| **Update (modification)** | One fact is stored in many rows, so one change needs many updates; missing one causes inconsistency | `(Swamini, DBMS, Prof. Shah)` and `(Riya, DBMS, Prof. Shah)`. Faculty changes to Prof. Kulkarni → every row must be updated; missing one leaves an inconsistent database |

**Advantages of normalisation [P]:** minimises data redundancy, gives greater overall database organisation, and maintains data consistency.

### 4.3 First Normal Form (1NF)

*Source: [W] + [P: LEC-11]*

**Rule:** every cell must hold an **atomic** (single, indivisible) value; the relation must not have **multi-valued attributes** or repeating groups.

**Intuition [W]:** consider `Student(StudentID, Name, Skills)` with Swamini → "Java, SQL, Spring Boot" and Riya → "C++, Python".

| Problem | Why it hurts |
| --- | --- |
| Cannot query individual skills easily | "Show all students who know SQL" must search inside a comma-separated string; a DBMS expects one value per cell |
| Update problem | Swamini learns Docker → edit a long comma-separated string; easy to make mistakes |
| Delete problem | Removing SQL means editing the whole string; you may accidentally delete Spring Boot too |

> **Added clarification:** a 1NF version stores one skill per row — `(101, Swamini, Java)`, `(101, Swamini, SQL)`, `(101, Swamini, Spring Boot)`, `(102, Riya, C++)`, `(102, Riya, Python)` — so "SQL" appears as its own row and can be searched directly. (This repeats the name, which is the redundancy that 2NF/3NF then address.)

### 4.4 Second Normal Form (2NF)

*Source: [W] + [P: LEC-11]*

**Rule:** the relation is in 1NF **and** has **no partial dependency** — every non-prime attribute is **fully functionally dependent** on the whole candidate/primary key.

**Partial dependency:** a non-prime attribute depends on only *part* of a composite candidate key, not the entire key.

> **Added clarification:** a **prime** attribute is one that belongs to some candidate key; a **non-prime** attribute belongs to none.

#### Worked example **[W]**

`ENROLLMENT(StudentID, CourseID, StudentName, CourseName)` — in 1NF, but redundancy remains: `Swamini` is repeated for each course, `DBMS` for each student.

| StudentID | CourseID | StudentName | CourseName |
| --- | --- | --- | --- |
| 101 | C1 | Swamini | DBMS |
| 101 | C2 | Swamini | OS |
| 102 | C1 | Riya | DBMS |

1. Candidate key: `(StudentID, CourseID)` (composite).
2. FDs:
   - `(StudentID, CourseID) → Enrollment` — depends on the **whole** key (good).
   - `StudentID → StudentName` — depends on **part** of the key.
   - `CourseID → CourseName` — depends on **part** of the key.
3. `StudentName` and `CourseName` are non-prime and partially dependent → **2NF violated**.
4. Decompose so each attribute depends on the full key of its table:

| STUDENT | | COURSE | | ENROLLMENT | |
| --- | --- | --- | --- | --- | --- |
| **StudentID** | StudentName | **CourseID** | CourseName | **StudentID** | **CourseID** |
| 101 | Swamini | C1 | DBMS | 101 | C1 |
| 102 | Riya | C2 | OS | 101 | C2 |
| | | | | 102 | C1 |

#### When does 2NF matter? **[W]**

| Case | Table | Conclusion |
| --- | --- | --- |
| **Single-attribute PK** | `STUDENT(StudentID PK, StudentName, DeptID, DeptName)` — `StudentID` alone identifies each row | A partial dependency is **impossible** (nothing to be "part of") |
| **Composite PK** | `ENROLLMENT(StudentID, CourseID, EnrollmentDate)` — `EnrollmentDate` depends on the whole pair | Check every non-prime attribute for partial dependency; here there is none |

> **Rule of thumb:** *single primary key → 2NF is automatically satisfied (given 1NF); composite primary key → check for partial dependency.*

### 4.5 Third Normal Form (3NF)

*Source: [W] + [P: LEC-11]*

**Rule:** the relation is in 2NF and has **no transitive dependency** — a non-prime attribute must not depend on another non-prime attribute. **Test question [W]:** *does a non-prime attribute depend on another non-prime attribute?*

#### Worked example **[W]**

`STUDENT(StudentID PK, StudentName, DeptID, DeptName)`

| StudentID | StudentName | DeptID | DeptName |
| --- | --- | --- | --- |
| 101 | Swamini | D1 | ENTC |
| 102 | Riya | D1 | ENTC |

FDs: `StudentID → StudentName, DeptID` and `DeptID → DeptName`.

- `DeptName` is non-prime and depends on `DeptID`, which is also non-prime.
- Chain: `StudentID → DeptID → DeptName` — a **transitive dependency** → 3NF violated. (`ENTC` is repeated for every student of D1.)

> **Added solution (decomposition):** `STUDENT(StudentID, StudentName, DeptID)` with FK `DeptID`, and `DEPARTMENT(DeptID, DeptName)`. Now each non-prime attribute depends only on its table's key.

### 4.6 Boyce–Codd Normal Form (BCNF)

*Source: [W] + [P: LEC-11]*

**Rule:** the relation is in 3NF and, for every non-trivial FD `A → B`, **A must be a super key**.

**The BCNF question [W]:** *is every determinant a key?* If yes → BCNF. If no → BCNF is violated. BCNF fixes the one problem left after 3NF: **a determinant that is not a (super/candidate) key**.

> **Review note D8:** the Word document asks "is every determinant a *candidate* key?" in one place and "every determinant must be a *super key*" in another. The correct condition is **super key** (every candidate key is a super key, so an FD whose determinant is a candidate key is fine, and so is one whose determinant merely *contains* a candidate key). The PDF's phrase "we must not derive a prime attribute from any prime or non-prime attribute" is also imprecise — a prime attribute *may* be derived from a super key; it just must not be derived from a non-key.

#### Worked example **[W]** (with added reasoning)

`COURSE(Student, Course, Instructor)`

| Student | Course | Instructor |
| --- | --- | --- |
| Swamini | DBMS | Prof. Shah |
| Riya | DBMS | Prof. Shah |
| Aman | OS | Prof. Kulkarni |

Given FDs: **FD1:** `(Student, Course) → Instructor` and **FD2:** `Instructor → Course`.

**Step 1 — candidate keys** *(Added: shown with attribute closure `X⁺` = everything X determines)*

- `{Student, Course}⁺`: start with {Student, Course}; FD1 adds Instructor → {Student, Course, Instructor} = all attributes ⇒ key. Minimal, since neither `Student` nor `Course` alone determines everything ⇒ **candidate key**.
- `{Student, Instructor}⁺`: start with {Student, Instructor}; FD2 adds Course → all attributes ⇒ key (if an instructor teaches only one course, which FD2 states) ⇒ **candidate key**.
- So there are **two candidate keys**: `(Student, Course)` and `(Student, Instructor)`.

**Step 2 — prime and non-prime attributes**

- Prime: Student, Course, Instructor (each appears in some candidate key). There are no non-prime attributes.

**Step 3 — normal-form checks**

| Form | Result | Reasoning |
| --- | --- | --- |
| 1NF | Yes | All values atomic |
| 2NF | Yes | No non-prime attributes, so no partial dependency |
| 3NF | Yes | For FD2, the right side `Course` is a **prime** attribute, which 3NF permits |
| BCNF | **No** | In FD2, `Instructor` is not a super key (it is only *part* of the candidate key `(Student, Instructor)`) |

**Step 3 conclusion:** `Instructor → Course` is the BCNF violation.

> **Added solution (decomposition):** split on the violating FD — `R1(Instructor, Course)` and `R2(Student, Instructor)`. In R1, `Instructor` is a key, so BCNF holds; R2 has only trivial FDs.
>
> - **Lossless:** the common attribute `Instructor` is a key of R1, so joining R1 and R2 recovers the original.
> - **Dependency preservation:** FD1 `(Student, Course) → Instructor` can no longer be checked within a single table. This is the classic trade-off — BCNF may lose a dependency, while 3NF always can preserve dependencies.

#### 3NF vs BCNF

| | 3NF | BCNF |
| --- | --- | --- |
| Condition on each non-trivial FD `X → A` | X is a super key, **or** A is a prime attribute | X must be a super key — **no exception** |
| Strictness | Weaker | Stricter (every BCNF relation is also in 3NF) |
| Redundancy | Can leave some | Removes redundancy from such FDs |
| Dependency preservation | Can always be achieved *(Added)* | May be lost *(Added)* |

*The "prime-attribute exception" is the **[W]** explanation of the difference.*

### 4.7 Normalisation Decision Flow

> **Added synthesis:** a checklist built from the definitions above (1NF → 2NF → 3NF → BCNF), not a diagram from either source.

```mermaid
flowchart TD
    S["Relation with its FDs"] --> A{"1NF: all cells atomic,<br/>no multi-valued attributes?"}
    A -- "No" --> A1["Make values atomic<br/>(one value per cell)"] --> B
    A -- "Yes" --> B{"2NF: does any non-prime attribute<br/>depend on PART of a composite key?"}
    B -- "Yes" --> B1["Move the partially dependent attributes<br/>to a new table with their key part"] --> C
    B -- "No" --> C{"3NF: does any non-prime attribute<br/>depend on another non-prime attribute?"}
    C -- "Yes" --> C1["Move the transitive dependency<br/>to its own table"] --> D
    C -- "No" --> D{"BCNF: is every determinant<br/>of a non-trivial FD a super key?"}
    D -- "No" --> D1["Decompose on the violating FD"] --> E["Done: BCNF"]
    D -- "Yes" --> E
```

*How to read it:* work top-down; fix each violation by splitting the table, then continue to the next form.

### 4.8 Quick Comparison of the Normal Forms

| Form | Requires | Removes |
| --- | --- | --- |
| 1NF | Atomic cell values, no multi-valued attributes | Repeating groups / multi-valued attributes |
| 2NF | 1NF + no partial dependency | Non-prime attributes depending on part of a key |
| 3NF | 2NF + no transitive dependency | Non-prime → non-prime dependencies |
| BCNF | 3NF + every determinant is a super key | Remaining non-key determinants |

**Interview takeaway:** *Normalisation reduces redundancy and anomalies by decomposing tables using functional dependencies; 1NF = atomic values, 2NF = no partial dependency, 3NF = no transitive dependency, BCNF = every determinant is a super key.*

> **Gap:** neither source covers **attribute-closure procedures for finding all candidate keys**, **canonical cover / minimal cover**, formal **lossless-join and dependency-preservation tests**, or **4NF/5NF and multivalued dependencies**. The closure and decomposition remarks above are short added clarifications for the one source example (see the [Appendix](#appendix--topics-not-covered-by-the-sources)).

---

## Part V — Transactions and ACID Properties

### 5.1 What Is a Transaction?

*Source: [W] + [P: LEC-12]*

A **transaction** is a logical unit of work against the database, made of one or more database operations (`INSERT`, `UPDATE`, `DELETE`, `SELECT`) executed as a single unit. **The sequence of operations is important.** The result of all its statements either completes successfully (all changes become permanent) or, if a failure happens at any point, is **rolled back** (all changes are undone).

**Why we need ACID [W]:** imagine power fails after money is deducted from A but before it is credited to B.

| Without ACID | With ACID |
| --- | --- |
| Money disappears | Transaction rolls back |
| Database becomes inconsistent | Database remains correct |

### 5.2 ACID Properties

*Source: [W] + [P: LEC-12]*

To ensure data integrity the DBMS must maintain four properties.

| Property | Statement | Example |
| --- | --- | --- |
| **Atomicity** | Either **all** operations of the transaction are reflected properly in the DB, or **none** are | Debit of A and credit of B both happen or neither does |
| **Consistency** | Integrity constraints hold before and after the transaction; every transaction moves the DB from one valid state to another | See below |
| **Isolation** | Even if transactions run concurrently, each appears to run alone: for every pair Ti, Tj it appears to Ti that either Tj finished before Ti started or started after Ti finished | Two simultaneous withdrawals must not corrupt the balance |
| **Durability** | After a transaction completes successfully (commits), its changes persist even through system failures | After `COMMIT`, a crash or restart still shows the new balance |

**Consistency examples [W]**

| | Bank balance | College database |
| --- | --- | --- |
| Before | A = ₹1000, B = ₹500, total = ₹1500 | Constraint: CGPA must be between 0 and 10 |
| Action | Transfer ₹500 from A to B | `UPDATE Student SET CGPA = 12;` |
| After | A = ₹500, B = ₹1000, total = ₹1500 — the rule (total preserved) holds | ❌ Rejected by the DB — integrity constraints are preserved |

Consistency depends on primary key, foreign key, check and domain constraints.

**Isolation example — Lost Update [W]:** two people withdraw simultaneously.

| T1 | T2 |
| --- | --- |
| Read balance = 1000 | Read balance = 1000 |
| Withdraw ₹300 | Withdraw ₹500 |

Without isolation, the final balance could be ₹700 or ₹500 instead of the correct ₹200. Isolation prevents this by controlling concurrent execution. (Details in [Part VI](#part-vi--concurrency-control-and-serializability).)

**Durability memory trick [W]:** *before `COMMIT` → changes can be undone; after `COMMIT` → changes survive crashes.* The DBMS stores committed changes in logs/storage before confirming the commit.

**Interview takeaway:** *ACID makes transactions reliable: Atomicity (all or nothing), Consistency (valid state to valid state), Isolation (as if running alone), Durability (committed means permanent).*

### 5.3 Transaction States

*Source: [P: LEC-12]*

```mermaid
stateDiagram-v2
    state "Active" as Active
    state "Partially committed" as PC
    state "Committed" as Committed
    state "Failed" as Failed
    state "Aborted" as Aborted
    state "Terminated" as Terminated
    [*] --> Active
    Active --> PC : R/W operations complete
    PC --> Committed : permanent store
    Active --> Failed : failure
    PC --> Failed : failure
    Failed --> Aborted : roll back
    Committed --> Terminated
    Aborted --> Terminated
    Terminated --> [*]
```

*How to read it:* a transaction starts **Active**. If its operations finish it becomes **Partially committed**; making the changes permanent moves it to **Committed**. A failure in either of the first two states sends it to **Failed**, then **Aborted** after rollback. Both Committed and Aborted end in **Terminated**.

| State | Meaning |
| --- | --- |
| **Active** | First state; all read/write operations are performed. No error → partially committed; any error → failed |
| **Partially committed** | After execution the changes are held in a buffer in main memory. If they are made permanent on the DB → committed; any failure → failed |
| **Committed** | Updates are permanent. **Rollback cannot be done from the committed state.** A new consistent state is reached |
| **Failed** | A failure occurs and execution can no longer continue |
| **Aborted** | From failed: changes in the buffer are reversed and the transaction is rolled back completely; the DB returns to its state before the transaction |
| **Terminated** | The transaction has either committed or aborted |

### 5.4 COMMIT, ROLLBACK and SAVEPOINT

*Source: [W] + [P: LEC-9]*

| Command | Effect |
| --- | --- |
| `START TRANSACTION` | Begin a transaction |
| `COMMIT` | Apply all changes and end the transaction |
| `ROLLBACK` | Discard changes and end the transaction — back to the last `COMMIT` or `SAVEPOINT`, not necessarily to the very start |
| `SAVEPOINT` | A checkpoint inside the transaction; a later error can roll back only to it |

### 5.5 Implementing Atomicity and Durability (Recovery)

*Source: [P: LEC-13]*

The **recovery mechanism** component of the DBMS supports atomicity and durability. Two approaches are covered.

#### Approach 1 — Shadow-copy scheme

- Based on making copies of the DB (**shadow copies**); assumes **only one transaction is active at a time**.
- A pointer called **db-pointer**, kept on disk, always points to the current copy of the DB.
- A transaction that wants to update the DB first creates a **complete copy**; all updates go to the new copy while the original (shadow) copy stays untouched.
- **Abort:** the system deletes the new copy; the old copy is unaffected.
- **Commit:** (1) the OS ensures all pages of the new copy are written to disk; (2) the DB system updates db-pointer to point to the new copy; (3) the new copy becomes the current DB; (4) the old copy is deleted. The transaction is **committed at the point where the updated db-pointer is written to disk**.

```mermaid
flowchart TD
    S["Transaction wants to update DB"] --> C["Create a complete copy of the DB"]
    C --> U["Apply all updates to the NEW copy<br/>(old copy untouched)"]
    U --> Q{"Transaction successful?"}
    Q -- "No (abort)" --> X["Delete the new copy<br/>db-pointer unchanged: old DB intact"]
    Q -- "Yes" --> W["OS writes all pages of new copy to disk"]
    W --> P["Update db-pointer to the new copy"]
    P --> K["COMMITTED once db-pointer is on disk"]
    K --> O["Delete the old copy"]
```

*How to read it:* nothing is visible to the rest of the system until the single db-pointer write succeeds — that write is the commit point.

| Property | Why it holds |
| --- | --- |
| **Atomicity** | If the transaction fails before db-pointer is updated, the old DB is unaffected; abort = delete the new copy. So either all updates are reflected or none |
| **Durability** | A crash before the db-pointer write → on restart the pointer shows the original DB and none of the transaction's effects are visible. A crash after the db-pointer write → all pages of the new copy were already written, so restart reads the new copy |

- The scheme depends on the **db-pointer write being atomic**. Disks provide atomic updates to an entire block (or at least a sector), so db-pointer is stored entirely within a single sector, e.g. at the beginning of a block.
- **Drawback:** **inefficient** — the entire DB is copied for every transaction.

#### Approach 2 — Log-based recovery

- The **log** is a sequence of records. The log of each transaction is kept in **stable storage** so recovery is possible after a failure.
- Every operation is recorded in the log, and the log must be stored **before** the actual transaction is applied to the database.
- **Stable storage** is a classification of storage technology that guarantees atomicity of any write operation and allows software that is robust against some hardware and power failures.

| | **Deferred DB modification** | **Immediate DB modification** |
| --- | --- | --- |
| Idea | Record all modifications in the log but **defer all writes** until the transaction's final action has executed | Write modifications to the DB **while the transaction is still active** (these are *uncommitted modifications*) |
| Log used for | Executing the deferred writes when the transaction completes | Restoring old values (undo) or re-applying new values (redo) |
| Crash before completion / abort | Log information is **ignored** | Use the **old value** field of the log records to **undo** |
| Transaction completed | Log records are used to execute the deferred writes; if failure occurs *during* that updating, **redo** | If the transaction completed (commit log present) and the system crashes, use the **new value** field to **redo** |
| Rule | — | An update takes place only after its log records are in stable storage |

```mermaid
flowchart TD
    F["Failure / crash"] --> M{"Which scheme?"}
    M -- "Deferred" --> D{"Did the transaction complete?"}
    D -- "No or aborted" --> D1["Ignore its log records<br/>(nothing was written to DB)"]
    D -- "Yes" --> D2["Use log records to execute deferred writes<br/>(redo if failure during updating)"]
    M -- "Immediate" --> I{"Did the transaction complete<br/>(commit record in log)?"}
    I -- "No or aborted" --> I1["UNDO using old-value field"]
    I -- "Yes" --> I2["REDO using new-value field"]
```

*How to read it:* deferred = nothing hits the DB early, so recovery is "ignore or redo"; immediate = changes may already be in the DB, so recovery is "undo or redo".

> **Gap:** checkpoints, write-ahead-logging rules in detail, and the log-record format (e.g. `<T, X, old, new>`) are not covered in the sources beyond "old value / new value fields".

---

## Part VI — Concurrency Control and Serializability

> **Coverage note:** the sources cover concurrency anomalies, isolation levels, locking (S/X), MVCC and deadlock. They do **not** cover schedules, conflict operations, conflict serializability, precedence graphs, recoverable schedules, two-phase locking, deadlock-handling methods or timestamp ordering. Those are listed in the [Appendix](#appendix--topics-not-covered-by-the-sources) rather than written from outside material.

### 6.1 Roadmap of Concurrency Topics

*Source: [W] (flowchart image, recreated)*

```mermaid
flowchart TD
    A["CONCURRENCY"] --> B1["Lost Update"]
    A --> B2["Dirty Read"]
    A --> B3["Non-repeatable Read"]
    A --> B4["Phantom Read"]
    B1 --> I
    B2 --> I
    B3 --> I
    B4 --> I
    I["ISOLATION LEVELS"] --> L1["Read Uncommitted"]
    I --> L2["Read Committed"]
    I --> L3["Repeatable Read"]
    I --> L4["Serializable"]
    L1 --> CC
    L2 --> CC
    L3 --> CC
    L4 --> CC
    CC["CONCURRENCY CONTROL"] --> K1["Locking"]
    CC --> K2["MVCC"]
    K1 --> S["S-lock / X-lock"]
    S --> DL["Deadlock"]
```

*How to read it:* concurrency causes four anomalies; isolation levels decide which of them are allowed; concurrency-control mechanisms (locking, MVCC) enforce the levels; locking can lead to deadlock.

> **Review note D19:** in the original image a blue bar covers the first node of the isolation-levels row, and only Read Committed, Repeatable Read and Serializable are visible. The Word document's text lists four levels, so the hidden node is shown here as **Read Uncommitted**. Also, the original image links the three visible levels to "Concurrency Control"; the exact arrows were simplified.

### 6.2 Concurrency Problems (Anomalies)

*Source: [W]*

Four problems are caused by concurrent transactions.

| Anomaly | Simple meaning | One-line question |
| --- | --- | --- |
| **Lost Update** | One update overwrites another | Whose UPDATE got lost? |
| **Dirty Read** | Reading uncommitted data | Did I see data that was later rolled back? |
| **Non-repeatable Read** | Same **row** gives different values on repeated reads | Same row twice → different value |
| **Phantom Read** | Same **query** returns a different **set of rows** | Same query twice → different rows |

#### Lost Update

Two concurrent transactions read the same data and both update it, so one update overwrites the other and the final value does not reflect both. *(Example in [5.2](#52-acid-properties): balance ₹1000, withdrawals ₹300 and ₹500 → should end at ₹200.)*

#### Dirty Read

Initial balance ₹10,000; T1 wants to withdraw ₹3,000.

| Step | T1 | T2 |
| --- | --- | --- |
| 1 | Changes balance to ₹7,000 (**not committed**) | |
| 2 | | Reads balance → ₹7,000 |
| 3 | `ROLLBACK` → balance restored to ₹10,000 | Still believes ₹7,000 |

T2 read a value that was never committed. **A dirty read occurs when one transaction reads data written by another transaction before that transaction has committed.**

#### Non-repeatable Read

| Step | T1 | T2 |
| --- | --- | --- |
| 1 | Reads balance → ₹10,000 | |
| 2 | | Updates balance to ₹7,000 and commits |
| 3 | Reads the same row again → ₹7,000 | |

**Non-repeatable read:** the same transaction reads the same row twice and gets different values because another transaction **modified and committed** that row between the reads.

#### Phantom Read

`Employees(ID, Name, Salary)`: (1, A, 40K), (2, B, 50K).

| Step | T1 | T2 |
| --- | --- | --- |
| 1 | `SELECT * FROM Employees WHERE Salary > 45000;` → **B** | |
| 2 | | `INSERT INTO Employees VALUES (3, 'C', 60000); COMMIT;` |
| 3 | Same `SELECT` again → **B, C** | |

Row **C** appeared between the two queries; this new row is a **phantom**. **Phantom read:** the same query run twice returns a different set of rows because another committed transaction inserted, deleted or modified rows matching the condition.

> **Key distinction (very important for interviews) [W]:** *Non-repeatable = an existing row changed (₹50K → ₹60K). Phantom = the result set changed (1 row → 2 rows).*

### 6.3 Isolation Levels

*Source: [W]*

Isolation levels answer: *how much should one transaction be isolated from other concurrent transactions?* **Read Uncommitted → Read Committed → Repeatable Read → Serializable** (weakest to strongest).

| Level | Promise | Dirty read | Non-repeatable read | Phantom read |
| --- | --- | --- | --- | --- |
| **Read Uncommitted** | Lowest level; may read data another transaction has not committed | Possible | Possible | Possible |
| **Read Committed** | Can only read **committed** data (waits for, or sees, the last committed value) | Prevented | Possible | Possible |
| **Repeatable Read** | If you read a row once, repeated reads of that row give the same value | Prevented | Prevented | Possible (textbook mapping) |
| **Serializable** | Highest level: concurrent transactions have the same effect as if run one after another (serially) | Prevented | Prevented | Prevented |

**Trade-off:** more isolation → potentially less concurrency and lower performance.

> **Review note D20:** the Word document itself notes that phantom-read behaviour at Repeatable Read **varies by DBMS/implementation** and that the table above is the standard textbook mapping. Check your DBMS's documentation (for example how MySQL's InnoDB handles it) before making implementation-specific claims.

### 6.4 Concurrency-Control Mechanisms

*Source: [W]*

#### Locking: Shared and Exclusive locks

| Lock | Used for | Behaviour |
| --- | --- | --- |
| **S-lock (Shared)** | Reading | Multiple transactions can hold S-locks on the same data |
| **X-lock (Exclusive)** | Writing | Conflicts with **both** S-locks and X-locks |

If a transaction needs a conflicting lock, it **waits** rather than proceeding.

| Held \ Requested | S | X |
| --- | --- | --- |
| **S** | Compatible | Wait |
| **X** | Wait | Wait |

*(The matrix restates the two rules above.)*

#### MVCC — Multi-Version Concurrency Control

**Purpose:** allow multiple transactions to work concurrently by keeping **multiple versions of data**. Instead of making a reader wait while another transaction writes, the reader can often read an appropriate **older committed version**.

**Example:** balance ₹10,000. T1 starts updating to ₹7,000; T2 wants to read → it can read the previous committed version ₹10,000; when T1 commits, the new version ₹7,000 becomes visible.

**Important distinction:** *locking makes conflicting transactions wait; MVCC lets readers use an older committed version instead of waiting.*

### 6.5 Deadlock

*Source: [W]*

A deadlock occurs when transactions wait for each other forever.

| Step | Event |
| --- | --- |
| 1 | T1 locks Account A |
| 2 | T2 locks Account B |
| 3 | T1 wants Account B → **waits** |
| 4 | T2 wants Account A → **waits** |

Now T1 waits for T2 and T2 waits for T1 — neither can proceed.

```mermaid
flowchart LR
    T1["T1<br/>holds lock on A"] -- "waits for B" --> T2["T2<br/>holds lock on B"]
    T2 -- "waits for A" --> T1
```

*How to read it:* a cycle in the "waits-for" relationship means deadlock.

> **Context [P: LEC-19 case study]:** the cab-booking app's symptoms under load include "transactions facing deadlock, starvation, and frequent failure" — see [8.8](#88-database-scaling-patterns-step-by-step).
>
> **Gap:** deadlock prevention/detection/recovery methods, starvation handling, two-phase locking and its variants, and timestamp ordering are not in the sources.

---

## Part VII — Indexing and Query Performance

### 7.1 Why Indexing?

*Source: [P: LEC-14] + [W]*

**Definition:** indexing optimises database performance by **minimising the number of disk accesses** needed to process a query. An **index** is a data structure used to locate and access data in a table quickly. It speeds up read operations such as `SELECT` queries and `WHERE` clauses.

An index entry has two parts:

| Part | Meaning |
| --- | --- |
| **Search key** | A copy of the primary key or candidate key of the table (or some other attribute) |
| **Data reference** | A pointer holding the address of the disk block where the value of the corresponding key is stored |

- Indexing is **optional** but increases access speed; it is the *secondary* means of reaching a tuple, not the primary one.
- The **index file is always sorted**.

**Advantages:** faster access and retrieval of data; less I/O. **Limitations:** additional space for the index table; **INSERT, DELETE and UPDATE become slower**.

### 7.2 Primary (Clustering) Index

*Source: [P: LEC-14]*

A file may have several indices on different search keys. If the data file is **sequentially ordered**, a **primary index** is an index whose search key also defines the sequential order of the file. The file may be ordered on a primary key or a non-key attribute.

> **Note [P]:** the term "primary index" is sometimes used to mean an index on a primary key. That usage is **nonstandard and should be avoided**.

#### Dense vs sparse index

| | Dense index | Sparse index |
| --- | --- | --- |
| Entries | An index record for **every** search-key value in the data file | Index records for **only some** search-key values |
| Pointer | The index record holds the search-key value and a pointer to the **first** data record with that value; other records with that value follow sequentially | A range of index entries refers to the same data block address; the block is fetched and searched |
| Space | Needs more space for the index itself | Resolves the space issue of dense indexing |

#### Primary indexing by type of ordering attribute

| Data file sorted on | Search key in index | Index type | Number of entries |
| --- | --- | --- | --- |
| **Primary-key (key) attribute** | The PK | **Sparse** | = number of **blocks** in the data file |
| **Non-key attribute** | The non-key attribute | **Dense** (every unique value has an entry) | = number of **unique** non-key values in the data file |

*Example (non-key) [P]:* a company recruits many employees into departments; a clustering index in DBMS is created for all employees belonging to the same department.

#### Multi-level index

An index with **two or more levels**. If a single-level index becomes so large that even binary search over it takes too long, the index is broken into multiple levels (an *outer* index over an *inner* index over the data blocks).

```mermaid
flowchart LR
    OI["Outer index<br/>(sparse)"] --> IB0["Inner index block 0"]
    OI --> IB1["Inner index block 1"]
    IB0 --> D0["Data block 0"]
    IB0 --> D1["Data block 1"]
    IB1 --> D2["Data block 2"]
    IB1 --> D3["Data block 3"]
```

*How to read it:* a lookup first searches the small outer index, then one inner index block, then goes to the data block. *(Simplified from the "two-level sparse index" figure in the PDF.)*

### 7.3 Secondary (Non-Clustering) Index

*Source: [P: LEC-14]*

- The data file is **unsorted**, so primary indexing is not possible.
- Can be built on a **key or non-key** attribute.
- Called "secondary" because normally one index (the primary) is already applied.
- Number of entries in the index = number of **records** in the data file; it is an example of a **dense index**.

### 7.4 Clustered vs Non-Clustered Index

*Source: [W]*

| | **Clustered index** | **Non-clustered index** |
| --- | --- | --- |
| What it does | Determines the physical/logical **ordering of the table's rows** by the indexed key | A **separate** index structure holding indexed values and **references** to the table rows; does not change row order |
| How many | **One** per table (rows can have only one physical order) | **Many** (each is a separate structure) |
| Example | Table organised by `employee_id`: 101, 103, 105, 108, 110 | `CREATE INDEX idx_department ON Employee(department);` → `HR → rows`, `IT → rows`, `Sales → rows` |

**Memory aid [W]:** college student records. *Clustered* = the records themselves are arranged by roll number (only one primary order). *Non-clustered* = separate lookup structures — Name index ("where is Swamini?"), Department index ("where are ENTC students?"), CGPA index ("CGPA 9+") — pointing to the actual records.

```sql
-- Table organised (clustered) by employee_id; search uses that ordering
SELECT * FROM Employee WHERE employee_id = 105;

-- Non-clustered index for frequent searches by department
CREATE INDEX idx_department ON Employee(department);
```

> **Added clarification (D13):** the PDF's **primary (clustering) index** corresponds to the Word document's **clustered index** idea (file ordered on the search key), and the PDF's **secondary (non-clustering) index** corresponds to the **non-clustered index**. The sources use different vocabulary for the same distinction.

### 7.5 Composite Index and Column Order

*Source: [W]*

A **composite index** is built on multiple columns.

```sql
CREATE INDEX idx_dept_salary ON Employee(department, salary);

SELECT * FROM Employee
WHERE department = 'IT' AND salary > 50000;      -- uses the index well
```

**Column order matters.** For `(department, salary)` the index is organised by `department` first, then `salary` within each department.

| Query | Index helpful? |
| --- | --- |
| `WHERE department = 'IT'` | Yes |
| `WHERE department = 'IT' AND salary > 50000` | Yes |
| `WHERE salary > 50000` | **Less useful** — the first indexed column (`department`) is not used |

**Dictionary analogy [W]:** an index ordered Country → City makes "India → Pune" easy, but finding every "Pune" without knowing the country is not what that ordering is optimised for.

### 7.6 When Indexes Help and When They Hurt

*Source: [W] + [P: LEC-14]*

| Indexes help when… | Indexes cost… |
| --- | --- |
| You frequently search on a column | Storage |
| The query uses `WHERE` | Memory / cache space |
| The column is used in `JOIN` | Time on every `INSERT` |
| The column is used in `ORDER BY` | Time on every `UPDATE` |
| The query needs a relatively small portion of a large table | Time on every `DELETE` |

Why writes get slower: inserting employee 501 means updating not just the table but also the `employee_id`, `department`, `salary`, `name`, … indexes. **More indexes → faster reads but more expensive writes.** Indexing a **very small table** may give little benefit, because scanning the table is already cheap.

> **Gap:** B-Tree vs B+ Tree, index selectivity and `EXPLAIN`/execution-plan output are not covered in the sources.

### 7.7 Query Optimisation

*Source: [W]*

- **Filter early:** filtering early reduces the number of rows that later operations such as `JOIN`, `GROUP BY` or sort must process, which can cut computation and I/O.
- You need not always rewrite the query into a subquery by hand — **the optimiser may push the filter down automatically** if it can do so safely.
- **Query optimiser (placement-ready definition):** *a query optimiser considers possible execution plans, estimates their costs, chooses the one it estimates to be the most efficient/lowest-cost, and the DBMS then executes that plan.* (Say "considers possible plans", not "makes all plans" — it need not enumerate every plan.)

```mermaid
flowchart TD
    Q["SQL query"] --> O["Query optimizer"]
    O --> P["Possible execution plans"]
    P --> E["Estimate cost of each"]
    E --> C["Choose the efficient plan"]
    C --> X["Execute"]
```

### 7.8 Connection Pooling

*Source: [W] + [P: LEC-19, Pattern 1]*

**Without pooling:** every request creates a DB connection, runs a query, then closes the connection — establishing and closing connections has overhead and uses system resources.

**With pooling:** the application keeps a **pool of reusable connections**. A request *borrows* an available connection, runs its query, and *returns* it to the pool instead of destroying it. Multiple application threads can use pooled connections; the pool also **limits the number of simultaneous DB connections**. HikariCP is a common Java pool implementation **[W]**.

```mermaid
sequenceDiagram
    participant R as Request
    participant P as Connection pool
    participant D as Database
    R->>P: borrow connection
    P-->>R: free connection C1
    R->>D: execute query (via C1)
    D-->>R: result
    R->>P: return C1 (not closed)
```

**Interview answer [W]:** *Creating a new DB connection for every request is inefficient because establishing and closing connections adds overhead and consumes resources. Connection pooling avoids this by reusing existing connections.*

### 7.9 Caching

*Source: [W] + [P: LEC-19, Pattern 1]*

**Definition:** caching stores frequently accessed data in a **faster storage layer** so future requests can be served without querying the database every time. Useful for **frequently accessed, relatively stable data** (booking history, payment history, user profiles **[P]**). A common backend example is **Redis** **[W]**.

```mermaid
flowchart TD
    R["Request"] --> CH{"Data in cache?"}
    CH -- "Yes" --> RET["Return data from cache"]
    CH -- "No" --> DB["Query database"]
    DB --> ST["Store result in cache"]
    ST --> RET2["Return data"]
```

**Benefits:** less database load, lower response time, better application performance.

**The catch — stale data:** if the database changes (cache: price ₹500, DB: price ₹600) the cache is stale. Caching therefore introduces the problem of **cache invalidation / consistency**.

**Interview answer [W]:** *Caching stores frequently accessed data in a faster storage layer so that future requests can be served without repeatedly querying the database, reducing database load and improving response time.*

### 7.10 Normalisation vs Denormalisation

*Source: [W]*

**Denormalisation** = intentionally introducing some redundancy to improve **read/query performance**.

| | Normalised | Denormalised |
| --- | --- | --- |
| Design | `Customer(customer_id, name)`; `Order(order_id, customer_id, amount)` | `Order(order_id, customer_id, customer_name, amount)` |
| Reading an order with the customer name | Needs a `JOIN` | No join needed |
| Cost | — | `customer_name` is duplicated and must be kept consistent |
| Prioritises | Consistency, reduced redundancy | Read performance |

**Interview answer [W]:** *In a read-heavy system with relatively few writes, denormalisation may improve performance by reducing joins and letting frequently needed data be retrieved directly. The trade-off is more redundancy and more work to keep duplicated data consistent.*

> **Important:** normalisation ([Part IV](#part-iv--functional-dependencies-and-normalization)) and denormalisation are a trade-off, not a good-vs-bad pair — neither is always superior.

---

## Part VIII — Scaling and Distributed Databases

### 8.1 Vertical vs Horizontal Scaling

*Source: [W] + [P: LEC-15, LEC-18, LEC-19]*

| | **Vertical scaling (scale-up)** | **Horizontal scaling (scale-out)** |
| --- | --- | --- |
| Idea | Make **one machine** bigger/stronger (e.g. 8 CPU / 32 GB RAM → 32 CPU / 128 GB RAM) | **Add more machines/nodes** to share the load |
| Memory trick **[W]** | Vertical = **UP** → bigger machine | Horizontal = **OUT** → more machines |
| Cost **[P]** | Pocket-friendly only up to a point; cost rises exponentially | Cheaper commodity servers, but harder to design |
| Achieved through | Upgrading RAM/SSD/CPU of the same server | **Sharding** or **replica sets** **[P]** |

> **Clarification [W]:** vertical scaling does not specifically mean increasing disk blocks or tracks; the defining feature is **upgrading the same server**.
>
> **Review note D12:** the SQL-vs-NoSQL table in [9.2](#92-nosql-databases) lists "vertical" for SQL and "horizontal" for NoSQL. That is a tendency, not a rule: the scaling patterns in [8.8](#88-database-scaling-patterns-step-by-step) show relational databases being scaled horizontally with replication and sharding (and LEC-16 lists horizontal scaling of RDBMS as a *difficulty*, not an impossibility).

### 8.2 Replication and Primary–Replica (Master–Slave) Databases

*Source: [W] + [P: LEC-19 Pattern 3, LEC-21]*

**Replication** means maintaining **copies of the database/data** on multiple servers. In the **primary–replica** (also called **master–slave**) model:

- The **primary (master)** holds the true/latest data, so **all writes go to the primary**.
- **Replicas (slaves)** hold copies; **reads are served from replicas**.
- Replication distributes data from the primary to the replicas.
- It safeguards **reliability, availability and latency** and prevents one master being overloaded with both reads and writes.
- This is **Pattern 3 (CQRS — Command Query Responsibility Segregation)** of the scaling patterns **[P]**.

```mermaid
flowchart LR
    APP["App service"] -- "write" --> PR[("Primary / Master")]
    PR -- "replicate" --> R1[("Replica 1 / Slave")]
    PR -- "replicate" --> R2[("Replica 2 / Slave")]
    APP -- "read" --> R1
    APP -- "read" --> R2
```

*How to read it:* writes flow to the primary, replication copies data to replicas, and reads are spread across replicas — so read load is distributed.

#### Synchronous vs asynchronous replication

| | **Synchronous** | **Asynchronous** |
| --- | --- | --- |
| Flow | Write → primary → replica updated → **then** confirm | Write → primary → **confirm quickly** → replica updates later |
| Waits for replica? | Yes (the required acknowledgement) | No |
| Consistency | Stronger | Replicas can temporarily lag |
| Write latency | Higher | Lower |

```mermaid
sequenceDiagram
    participant App
    participant Primary
    participant Replica
    Note over App,Replica: Synchronous replication
    App->>Primary: write
    Primary->>Replica: replicate
    Replica-->>Primary: acknowledge
    Primary-->>App: confirm
    Note over App,Replica: Asynchronous replication
    App->>Primary: write
    Primary-->>App: confirm (quickly)
    Primary->>Replica: replicate later
```

**Replication lag [W]:** with asynchronous replication, a user updates a name from "Swamini" to "Swamini Nikam" on the primary; the replica has not received it yet; the next read goes to the replica and shows the **old** data → stale/inconsistent reads. The PDF's scaling case study notes the same problem: "lag between primary and replica is impacting user experience".

**Important distinctions [W]:** *Horizontal scaling* = add more machines. *Replication* = make copies of data on multiple machines. *Read scaling* = distribute read requests across the copies. They can be used **together**. Database replication differs from merely splitting computation across machines because the servers hold **copies of the same data**.

### 8.3 Clustering and High Availability

*Source: [P: LEC-17] + [W]*

**Database clustering** is combining more than one server or instance connecting to a single database; one server may not be enough for the data or the request load. **[P]** also describes it as "making replica sets" — replicating the same dataset on different servers.

| Advantage **[P]** | Explanation |
| --- | --- |
| **Data redundancy** | The same data on multiple servers; if one fails, data is available elsewhere. (This is *intentional, synchronised* redundancy, not the anomaly-causing kind) |
| **Load balancing** | Allocates workload among the cluster's servers, so more users can be supported and traffic spikes absorbed; no single machine takes every hit. Gives seamless scaling and links directly to high availability |
| **High availability** | The amount of time the database is available. With clustering, load balancing and spare machines reach very high availability; if one server shuts down, the database is still available |

**How it works [P]:** requests are split across many computers so a user request is executed by several systems; if one node fails, another handles the request, so there is little or no chance of total system failure.

> **Best interview distinction [W]:** *Replication primarily means maintaining copies of data on multiple servers. Clustering is about coordinating multiple servers as a system, often to provide high availability and/or distribute workload.* They can be combined — a cluster can use replicated data. **Do not claim "all operations can be done on all servers" as a universal rule:** how reads/writes are distributed depends on the clustering architecture.
>
> **Review note D6:** the PDF's definition of clustering ("making replica sets … replicate the same dataset") is closer to *replication*; the Word document explicitly separates the two. Use the Word document's distinction in interviews.

```mermaid
flowchart TD
    LB["Load balancer"] --> S1["Server 1"]
    LB --> S2["Server 2"]
    LB --> S3["Server 3"]
    S1 --- DB[("Same data replicated on each server")]
    S2 --- DB
    S3 --- DB
    S2 -. "if Server 2 fails, others continue" .-> LB
```

*(Added illustration of the cluster described in the notes.)*

### 8.4 Partitioning

*Source: [P: LEC-18] + [W]*

**Definition:** a big problem is easier to solve when split into smaller sub-problems. Partitioning divides a big database (data and indexes) into smaller, handier slices called **partitions**. Partitioned tables can be used directly by SQL queries without alteration, and DDL can work on the smaller slices instead of the whole giant table.

| Type | Meaning |
| --- | --- |
| **Vertical partitioning** | Slice the relation **column-wise**; need to access different servers to assemble complete tuples |
| **Horizontal partitioning** | Slice the relation **row-wise**; independent chunks of tuples are stored in different servers |

**When to apply [P]:** the dataset is so huge that managing it is tedious; or the number of requests is so large that a single DB server takes too long and response time becomes high.

**Advantages [P]:** parallelism, availability, performance, manageability, reduced cost (scaling up vertically may be costly).

**Partition pruning [W]:** suppose 1 billion employee rows are partitioned by year (2023, 2024, 2025, 2026). For `SELECT * FROM Employee WHERE joining_year = 2026;` the DBMS can mostly access just the **2026 partition** instead of all rows.

> **Important distinction [W]:** partitioning itself is **not** "query optimisation" and does not reduce total storage; it can *help* query performance because only the relevant partition may need to be accessed.
>
> **Review note D5:** the PDF says partitioning divides objects "into separate servers", while the Word document treats partitioning as dividing into logical pieces and **sharding** as distributing those pieces across servers. The Word document's version is used for the comparison table below.

### 8.5 Sharding

*Source: [P: LEC-18] + [W]*

- **Sharding** is the technique to implement **horizontal partitioning** across **different database servers/instances**.
- **Fundamental idea:** instead of all data on one DB instance, split it up and introduce a **routing layer** that forwards each request to the instance holding the data.

```mermaid
flowchart TD
    APP["Application"] --> RT["Routing layer"]
    RT --> A[("Server 1<br/>Shard A")]
    RT --> B[("Server 2<br/>Shard B")]
    RT --> C[("Server 3<br/>Shard C")]
```

| Pros | Cons |
| --- | --- |
| Scalability, availability | **Complexity**: partition mapping, a routing layer, non-uniform data that creates the need for **re-sharding** |
| | Poorly suited to analytical queries, as data is spread across instances (**scatter–gather problem**) |

**Hash-based sharding [W]:** with e.g. `employee_id % 4`, adding another server is hard because the **hash mapping changes**, requiring significant data redistribution and migration.

**Interview answer [W]:** *Sharding distributes data across multiple database servers, improving scalability and spreading storage and workload.*

### 8.6 Distributed Databases

*Source: [P: LEC-18] + [W]*

A **distributed database** is a single **logical** database whose data/processing is spread across **multiple physical locations or servers** connected by a network. *Physically distributed, logically one database.* It is the product of applying optimisation techniques such as clustering, partitioning and sharding.

**Why needed [W]:** one server means limited storage, CPU and RAM; too many requests on one machine; a single failure can affect the whole system; hard to scale further. A distributed database offers **scalability** (add machines), **availability** (with redundancy, another server continues serving) and **performance** (spread the work).

> **Important distinction [W]:** distribution does **not** necessarily mean different data on each server. Data may be **partitioned** (Server 1 → employees 1–1M, Server 2 → 1M–2M, …), **replicated** (each server holds a copy), or both. *Sharding is one way of building a distributed database; the terms are not synonyms.*

**Interview answer [W]:** *A distributed database is a database system in which data or processing is distributed across multiple servers or physical locations, while presenting a logical database to applications; it is used for scalability, availability and distributing workload.*

For the consistency-vs-availability trade-off in distributed databases see [9.4 CAP Theorem](#94-cap-theorem).

### 8.7 Replication vs Clustering vs Partitioning vs Sharding

*Source: synthesised from [W] and [P] distinctions above*

| Concept | Core idea | Same or different data on each server? | Mainly solves |
| --- | --- | --- | --- |
| **Replication** | Keep **copies** of data on several servers | Same data (copies) | Read scaling, availability, fault tolerance |
| **Clustering** | Servers **coordinate as one system** | Depends on architecture (often replicated) | High availability, load distribution |
| **Partitioning** | Divide a database/table into smaller **logical pieces** | Different pieces | Manageability, performance (pruning) |
| **Sharding** | Spread partitions (row-wise) across **different servers** with a routing layer | Different data per shard | Write/storage scalability |
| **Distributed database** | Overall architecture: logical DB over many servers | Partitioned, replicated, or both | Scalability, availability, performance |
| **Vertical scaling** | Bigger single machine | — | Quick capacity increase, limited ceiling |

### 8.8 Database Scaling Patterns (Step by Step)

*Source: [P: LEC-19, slides "Database Scaling Patterns — Step by Step Scaling"]*

**Goal of the lecture:** learn, step by step, *when* to choose which scaling option and which is feasible in practice at the moment.

**Case study — cab-booking app:** a tiny start-up with ~10 customers, a single small-machine DB holding customers, trips, locations, bookings and trip history, and ~1 trip booking every 5 minutes. As the app becomes famous (up to 30 bookings/min) the tiny DB performs poorly: API latency rises, transactions face **deadlock, starvation and frequent failure**, the app feels sluggish and customers are dissatisfied. Solution: apply performance optimisation and scale the system.

| Pattern | Technique | What it does | Load reached next / new problem |
| --- | --- | --- | --- |
| **1** | **Query optimisation and connection pool** | Cache frequently used non-dynamic data (booking history, payment history, user profiles); introduce DB redundancy (or maybe NoSQL); use connection-pool libraries to cache DB connections; multiple app threads can share a DB connection | One more city → ~100 bookings/min |
| **2** | **Vertical scaling (scale-up)** | Upgrade the tiny machine (RAM 2×, SSD 3× …). Pocket-friendly only up to a point; cost rises exponentially | 3 more cities → ~300 bookings/min |
| **3** | **CQRS** | The big machine cannot handle all reads/writes: separate them by physical machine. 2 replicas of the primary; **all reads → replicas, all writes → primary** | 2 more cities → primary cannot handle all writes; primary–replica lag hurts user experience |
| **4** | **Multi-primary replication** | Distribute write requests to replicas too: every machine can be primary and replica; a logical **circular ring**; write to any node; read from any node that replies first to the broadcast | 5 more cities → system in pain again (~50 req/s) |
| **5** | **Partitioning of data by functionality** | Separate e.g. the location tables into a separate DB schema, on separate machines (primary–replica or multi-primary); different DBs host data by functionality; the **backend/application layer joins the results** | Planning expansion to another country |
| **6** | **Horizontal scaling (sharding)** | Multiple shards; e.g. 50 machines with the same schema, each holding part of the data; keep **locality of data**; each machine may have replicas for failure recovery. Hard to apply — "no pain, no gain" | Scaling across continents |
| **7** | **Data-centre-wise partition** | Cross-continent requests have high latency, so distribute traffic across data centres on different continents; enable **cross-data-centre replication** for disaster recovery; always maintains availability | Now plan an IPO |

```mermaid
flowchart TD
    S0["Tiny single DB<br/>~1 booking per 5 min"] -->|"~30 bookings/min: slow, deadlocks"| P1["Pattern 1<br/>Query optimisation + connection pool + caching"]
    P1 -->|"~100/min"| P2["Pattern 2<br/>Vertical scaling (scale-up)"]
    P2 -->|"~300/min"| P3["Pattern 3<br/>CQRS: primary for writes, replicas for reads"]
    P3 -->|"primary overloaded, replication lag"| P4["Pattern 4<br/>Multi-primary replication"]
    P4 -->|"more cities, still in pain"| P5["Pattern 5<br/>Partition data by functionality"]
    P5 -->|"other country / continents"| P6["Pattern 6<br/>Horizontal scaling: sharding"]
    P6 -->|"high cross-continent latency"| P7["Pattern 7<br/>Data-centre-wise partition + cross-DC replication"]
```

*How to read it:* each pattern fixes the bottleneck of the previous one; the order shows *cheap and simple first, hard and powerful last*.

> **Note:** the throughput numbers are the lecture's illustrative figures (bookings per minute vs "~50 req/s" in Pattern 4 use different units in the slides); treat them as a story, not a benchmark.

---

## Part IX — Advanced DBMS Concepts

### 9.1 Types of Databases

*Source: [P: LEC-16]*

| Type | Core idea | Strengths | Weaknesses | Examples |
| --- | --- | --- | --- | --- |
| **Relational** | Based on the relational model (1970s); data in discrete tables joined by foreign keys; SQL for create/read/update/delete | Ubiquitous; highly optimised for structured data; stronger guarantee of normalisation; well-known query language (SQL) | **Scalability issues** (horizontal scaling); as data grows huge the system becomes more complex | MySQL, Microsoft SQL Server, Oracle |
| **Object-oriented** | Based on the OOP paradigm: inheritance, object identity, encapsulation; rich type system incl. structured and collection types; data treated as **objects** | Quick storage/retrieval; handles complex relations and more data types; models advanced real-world problems; works with OOP languages | High complexity → slower read/write/update/delete; limited community support; no views like relational DBs | ObjectDB, GemStone |
| **NoSQL** | Non-tabular, flexible schemas | See [9.2](#92-nosql-databases) | See [9.2](#92-nosql-databases) | MongoDB, Redis, Cassandra, Neo4j |
| **Hierarchical** | **Tree-like**: a root parent with child branches; a parent may have many children but **each child has only one parent**; each field holds one value | Easy to use; one-to-many organisation makes traversal simple and fast (website drop-down menus, folders in Windows); data can be added/deleted without affecting the whole DB; disk storage is also hierarchical, so usable as a physical model | **Inflexible**: cannot model a child with multiple parents; retrieval needs top-to-bottom traversal from the root (time consuming); repetitive storage of data → redundancy | IBM IMS |
| **Network** | **Extension of hierarchical**: a child record can associate with **multiple parents**; organised as a **graph** | Handles complex relations | Maintenance is tedious; M:N links may slow retrieval; little community support | IDS (Integrated Data Store), IDMS, Raima Database Manager, TurboIMAGE |

> **Key distinction (OO vs ER) [P]:** inheritance and, to some extent, complex types exist in the ER model too; **encapsulation and object identity** are what distinguish the object-oriented data model from the ER model.

```mermaid
flowchart TD
    subgraph H["Hierarchical: each child has ONE parent"]
        R["Root"] --> A["Child A"]
        R --> B["Child B"]
        A --> A1["A1"]
        A --> A2["A2"]
        B --> B1["B1"]
    end
    subgraph N["Network: a child can have MANY parents"]
        P1["Parent 1"] --> X["Child X"]
        P1 --> Y["Child Y"]
        P2["Parent 2"] --> Y
        P2 --> Z["Child Z"]
    end
```

*(Simplified illustration. The PDF's network-database figure has more nodes and cannot be reproduced exactly from the extracted text.)*

### 9.2 NoSQL Databases

*Source: [P: LEC-15, LEC-16] + [W]*

**Definition:** NoSQL ("not only SQL") databases are **non-tabular** databases that store data differently from relational tables. NoSQL does **not** mean SQL is completely absent — it means the primary data model is non-relational **[W]**.

**Characteristics [P]:** schema-free / flexible schemas that adjust dynamically; non-tabular structures; handle huge amounts of data (big data); mostly open source; capable of **horizontal scaling**; they just store data in a format other than relational. Main types: **document, key-value, wide-column, graph**.

**History [P]:** NoSQL emerged in the late 2000s as storage cost fell sharply — developers, not storage, became the main cost, so NoSQL optimised for developer productivity. Data became more unstructured (defining a schema in advance was costly), requirements changed fast (need to iterate all the way down to the database), and cloud computing made scale-out, resilience and geo-placement of data attractive (e.g. MongoDB).

#### Advantages **[P]**

| Advantage | Explanation |
| --- | --- |
| **Flexible schema** | RDBMS has a pre-defined schema; changing it on the go is a huge task |
| **Horizontal scaling** | Collections are self-contained and not relationally coupled, so they distribute across nodes without cross-node joins; achieved through **sharding** or **replica sets** |
| **High availability** | Auto-replication; data stored at multiple servers, so if a server fails data is available from another |
| **Easy insert and read** | Data accessed together is stored together (MongoDB rule of thumb), so queries typically need no joins and can be very fast. *But delete/update operations are difficult* |
| **Caching** | Caching mechanism supported |
| **Cloud use cases** | Well suited to cloud applications |

**When to use NoSQL [P]:** fast-paced Agile development; structured and semi-structured data; huge data volumes; scale-out architecture; modern paradigms like microservices and real-time streaming.

#### Four types of NoSQL data models

| Type | How data is stored | Good for | Examples |
| --- | --- | --- | --- |
| **Key–value** | Each element is a key plus a value (like a giant dictionary/map, or a relational table with two columns); compact index structures find a value by key in near-constant time | Shopping carts, user preferences/profiles, user-session data, **caching**, applications built on simple key-based queries | Redis, Amazon DynamoDB, Oracle NoSQL |
| **Column-oriented (columnar / C-store / wide-column)** | Values of a column are stored next to each other; analytics on a few columns can read just those columns; same-type columns compress well | **Analytics**, aggregating a column (e.g. total sales for the year); large-scale distributed workloads | Cassandra, Redshift, Snowflake (as listed in the notes); HBase |
| **Document** | JSON-like documents of field–value pairs (values can be strings, numbers, booleans, arrays, objects) | E-commerce, trading platforms, mobile apps; flexible record structures | MongoDB, CouchDB |
| **Graph** | **Nodes** (e.g. people) and **links/relationships** stored directly as first-class elements; optimised to capture and search connections | Fraud detection, social networks, knowledge graphs, recommendations | Neo4j, Amazon Neptune |

```json
{
  "id": 101,
  "name": "A",
  "skills": ["Java", "SQL"]
}
```

*(Document-store record **[W]**; a key–value record is simply `"user123" → "Swamini"`.)*

> **Review note D4:** the notes list Redshift and Snowflake as examples of a wide-column store. These are generally described as *columnar* analytical warehouses, while Cassandra/HBase are *wide-column* stores. "Column-oriented" and "wide-column" are related but not identical — verify the terminology your course expects.

#### Misconceptions **[P]**

1. *"Relationship data is best suited to relational databases."* NoSQL can store relationship data — it stores it differently, nesting related data inside a single data structure rather than splitting it across tables.
2. *"NoSQL databases don't support ACID transactions."* Some, like MongoDB, do.

#### Disadvantages **[P]**

- **Data redundancy** — models are optimised for queries, not for reducing duplication, so NoSQL databases can be larger (storage is cheap; some support compression).
- **Update and delete operations are costly.**
- No single NoSQL model fits all needs (e.g. graph databases are excellent for relationships but may not support everyday range queries); consider a general-purpose database like MongoDB.
- "Doesn't support ACID properties in general" and "doesn't support data entry with consistency constraints."

> **Review note D3:** the PDF is internally inconsistent on ACID: the misconceptions section and the document-store entry say ACID is supported (e.g. MongoDB), while the disadvantages list says ACID is generally unsupported. Safe wording: *"ACID support varies by NoSQL database; some (such as MongoDB) support transactions, many others trade strict consistency for scale."*

#### SQL vs NoSQL **[P]**

| | SQL databases | NoSQL databases |
| --- | --- | --- |
| Data model | Tables with fixed rows and columns | Document (JSON), key–value pairs, wide-column (rows with dynamic columns), graph (nodes and edges) |
| History | 1970s; focus on reducing data duplication | Late 2000s; focus on scaling and rapid change driven by agile/DevOps |
| Examples | Oracle, MySQL, Microsoft SQL Server, PostgreSQL | MongoDB, CouchDB; Redis, DynamoDB; Cassandra, HBase; Neo4j, Amazon Neptune |
| Primary purpose | General purpose | Document: general purpose. Key–value: large data with simple lookups. Wide-column: large data with predictable query patterns. Graph: traversing relationships |
| Schemas | Fixed | Flexible |
| Scaling | Vertical (scale-up) *(see Review note D12)* | Horizontal (scale-out across commodity servers) |
| ACID | Supported | Not supported, except in DBs like MongoDB *(see D3)* |
| Joins | Typically required | Typically not required |
| Data-to-object mapping | Needs object-relational mapping | Many do not need ORMs; MongoDB documents map directly to data structures in most languages |

#### When to choose which **[W]**

| Choose **RDBMS** when… | Choose **NoSQL** when… |
| --- | --- |
| Structured data + strong relationships + complex transactions + consistency is critical | Huge scale + flexible/changing schema + horizontal scaling + high throughput/availability |
| Example: a **banking system** — you don't want a transaction to partially update related financial data | Examples: real-time applications, large-scale distributed apps, some microservices, streaming systems |

> **Common mistake [W]:** don't say *"NoSQL is always faster than SQL."* Say: *"Performance depends on the workload and data model. NoSQL can be advantageous when its data model avoids expensive joins or supports distributed scaling, while relational databases can be better for relational queries and transactions."*

### 9.3 Views

*Source: [P: LEC-9] + [W]*

**Definition:** a **view** is a database object with no values of its own — a **virtual table** created by a query over one or more tables. It looks like a table (rows and columns) and is used like one, but holds no data. Views are definitions built on top of other tables (or views); if the underlying table changes, the **same changes are reflected in the view**. *Think: view = stored query presented like a table.*

```sql
CREATE VIEW view_name AS SELECT columns FROM tables [WHERE conditions];
ALTER  VIEW view_name AS SELECT columns FROM table WHERE conditions;
DROP   VIEW IF EXISTS view_name;

-- Word-document example
CREATE VIEW employee_summary AS
SELECT employee_id, name, department
FROM Employee;

SELECT * FROM employee_summary;

-- View using a join (PDF example)
CREATE VIEW Trainer AS
SELECT c.course_name, c.trainer, t.email
FROM courses c, contact t
WHERE c.id = t.id;
```

**Why use views [W]:** simplify complex queries; hide unnecessary columns; provide an abstraction layer; help with access control. This is the same idea as the **external (view) level** of the three-schema architecture ([1.4](#14-three-schema-architecture-view-of-data)), where views also act as a security mechanism **[P]**.

> The PDF also notes that table schemas can be imported/exported from files (`.csv` or `.json`).

### 9.4 CAP Theorem

*Source: [P: LEC-20] + [W]*

CAP is a basic and very important concept for **distributed databases**; it helps design an efficient distributed system for a given business need.

| Letter | Property | Meaning |
| --- | --- | --- |
| **C** | **Consistency** | All nodes see the same data at the same time. A read returns the value of the most recent write; data written to one node is replicated to the others |
| **A** | **Availability** | Every request gets a response, regardless of node state, even with several nodes down. No guarantee that the response is the most recent write |
| **P** | **Partition tolerance** | The system keeps working despite a break in communication between nodes (messages dropped or delayed). Requires replicating records across nodes and networks |

**Statement of the theorem:**

- **[P]:** a distributed system can provide only **two of the three** properties simultaneously; the theorem formalises the trade-off between consistency and availability **when there is a partition**.
- **[W]:** *when a network partition occurs, a distributed system cannot simultaneously guarantee both strong consistency and availability, so it must trade one against the other.*

> **Review note D2 (discrepancy in emphasis):** the Word document warns **not** to oversimplify CAP as "you can only ever choose two of C, A and P" — partitions are a fact of life, so the real choice is between C and A *during* a partition. The PDF states the "two of three" form first, then also says the theorem is about the consistency–availability trade-off during a partition. Prefer the Word document's wording in interviews.

| Category | Gives | Gives up | Notes **[P]** | Examples / use |
| --- | --- | --- | --- | --- |
| **CA** | Consistency + availability across all nodes | Partition (fault) tolerance | Partitions are bound to happen in any distributed system, so not very practical; some relational DBs allow C and A, deployed to nodes using replication | MySQL, PostgreSQL |
| **CP** | Consistency + partition tolerance | Availability | On a partition, inconsistent nodes are turned off until it is fixed. In MongoDB **only one primary node receives all writes** in a replica set; secondaries replicate it and one steps in if the primary fails | MongoDB; **banking** (availability matters less than consistency) |
| **AP** | Availability + partition tolerance | Consistency | All nodes stay available during a partition but may not all be updated (stale reads). Nodes sync after the partition is resolved (**eventual consistency**). Cassandra has no primary node | Cassandra, Amazon DynamoDB; apps like **Facebook** (availability over consistency) |

```mermaid
flowchart TD
    N["Network partition occurs"] --> Q{"What does the system prioritise?"}
    Q -- "Consistency" --> CP["CP: wait or turn off inconsistent nodes<br/>(example: MongoDB, banking)"]
    Q -- "Availability" --> AP["AP: keep answering, data may be stale<br/>(example: Cassandra, DynamoDB, social apps)"]
```

*How to read it:* the trade-off appears only when a partition happens; the system then chooses consistency or availability.

> **Added caution:** labelling a database as simply "CP" or "AP" is a simplification — real systems are often configurable. Treat the examples as the notes' typical classifications.

### 9.5 Stored Procedures and Functions

*Source: [W]*

| | Stored procedure | Function |
| --- | --- | --- |
| Definition | A predefined group of SQL statements stored in the database that can be executed when needed | A database function generally performs an operation and **returns a value** |
| Flow | Application → `CALL procedure` → database executes multiple statements | Computes something and returns a value |
| Memory aid | Procedure → **performs an operation** | Function → **computes and returns a value** |

> Exact syntax and restrictions vary by DBMS. **Gap:** the sources give no procedure/function code examples.

### 9.6 Triggers

*Source: [W]*

A **trigger** is automatically executed when a specified database event occurs — you do not call it explicitly; it fires because the event happened.

- Common events: `INSERT`, `UPDATE`, `DELETE`.
- Flow: `INSERT into Employee` → trigger fires → inserts an audit record.
- Example use: automatically record salary changes in an audit table whenever an employee's salary changes.

### 9.7 SQL Injection

*Source: [W]*

**Definition:** a security vulnerability where malicious input changes the intended SQL query. For example, if an application directly concatenates user-provided login input into SQL, an attacker may manipulate the query's logic.

**Prevention [W]:** parameterised queries / prepared statements; proper input validation; least-privilege database accounts; never dynamically concatenate untrusted input into SQL.

> **Added illustration (not in sources)** — concatenation vs a prepared statement in Java/JDBC:

```java
// Vulnerable: user input is concatenated into the SQL text
String q = "SELECT * FROM users WHERE name = '" + name + "' AND pass = '" + pass + "'";

// Safer: input is passed as parameters, never parsed as SQL
PreparedStatement ps = conn.prepareStatement(
        "SELECT * FROM users WHERE name = ? AND pass = ?");
ps.setString(1, name);
ps.setString(2, pass);
ResultSet rs = ps.executeQuery();
```

### 9.8 OLTP vs OLAP

*Source: [W]*

| | **OLTP — Online Transaction Processing** | **OLAP — Online Analytical Processing** |
| --- | --- | --- |
| Purpose | Day-to-day transactions | Analysis and reporting |
| Examples | Bank transfer, online order, ATM withdrawal, ticket booking | "Total sales by region over the last five years?" |
| Workload | Many small transactions; `INSERT`/`UPDATE`/`DELETE`; fast response | Large queries; aggregations |
| Data | Current operational data | Historical data |
| Memory trick | OLTP → **O**perations | OLAP → **A**nalysis |

### 9.9 Row-Oriented vs Column-Oriented Storage

*Source: [W] + [P: LEC-15]*

| | **Row-oriented** | **Column-oriented** |
| --- | --- | --- |
| Storage | A record is stored together: `101 \| Swamini \| ENTC \| 9.1` | Each column is stored together: IDs `101 102 …`, Names `Swamini A …`, CGPA `9.1 8.9 …` |
| Good when | You frequently need the **entire record** | Analytical queries read **a few columns across many rows** |
| Example query | `SELECT * FROM Student WHERE id = 101;` | `SELECT AVG(cgpa) FROM Student;` |
| Extra benefit **[P]** | — | Same-type column values compress efficiently; unwanted columns are not read |

Relates to OLTP (row-oriented) vs OLAP (column-oriented) use cases above, and to the column-oriented NoSQL stores in [9.2](#92-nosql-databases). *(The OLTP/OLAP–storage link is a natural pairing, but neither source states it explicitly.)*

---

## Part X — Quick Revision and Interview Preparation

> This part is a final checklist, not a replacement for the detailed sections. Each row links back to where the topic is explained.

### 10.1 Important Definitions

| Term | One-line definition | Details |
| --- | --- | --- |
| Data / Information | Raw facts / data in context that supports decisions | [1.1](#11-data-and-information) |
| DBMS | Interrelated data plus programs to store and retrieve it conveniently and efficiently | [1.2](#12-database-and-dbms) |
| Schema / Instance | Structural design (changes rarely) / data at a moment (changes often) | [1.5](#15-schema-vs-instance) |
| Physical / Logical data independence | Storage changes don't affect the logical schema / logical changes don't affect views and apps | [1.6](#16-data-independence) |
| Entity / Entity set | Distinguishable real-world object / set of same-type entities | [2.1](#21-entity-relationship-er-model) |
| Weak entity | Cannot be identified by its own attributes; depends on an owner entity | [2.1](#21-entity-relationship-er-model) |
| Degree / Cardinality (relationship) | Number of participating entity sets / number of entities of one set related to another | [2.3](#23-relationships) |
| Degree / Cardinality (table) | Number of columns / number of rows | [2.7](#27-relational-model--terminology) |
| Super / Candidate / Primary / Alternate / Foreign key | Unique identifier / minimal super key / chosen candidate key / other candidate keys / reference to another table's PK | [2.8](#28-keys) |
| Functional dependency | `X → Y`: same X ⇒ same Y | [4.1](#41-functional-dependencies-fds) |
| Normalisation | Organising tables to cut redundancy and anomalies | [4.2](#42-why-normalise-anomalies) |
| Transaction | Logical unit of work, all-or-nothing | [5.1](#51-what-is-a-transaction) |
| ACID | Atomicity, Consistency, Isolation, Durability | [5.2](#52-acid-properties) |
| Index | Data structure that cuts disk accesses by locating data quickly | [7.1](#71-why-indexing) |
| Replication | Copies of data on multiple servers | [8.2](#82-replication-and-primaryreplica-masterslave-databases) |
| Partitioning / Sharding | Splitting data into pieces / spreading row-wise pieces across servers with a router | [8.4](#84-partitioning), [8.5](#85-sharding) |
| Distributed database | Logically one database physically spread over servers | [8.6](#86-distributed-databases) |
| CAP | During a partition choose consistency or availability | [9.4](#94-cap-theorem) |
| View | Virtual table defined by a query | [9.3](#93-views) |
| Trigger | Code that runs automatically on INSERT/UPDATE/DELETE | [9.6](#96-triggers) |

### 10.2 Frequently Confused Concepts

| Pair | How to tell them apart |
| --- | --- |
| Data vs information | Raw facts vs facts in context |
| Schema vs instance | Blueprint vs current contents |
| Physical vs logical independence | Storage level vs logical-schema level (physical is easier) |
| Degree vs mapping cardinality | Number of participants vs how many of one relate to the other |
| Partial vs total participation | Optional (single line) vs mandatory (double line) |
| Specialisation vs generalisation | Top-down split vs bottom-up merge |
| Composite attribute vs composite key | One attribute split into parts vs a key made of several attributes |
| Super key vs candidate key | Any unique set vs minimal unique set |
| DDL vs DML | Changes structure vs changes rows |
| DELETE vs TRUNCATE vs DROP | Some/all rows with WHERE vs all rows, keep structure vs remove the table |
| WHERE vs HAVING | Filters rows before grouping vs filters groups after grouping |
| JOIN vs set operation | Column-wise (horizontal) vs row-wise (vertical) |
| UNION vs UNION ALL | Distinct rows vs keeps duplicates |
| Trivial vs non-trivial FD | Y ⊆ X vs Y ⊄ X |
| 3NF vs BCNF | 3NF allows a prime RHS with a non-superkey LHS; BCNF requires a super key LHS |
| Non-repeatable read vs phantom read | Same **row** changes vs same **query** returns different **rows** |
| Dirty read vs non-repeatable read | Reading **uncommitted** data vs reading the same row twice after another **committed** change |
| Locking vs MVCC | Conflicting transactions wait vs readers use an older committed version |
| Clustered vs non-clustered index | Orders the table rows (one) vs separate structure with pointers (many) |
| Dense vs sparse index | Entry for every key value vs entries for some |
| Vertical vs horizontal scaling | Bigger machine vs more machines |
| Vertical vs horizontal partitioning | Split by columns vs split by rows |
| Replication vs clustering | Copies of data vs servers coordinating as one system |
| Partitioning vs sharding | Logical pieces vs pieces distributed across servers |
| Synchronous vs asynchronous replication | Wait for replica (consistent, slower) vs confirm first (fast, may lag) |
| OLTP vs OLAP | Day-to-day transactions vs analysis |
| Row vs column storage | Whole record together vs each column together |
| Procedure vs function | Performs an operation vs returns a value |
| Procedure/function vs trigger | Called explicitly vs fires automatically on an event |

### 10.3 Key Rules and Conditions

| Topic | Rule |
| --- | --- |
| Primary key | Unique + NOT NULL, one per table |
| `UNIQUE` | Can be NULL; many per table |
| Candidate key | Minimal super key; value not NULL |
| Referential integrity | FK value must exist in the parent PK or be NULL |
| Weak entity | Total participation; PK = owner's PK + partial discriminator |
| 1NF | Atomic cells, no multi-valued attributes |
| 2NF | 1NF + no partial dependency (matters only with a composite key) |
| 3NF | 2NF + no transitive dependency |
| BCNF | 3NF + every determinant of a non-trivial FD is a super key |
| Atomicity | All or none |
| After `COMMIT` | Changes survive crashes; no rollback from the committed state |
| Isolation ladder | Read Uncommitted → Read Committed → Repeatable Read → Serializable (stronger = fewer anomalies, less concurrency) |
| Locks | S–S compatible; S–X and X–X conflict |
| Indexes | Faster reads, slower writes, extra space |
| Composite index | Column order matters (leftmost column first) |
| Shadow copy | Commit point = db-pointer written to disk |
| Deferred vs immediate logging | Deferred: ignore or redo. Immediate: undo (old value) or redo (new value) |
| CAP | Under a partition, choose C or A |

### 10.4 Important SQL Syntax

```sql
-- Database
CREATE DATABASE IF NOT EXISTS db;  USE db;  SHOW DATABASES;  SHOW TABLES;  DROP DATABASE IF EXISTS db;

-- Table with constraints
CREATE TABLE t (
    id    INT PRIMARY KEY,
    email VARCHAR(100) UNIQUE,
    age   INT NOT NULL,
    rate  DOUBLE DEFAULT 4.25,
    ref   INT,
    CONSTRAINT age_check CHECK (age > 12),
    FOREIGN KEY (ref) REFERENCES other(id) ON DELETE CASCADE   -- or ON DELETE SET NULL
);

-- Alter
ALTER TABLE t ADD c INT;
ALTER TABLE t MODIFY c BIGINT;
ALTER TABLE t CHANGE COLUMN c c2 INT;
ALTER TABLE t DROP COLUMN c2;
ALTER TABLE t RENAME TO t_new;

-- DML
INSERT INTO t (id, age) VALUES (1, 20), (2, 21);
UPDATE t SET age = age + 1 WHERE id = 1;
DELETE FROM t WHERE id = 1;
REPLACE INTO t (id, age) VALUES (1, 30);
TRUNCATE TABLE t;   DROP TABLE t;

-- Query
SELECT DISTINCT col FROM t
WHERE age BETWEEN 18 AND 30 AND name LIKE 'S%' AND city IN ('Pune','Mumbai') AND x IS NOT NULL
GROUP BY col
HAVING COUNT(*) > 1
ORDER BY col DESC;

-- Joins
SELECT * FROM a INNER JOIN b ON a.id = b.a_id;
SELECT * FROM a LEFT  JOIN b ON a.id = b.a_id;
SELECT * FROM a RIGHT JOIN b ON a.id = b.a_id;
SELECT * FROM a CROSS JOIN b;
-- FULL JOIN (MySQL): LEFT JOIN ... UNION ... RIGHT JOIN

-- Subquery / view / index
SELECT * FROM a WHERE x IN (SELECT x FROM b);
CREATE VIEW v AS SELECT id, name FROM t;
CREATE INDEX idx_dept_salary ON Employee(department, salary);

-- Transactions
START TRANSACTION;  SAVEPOINT sp1;  ROLLBACK TO sp1;  COMMIT;
GRANT SELECT ON db.t TO 'user'@'host';  REVOKE SELECT ON db.t FROM 'user'@'host';
```

> **Added clarification:** `ROLLBACK TO sp1`, the `GRANT`/`REVOKE` argument forms and `CREATE INDEX` on a composite key are standard MySQL syntax shown for completeness; the sources only name the commands (`CREATE INDEX` appears in the Word document).

**Logical execution order:** `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT/OFFSET` (see Review note D1).

### 10.5 Essential Notation

| Notation | Meaning |
| --- | --- |
| `X → Y` | X functionally determines Y (X = determinant, Y = dependent) |
| `A ⊇ B ⇒ A → B` | Reflexivity |
| `A → B ⇒ AX → BX` | Augmentation |
| `A → B, B → C ⇒ A → C` | Transitivity |
| `T1[X] = T2[X] ⇒ T1[Y] = T2[Y]` | Formal FD definition |
| `X⁺` | Attribute closure *(used in 4.6 as an added clarification)* |
| Degree / Cardinality | Columns / rows of a relation |
| `employee_id % 4` | Hash-based shard selection |

### 10.6 Common Mistakes and Misconceptions

- **"NoSQL is always faster than SQL."** False — depends on workload and data model.
- **"CAP means pick any two of three."** The accurate statement is the C-vs-A trade-off *during a partition*.
- **"NoSQL has no ACID."** Some NoSQL databases (e.g. MongoDB) support ACID transactions.
- **"NoSQL can't store relationships."** It can — nested data or graph databases do.
- **"Partitioning is query optimisation."** It can *help* performance (pruning) but isn't optimisation by itself.
- **"Vertical scaling = more disk blocks."** It means upgrading the same server.
- **"Replication = clustering."** Replication is copies of data; clustering coordinates servers as one system.
- **"Distributed database = different data on every server."** Data may be partitioned, replicated, or both.
- **"All operations can be done on all cluster servers."** Depends on the architecture.
- **"Rollback always returns to the start."** Only to the last `COMMIT` or `SAVEPOINT`.
- **"Use `= NULL`."** Use `IS NULL`.
- **"BCNF = every determinant is a candidate key."** The correct condition is **super key**.
- **"2NF always needs checking."** A single-attribute primary key cannot have a partial dependency.
- **Mixing up non-repeatable and phantom reads.** Row changed vs result set changed.
- **"More indexes are always better."** They slow `INSERT`/`UPDATE`/`DELETE` and cost space.
- **"Joins are always faster than subqueries."** A rule of thumb only — optimisers may rewrite queries.
- **"Normalise everything / denormalise for speed" as absolutes.** It is a trade-off.

### 10.7 Interview-Ready Explanations

| Question | Answer |
| --- | --- |
| What is a DBMS? | Software that manages interrelated data and provides convenient, efficient ways to store, retrieve, insert, update and delete it while keeping it consistent, secure and controlled for many users. |
| Why DBMS over file systems? | It removes redundancy/inconsistency, difficult access, data isolation, integrity, atomicity, concurrent-access and security problems of file systems. |
| What is data independence? | Changes at one level don't affect higher levels: physical independence (storage) and logical independence (logical schema). Physical is easier to achieve. |
| Super key vs candidate key? | A super key uniquely identifies tuples and may contain extra attributes; a candidate key is a minimal super key. Every candidate key is a super key, not vice versa. |
| What is normalisation? | Organising data into well-structured tables to reduce redundancy, eliminate insert/update/delete anomalies and improve consistency. |
| 3NF vs BCNF? | 3NF permits an FD whose right side is a prime attribute even if the left side isn't a super key; BCNF removes that exception and needs every determinant to be a super key. |
| Explain ACID. | Atomicity (all or nothing), Consistency (valid state to valid state), Isolation (as if running alone), Durability (committed changes persist after crashes). |
| Dirty vs non-repeatable vs phantom? | Dirty: read uncommitted data. Non-repeatable: same row, different value on re-read. Phantom: same query, different set of rows. |
| Why do we need indexes, and what do they cost? | They reduce disk accesses for reads; they cost storage and slow inserts, updates and deletes. |
| Composite index order? | Leading column matters; an index on `(department, salary)` serves `department` or `department + salary` filters, not salary alone. |
| Why connection pooling? | Creating/closing a connection per request is costly; a pool reuses connections and limits concurrent connections. |
| What is caching and its catch? | Serving hot data from a faster layer to cut DB load; the risk is stale data (cache invalidation). |
| Normalisation vs denormalisation? | Normalisation favours consistency and low redundancy; denormalisation adds redundancy to save joins in read-heavy systems, at the cost of keeping copies consistent. |
| Replication vs clustering vs sharding? | Replication copies data; clustering coordinates servers for availability/load; sharding splits data across servers with a router. |
| Synchronous vs asynchronous replication? | Synchronous waits for replicas (stronger consistency, higher latency); asynchronous confirms first and replicas may lag (stale reads). |
| What is CAP? | When a network partition occurs, a distributed system can't guarantee both strong consistency and availability, so it trades one for the other. |
| SQL vs NoSQL? | SQL: structured, fixed schema, joins, strong transactions. NoSQL: flexible schema, horizontal scaling, availability. Choose by workload. |
| What is SQL injection and how to prevent it? | Malicious input altering the intended query. Prevent with parameterised queries/prepared statements, validation, least-privilege accounts, no string concatenation. |
| OLTP vs OLAP? | OLTP: many small day-to-day transactions on current data. OLAP: large analytical queries on historical data. |

### 10.8 Scenario-Based Questions and Answers

**1. A cab-booking app slows down at ~30 bookings/minute, with deadlocks and failing transactions. What do you do?**
Start cheap: optimise queries, cache stable data (booking history, profiles), use a connection pool. If load keeps growing, scale up the machine (RAM/SSD), then separate reads and writes with primary–replica (CQRS), then consider multi-primary, functional partitioning and finally sharding. *(Patterns 1–6, [8.8](#88-database-scaling-patterns-step-by-step).)*

**2. Users update their name but still see the old one. Why?**
Likely **asynchronous replication lag** — the read went to a replica that had not received the write yet. Synchronous replication gives stronger consistency but costs write latency. *([8.2](#82-replication-and-primaryreplica-masterslave-databases).)*

**3. Banking system vs social-media feed — which database approach?**
Banking: relational/CP-style — consistency and transactions matter more than availability during a partition. Social feed: AP-style (e.g. Cassandra/DynamoDB) — availability matters more, eventual consistency is acceptable. *([9.2](#92-nosql-databases), [9.4](#94-cap-theorem).)*

**4. Two people withdraw from the same account at once and the balance ends wrong. What happened and how is it prevented?**
A **lost update** (isolation failure). Prevent with proper isolation/concurrency control — e.g. locking (an X-lock for the writer) or MVCC for readers. *([6.2](#62-concurrency-problems-anomalies), [6.4](#64-concurrency-control-mechanisms).)*

**5. A query filters `department = 'IT' AND salary > 50000` often. Which index?**
A composite index on `(department, salary)`, with `department` first. An index only on `salary`, or with the columns reversed, serves this query differently. Remember the write-cost trade-off. *([7.5](#75-composite-index-and-column-order).)*

**6. A `COURSE(Student, Course, Instructor)` table has `Instructor → Course`. Which normal form is it in?**
In 3NF (the right side `Course` is prime) but **not** BCNF (`Instructor` is not a super key). Decompose into `(Instructor, Course)` and `(Student, Instructor)`; note that `(Student, Course) → Instructor` is then no longer enforceable in one table. *([4.6](#46-boyce-codd-normal-form-bcnf).)*

**7. A table has a billion rows and most queries filter by year. What helps?**
Partition by year so the DBMS can access only the relevant partition (**partition pruning**). If one server still can't cope, shard across servers. *([8.4](#84-partitioning), [8.5](#85-sharding).)*

**8. A login form builds SQL by string concatenation. What is wrong?**
It's open to **SQL injection**. Use prepared statements/parameterised queries, validate input and use least-privilege DB accounts. *([9.7](#97-sql-injection).)*

**9. A read-heavy report needs a customer name with every order and the join is slow. Options?**
Add suitable indexes, cache results, or **denormalise** by storing `customer_name` in `Order` — accepting duplicated data that must stay consistent. *([7.6](#76-when-indexes-help-and-when-they-hurt), [7.9](#79-caching), [7.10](#710-normalisation-vs-denormalisation).)*

**10. Should I add an index to a 50-row table?**
Probably little benefit — scanning a very small table is already cheap, and every index adds write cost. *([7.6](#76-when-indexes-help-and-when-they-hurt).)*

### 10.9 Final Revision Checklist

- [ ] Three schema levels, data independence (with examples)
- [ ] Schema vs instance; DBA duties; T1/T2/T3 architectures
- [ ] ER: attribute types, degree, cardinality, participation, weak entity, specialisation/generalisation/aggregation
- [ ] ER → relational mapping rules (weak, multi-valued, composite, generalisation methods 1 and 2)
- [ ] All keys; the `Student(RollNo, Aadhaar, Email, Name)` example; integrity constraints
- [ ] DDL/DML/DQL/DCL/TCL; DELETE vs TRUNCATE vs DROP; WHERE vs HAVING; execution order
- [ ] All join types, set operations, correlated subquery, views
- [ ] FD notation, Armstrong's axioms, trivial/non-trivial
- [ ] Anomalies; 1NF, 2NF, 3NF, BCNF with the worked examples; 3NF vs BCNF
- [ ] ACID with examples; transaction state diagram
- [ ] Shadow copy; deferred vs immediate log-based recovery
- [ ] Four concurrency anomalies; four isolation levels; S/X locks; MVCC; deadlock
- [ ] Indexes: dense/sparse, clustered/non-clustered, composite order, costs
- [ ] Query optimiser, connection pool, caching, denormalisation
- [ ] Vertical vs horizontal scaling; replication (sync/async, lag); clustering; partitioning; sharding; distributed DB
- [ ] Scaling patterns 1–7
- [ ] NoSQL four types, SQL vs NoSQL choice, CAP
- [ ] Procedures/functions, triggers, SQL injection, OLTP vs OLAP, row vs column storage

---

## Appendix — Topics Not Covered by the Sources

Neither the Word document nor the PDF covers the following. They are listed so you know what to study from another source (or ask to have added as a clearly separate, labelled supplement). Nothing below was invented or attributed to the sources.

| Area | Not covered |
| --- | --- |
| Fundamentals | Formal classification of database users |
| ER / relational | Mapping rules for ordinary 1:1, 1:N, M:N relationship sets; relational algebra and relational calculus |
| SQL | Expected outputs for most queries; stored procedure/function code; trigger code; `EXPLAIN`; window functions |
| Normalisation | Attribute-closure procedure and systematic candidate-key finding; canonical/minimal cover; lossless-join and dependency-preservation tests; 4NF/5NF; multivalued dependencies |
| Transactions | Checkpoints; write-ahead-logging details; log-record formats; ARIES-style recovery |
| Concurrency | Schedules (serial vs concurrent); conflict operations; conflict/view serializability; precedence graphs and cycle detection; recoverable/cascadeless/strict schedules; two-phase locking (basic, strict, rigorous); deadlock prevention/detection/recovery; starvation; timestamp ordering |
| Indexing | B-Tree vs B+ Tree; hashing; index selectivity; full table scans vs index scans; execution-plan reading |
| Scaling | Consistent hashing; consensus/quorum protocols; load-balancer algorithms |
| Advanced | Data warehousing and star/snowflake schemas; detailed MVCC implementation |

> The PDF's lecture numbering also skips **LEC-5, LEC-6, LEC-10** — see `SOURCE_COVERAGE_REPORT.md` (item D18) in case those lectures held material you expected here.

---

*End of guide.*
