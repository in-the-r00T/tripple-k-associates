# Triple K Associates – Entity Catalogue

## 1. Introduction

This document identifies the entities associated with the Triple K Associates law library records. It defines their identifiers, attributes, and relationships with library records.

## 2. Identifier Definitions

The following identifier conventions are used:

| Identifier | Description |
|---|---|
| PK | Primary Key: uniquely identifies each record in a table. |
| FK | Foreign Key: references a primary key in another table. |
| Composite PK | A primary key consisting of multiple columns. |

### Identifier Naming Convention

- Entity identifiers use the prefix `ENT` followed by a sequential number.
- Library record identifiers use the prefix `LAW` followed by a sequential number.

Examples:
- `ENT001` – Republic of Kenya
- `ENT002` – Government of Kenya
- `LAW001` – The Constitution of Kenya, 2010

## 3. Entity Definitions and Attributes

### ENT001 – Republic of Kenya

- **Entity:** Republic of Kenya
- **Identifier:** ENT001 (PK)
- **Attributes:**
  - Entity Type: Sovereign State
  - Jurisdiction: Kenya
  - Related Records: LAW001–LAW012

### ENT002 – Government of Kenya

- **Entity:** Government of Kenya
- **Identifier:** ENT002 (PK)
- **Attributes:**
  - Entity Type: Government Authority
  - Jurisdiction: Kenya
  - Related Records: LAW001–LAW012

### ENT003 – East African Community

- **Entity:** East African Community
- **Identifier:** ENT003 (PK)
- **Attributes:**
  - Entity Type: Regional Intergovernmental Organization
  - Jurisdiction: East Africa
  - Related Records: LAW013

### ENT004 – Supreme Court of Kenya

- **Entity:** Supreme Court of Kenya
- **Identifier:** ENT004 (PK)
- **Attributes:**
  - Entity Type: Judicial Institution
  - Jurisdiction: Kenya
  - Related Records: LAW014

### ENT005 – Kenya Law

- **Entity:** Kenya Law
- **Identifier:** ENT005 (PK)
- **Attributes:**
  - Entity Type: Legal Information Service
  - Jurisdiction: Kenya
  - Related Records: LAW015

### ENT006 – National Council for Law Reporting

- **Entity:** National Council for Law Reporting
- **Identifier:** ENT006 (PK)
- **Attributes:**
  - Entity Type: Statutory Legal Institution
  - Jurisdiction: Kenya
  - Related Records: LAW001, LAW014, LAW015

### ENT007 – Government Printer

- **Entity:** Government Printer
- **Identifier:** ENT007 (PK)
- **Attributes:**
  - Entity Type: Government Publishing Institution
  - Jurisdiction: Kenya
  - Related Records: LAW002–LAW012

## 4. Example Library Records Table

The following table demonstrates how library records can be represented in a database.

**Table Name: library_records**

| Record ID (PK) | Title | Category | Publication Year | Availability | Shelf Location |
|---|---|---|---|---|---|
| LAW001 | The Constitution of Kenya, 2010 | Constitutional Law | 2010 | Available | CL-001 |
| LAW002 | The Penal Code (Cap. 63) | Criminal Law | 1930 | Available | CR-001 |
| LAW003 | The Civil Procedure Act (Cap. 21) | Civil Procedure | 1924 | Available | CP-001 |
| LAW004 | The Evidence Act (Cap. 80) | Law of Evidence | 1963 | Available | EV-001 |
| LAW005 | The Companies Act, 2015 | Corporate Law | 2015 | Available | CO-001 |
| LAW006 | The Employment Act, 2007 | Employment Law | 2007 | Available | EL-001 |
| LAW007 | The Land Act, 2012 | Land and Property Law | 2012 | Available | LL-001 |
| LAW008 | The Law of Contract Act (Cap. 23) | Contract Law | 1961 | Available | CT-001 |
| LAW009 | The Advocates Act (Cap. 16) | Legal Practice | 1989 | Available | LP-001 |
| LAW010 | The Arbitration Act, 1995 | Alternative Dispute Resolution | 1995 | Available | AR-001 |
| LAW011 | Environmental Management and Co-ordination Act, 1999 | Environmental Law | 1999 | Available | EN-001 |
| LAW012 | The Data Protection Act, 2019 | Data Protection Law | 2019 | Available | DP-001 |
| LAW013 | Treaty for the Establishment of the East African Community | Regional Law | 1999 | Available | IL-001 |
| LAW014 | Supreme Court Decisions and Judgments | Case Law | 2011 | Available | CJ-001 |
| LAW015 | Kenya Law Reports | Judicial Decisions | 2010 | Available | KR-001 |

