# Driving School Management System — Oracle Database

Relational database schema and SQL/PL/SQL implementation designed to manage daily operations of a driving school, including student enrollments, theoretical and practical driving lessons, instructor schedules, vehicle fleet availability, and financial settlements.

## Architecture & Scope

* **Conceptual & Logical Model:** Entity-Relationship Diagram (ERD) created in Barker notation (11 core entities).
* **Relational Schema:** Manually transformed into 13 normalized tables (including associative tables for M:N relationships) using native Oracle data types (`NUMBER`, `VARCHAR2`, `DATE`, `TIMESTAMP`).
* **Data Integrity:** Enforced via primary keys, foreign keys, `UNIQUE` constraints, and domain-specific `CHECK` constraints (e.g., lesson duration rules, minimum hourly rates, valid status transitions).
* **Performance & Helpers:** Explicit sequences (`SEQUENCE`) for surrogate key generation and composite indexes (`INDEX`) on foreign keys and high-selectivity search columns.

## Project Structure

```text
├── docs/          # ER and Relational diagrams (PDF)
├── sql/           # Oracle SQL DDL, DML test data, and PL/SQL scripts
└── README.md
