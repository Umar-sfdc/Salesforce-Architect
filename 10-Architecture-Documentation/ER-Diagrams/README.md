# ER Diagrams (Entity Relationship Diagrams)

## 1. Overview

An **Entity Relationship Diagram (ERD)** visually represents the
structure of a database, including its entities, attributes, and
relationships.

It is used during data modeling to plan how information will be stored
and connected before implementation.

## 2. Why Does It Exist?

ER diagrams help teams:

-   Understand and communicate database structure.
-   Identify entities, attributes, and relationships.
-   Reduce unnecessary data duplication.
-   Detect design issues before implementation.
-   Plan data models that can evolve as requirements grow.

## 3. Core Concepts

  -----------------------------------------------------------------------
  Concept                             Meaning
  ----------------------------------- -----------------------------------
  Entity                              A real-world object represented in
                                      a database, usually a table.

  Attribute                           A property of an entity, usually a
                                      column.

  Primary Key (PK)                    Uniquely identifies each record.

  Foreign Key (FK)                    References a key in another table
                                      to connect records.

  Cardinality                         Defines how many records can
                                      participate in a relationship.

  Optionality                         Defines whether participation in a
                                      relationship is mandatory.

  Junction Entity                     Connects two entities in a
                                      many-to-many relationship.

  Normalization                       Organizes data to reduce redundancy
                                      and data anomalies.
  -----------------------------------------------------------------------

### Relationship Types

-   **One-to-One (1:1):** One record relates to at most one record in
    another entity.
-   **One-to-Many (1:N):** One parent record can relate to multiple
    child records.
-   **Many-to-Many (M:N):** Multiple records on both sides can relate;
    commonly implemented using a junction table.

Example: Students and Courses have a many-to-many relationship,
implemented through an Enrollment entity.

### Common ERD Notations

  Symbol        Meaning
  ------------- ------------------------
  Rectangle     Entity
  Line          Relationship
  `PK`          Primary key
  `FK`          Foreign key
  Crow's foot   Many
  Circle        Optional participation
  Bar           One

## 4. Internal Working

An ERD is a design blueprint; it does not create or execute database
records by itself.

Typical workflow:

1.  Gather business requirements.
2.  Identify entities and attributes.
3.  Define primary keys.
4.  Identify relationships and cardinality.
5.  Apply normalization where appropriate.
6.  Create the ERD.
7.  Convert the model into database tables and constraints.

For example, a one-to-many relationship between `Tenant` and
`Lease_Agreement` is commonly implemented by placing `Tenant_ID` as a
foreign key in `Lease_Agreement`.

## 5. Practical Implementation

### Example: Property Management System

A property management application may contain:

  -----------------------------------------------------------------------
  Entity                              Important Attributes
  ----------------------------------- -----------------------------------
  Building                            `Building_ID (PK)`, Name, City

  Tenant                              `Tenant_ID (PK)`, Name, Email

  Lease Agreement                     `Lease_ID (PK)`,
                                      `Building_ID (FK)`,
                                      `Tenant_ID (FK)`, Start_Date

  Rent Schedule                       `Schedule_ID (PK)`,
                                      `Lease_ID (FK)`, Due_Date, Amount

  Payment                             `Payment_ID (PK)`,
                                      `Schedule_ID (FK)`, Payment_Date,
                                      Amount
  -----------------------------------------------------------------------

### Relationships

-   One Building can have many Lease Agreements.
-   One Tenant can sign many Lease Agreements.
-   One Lease Agreement can generate many Rent Schedules.
-   One Rent Schedule can receive multiple Payments.

### ER Diagram

``` mermaid
erDiagram
    BUILDING ||--o{ LEASE_AGREEMENT : contains
    TENANT ||--o{ LEASE_AGREEMENT : signs
    LEASE_AGREEMENT ||--o{ RENT_SCHEDULE : generates
    RENT_SCHEDULE ||--o{ PAYMENT : receives

    BUILDING {
        int Building_ID PK
        string Name
        string City
    }

    TENANT {
        int Tenant_ID PK
        string Name
        string Email
    }

    LEASE_AGREEMENT {
        int Lease_ID PK
        int Building_ID FK
        int Tenant_ID FK
        date Start_Date
    }

    RENT_SCHEDULE {
        int Schedule_ID PK
        int Lease_ID FK
        date Due_Date
        decimal Amount
    }

    PAYMENT {
        int Payment_ID PK
        int Schedule_ID FK
        date Payment_Date
        decimal Amount
    }
```

### SQL Example

``` sql
CREATE TABLE Tenant (
    Tenant_ID INT PRIMARY KEY,
    Tenant_Name VARCHAR(100) NOT NULL,
    Email VARCHAR(100) UNIQUE
);

CREATE TABLE Lease_Agreement (
    Lease_ID INT PRIMARY KEY,
    Tenant_ID INT NOT NULL,
    Start_Date DATE NOT NULL,
    FOREIGN KEY (Tenant_ID) REFERENCES Tenant(Tenant_ID)
);
```