## 5. Entity-to-Record Relationships

A library record can be associated with multiple entities. A junction table can be used to represent these relationships.

**Table Name: record_entities**

| Record ID (FK) | Entity ID (FK) | Relationship Role |
|---|---|---|
| LAW001 | ENT001 | Jurisdiction |
| LAW001 | ENT002 | Author |
| LAW001 | ENT006 | Publisher |
| LAW002 | ENT001 | Jurisdiction |
| LAW002 | ENT002 | Author |
| LAW002 | ENT007 | Publisher |
| LAW003 | ENT001 | Jurisdiction |
| LAW003 | ENT002 | Author |
| LAW003 | ENT007 | Publisher |
| LAW004 | ENT001 | Jurisdiction |
| LAW004 | ENT002 | Author |
| LAW004 | ENT007 | Publisher |
| LAW005 | ENT001 | Jurisdiction |
| LAW005 | ENT002 | Author |
| LAW005 | ENT007 | Publisher |
| LAW006 | ENT001 | Jurisdiction |
| LAW006 | ENT002 | Author |
| LAW006 | ENT007 | Publisher |
| LAW007 | ENT001 | Jurisdiction |
| LAW007 | ENT002 | Author |
| LAW007 | ENT007 | Publisher |
| LAW008 | ENT001 | Jurisdiction |
| LAW008 | ENT002 | Author |
| LAW008 | ENT007 | Publisher |
| LAW009 | ENT001 | Jurisdiction |
| LAW009 | ENT002 | Author |
| LAW009 | ENT007 | Publisher |
| LAW010 | ENT001 | Jurisdiction |
| LAW010 | ENT002 | Author |
| LAW010 | ENT007 | Publisher |
| LAW011 | ENT001 | Jurisdiction |
| LAW011 | ENT002 | Author |
| LAW011 | ENT007 | Publisher |
| LAW012 | ENT001 | Jurisdiction |
| LAW012 | ENT002 | Author |
| LAW012 | ENT007 | Publisher |
| LAW013 | ENT003 | Subject / Jurisdiction |
| LAW013 | ENT003 | Author |
| LAW013 | ENT003 | Publisher |
| LAW014 | ENT004 | Author |
| LAW014 | ENT006 | Publisher |
| LAW015 | ENT005 | Subject Entity |
| LAW015 | ENT006 | Author |
| LAW015 | ENT006 | Publisher |

## 6. Primary and Foreign Key Relationships

The proposed database structure uses three tables:

### entities
- `entity_id` – Primary Key (PK).
- Stores unique entities and their attributes.

### library_records
- `record_id` – Primary Key (PK).
- Stores individual library records.

### record_entities
- `record_id` – Foreign Key (FK) referencing `library_records.record_id`.
- `entity_id` – Foreign Key (FK) referencing `entities.entity_id`.
- `relationship_role` – Describes the relationship between an entity and a library record.
- Composite Primary Key (PK): `record_id`, `entity_id`, and `relationship_role`.

## 7. Summary

| Table | Primary Key | Foreign Keys |
|---|---|---|
| entities | entity_id | None |
| library_records | record_id | None |
| record_entities | record_id + entity_id + relationship_role | record_id, entity_id |

