# Tripple-K Law Firm Library System - Domain Entities

Key: **PK** = primary key (the entity's identifier), **FK** = foreign key (links to another entity)

## 1. Client
- **Client ID (PK)**: Unique identifier for each client
- Client Name: Full name of the client (Korir, Mativo, Dennis, Lemayian, Kipruto Arusei, Daniel, Ruud, Waunyoro, Ambuso Dismas, Boyoptum, Kelvin Dusi, Sam, Kibet Bull, Juma, Kuria, Hassan, Riggy, Khalif, John Kamau, Shujaa)
- Client Profile: Client background details from the log

## 2. Case
- **Case ID (PK)**: Unique case number (Case 1 through Case 23)
- **Client ID (FK)**: References the Client involved in the case
- Case Title: Specific legal matter or offense (Election petition, Defamation, Cyber crime, Extortion, Espionage and Leaking State Secrets, Unlawful Detention, Conspiracy to commit treason, Breach of Contract, Copyright infringement, Grand Theft Auto, Dismissal from office, 2027 elections, Suicide attempt, Corruption, Theft, Abduction, Adultery, Exploitation, Drug trafficking, Impeachment, Obstruction of Justice, Banditry)
- Description: Detailed summary of the incident reported in the case log

## 3. Retainer Payment
- **Payment ID (PK)**: Unique identifier for the retainer record
- **Case ID (FK)**: References the Case being paid for
- **Client ID (FK)**: References the Client making the payment
- Amount Paid: Retainer fee amount in Ksh (50000)
- Payment Status: Status of the retainer fee (Paid, Not Yet Paid)

## 4. Legal Resource
- **Resource ID (PK)**: Unique catalog identifier for library materials
- Title: Name of the statute, act, or law book
- Practice Area: Legal category matching the case log (Constitutional Law, Criminal Law, Cyber Law, Intellectual Property Law, Employment Law)
- Availability Status: Current library status (Available, Checked Out)

## 5. Case Research Loan
- **Loan ID (PK)**: Unique borrowing record identifier
- **Resource ID (FK)**: References the borrowed Legal Resource
- **Case ID (FK)**: References the Case the resource is used for
- Checkout Date: Date the resource was borrowed
- Return Date: Date the resource was returned