### Salesforce Mapping

  ERD Concept                Salesforce Equivalent
  -------------------------- --------------------------------------
  Entity                     Object
  Attribute                  Field
  Record                     Record
  Foreign-key relationship   Lookup or Master-Detail relationship
  Junction entity            Junction Object

Choose Lookup or Master-Detail based on ownership, sharing, deletion
behavior, and roll-up summary requirements. Salesforce many-to-many
relationships are commonly implemented using a junction object.

## 6. Architecture Perspective

### When to Use

-   Designing a new application or database.
-   Planning Salesforce objects and relationships.
-   Designing integrations and data migrations.
-   Reviewing data duplication and integrity.
-   Documenting an existing data model.

### When an ERD Is Not Enough

Use other diagrams when you need to explain application behavior,
workflows, API communication, infrastructure, or data movement.

  Requirement                Diagram
  -------------------------- --------------------
  Database structure         ER Diagram
  Application interactions   Sequence Diagram
  Business workflow          Activity Diagram
  System components          Component Diagram
  Infrastructure             Deployment Diagram
  Data movement              Data Flow Diagram

### Trade-offs and Scalability

**Benefits** - Makes data structures easier to understand. - Helps
identify missing relationships and duplicated data. - Improves
communication between technical and business teams.

**Limitations** - Large diagrams can become difficult to maintain. - An
ERD does not describe application behavior. - A good ERD does not
automatically guarantee database performance.

For scale, also consider indexing, query patterns, data volume,
archival, partitioning, and transaction requirements. In Salesforce,
consider governor limits, data skew, sharing recalculation, SOQL
selectivity, and Large Data Volume (LDV).

## 7. Common Mistakes

-   Missing or unsuitable primary keys.
-   Incorrect relationship cardinality or optionality.
-   Storing multiple values in one field.
-   Failing to use a junction entity for many-to-many relationships.
-   Duplicating data unnecessarily.
-   Ignoring deletion behavior and referential integrity.
-   Treating an ERD as a complete description of business logic.
-   Not updating diagrams when the schema changes.

**Edge case:** A recursive relationship occurs when an entity relates to
itself. For example, an Employee record may contain a `Manager_ID` that
references another Employee.

## 8. Real-World Scenarios

  Industry         Example Entities
  ---------------- -------------------------------------
  Banking          Customer, Account, Transaction
  E-commerce       Customer, Order, Product
  Healthcare       Patient, Doctor, Appointment
  Education        Student, Course, Enrollment
  Real Estate      Building, Tenant, Lease
  Salesforce CRM   Account, Contact, Opportunity, Case

## 9. Interview Questions

### Beginner

1.  What is an ER diagram?
2.  What is the difference between an entity and an attribute?
3.  What are primary and foreign keys?
4.  Explain 1:1, 1:N, and M:N relationships.

### Intermediate

5.  How do you implement a many-to-many relationship?
6.  What is normalization?
7.  What is the difference between cardinality and optionality?
8.  What is a recursive relationship?

### Advanced

9.  Explain conceptual, logical, and physical data models.
10. How would you design a data model for a multi-tenant SaaS
    application?
11. How do you design a Salesforce many-to-many relationship?
12. What data-model considerations matter for millions of records?

## 10. References

### Salesforce

-   [Salesforce Architect: Data Model
    Notation](https://architect.salesforce.com/docs/architect/reference-diagrams/guide/data-model-notation.html)
-   [Salesforce Data Model
    Gallery](https://developer.salesforce.com/docs/platform/object-reference/guide/data-model.html)
-   [Trailhead: Object
    Relationships](https://trailhead.salesforce.com/content/learn/modules/data_modeling/object_relationships)

### ERD Tools

-   [Lucidchart](https://www.lucidchart.com/) --- Diagramming tool; free
    plan has limitations.
-   [diagrams.net (draw.io)](https://app.diagrams.net/) --- Free
    diagramming tool.
-   [dbdiagram.io](https://dbdiagram.io/) --- Text-based database
    diagramming; free plan available.
-   [ERDPlus](https://erdplus.com/) --- Free educational data-modeling
    tool.
-   [Mermaid Live Editor](https://mermaid.live/) --- Create ER diagrams
    from text.
-   [DBeaver](https://dbeaver.io/) --- Free, open-source database tool
    with diagram features.

### Technical Documentation

-   [Mermaid ER Diagram
    Syntax](https://mermaid.js.org/syntax/entityRelationshipDiagram.html)
-   [Lucidchart ER Diagram
    Guide](https://www.lucidchart.com/pages/er-diagrams)

------------------------------------------------------------------------
