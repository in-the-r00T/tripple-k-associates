# Law Firm Library System: Entities and Sample Records

**Name:** Alfred Arusei  
**Task:** Issue #35 — List Entities and Sample Records

---

## 1. Book

**Fields:** Title, Author, ISBN, Practice Area, Status

| Title | Author | ISBN | Practice Area | Status |
| :--- | :--- | :--- | :--- | :--- |
| Laws of Kenya: Companies Act | Kenya Law | 978-9966-821-04-1 | Corporate Law | Available |
| Chitty on Contracts | Hugh Beale | 978-0-414-09074-3 | Litigation | On Loan |
| Conveyancing Practice in Kenya | Tom Ojienda | 978-9966-7448-2-9 | Real Estate | Reference Only |

---

## 2. Digital File

**Fields:** File Name, File Type, Practice Area, Uploaded By, Access Level

| File Name | File Type | Practice Area | Uploaded By | Access Level |
| :--- | :--- | :--- | :--- | :--- |
| M&A Checklist Template | DOCX | Corporate Law | Faith Wanjiku | All Staff |
| Civil Procedure Rules 2024 | PDF | Litigation | David Ochieng | All Staff |
| Commercial Lease Agreement | DOCX | Real Estate | Mercy Chebet | Attorneys Only |

---

## 3. Member

**Fields:** Full Name, Role, Practice Area, Email, Phone

| Full Name | Role | Practice Area | Email | Phone |
| :--- | :--- | :--- | :--- | :--- |
| Faith Wanjiku | Partner | Corporate Law | f.wanjiku@tripplek.co.ke | +254 711 204 510 |
| Kevin Mutua | Associate | Litigation | k.mutua@tripplek.co.ke | +254 722 891 344 |
| Amina Hassan | Pupil | Real Estate | a.hassan@tripplek.co.ke | +254 700 412 980 |

---

## 4. Loan

**Fields:** Member Name, Book Title, Borrow Date, Due Date, Status

| Member Name | Book Title | Borrow Date | Due Date | Status |
| :--- | :--- | :--- | :--- | :--- |
| Kevin Mutua | Chitty on Contracts | 2026-11-18 | 2026-11-25 | Overdue |
| Faith Wanjiku | Laws of Kenya: Companies Act | 2026-11-26 | 2026-12-03 | Active |
| Amina Hassan | Laws of Kenya: Companies Act | 2026-11-05 | 2026-11-12 | Returned |

---

## 5. Reservation

**Fields:** Member Name, Book Title, Request Date, Status

| Member Name | Book Title | Request Date | Status |
| :--- | :--- | :--- | :--- |
| Faith Wanjiku | Chitty on Contracts | 2026-11-24 | Waiting |
| Amina Hassan | Chitty on Contracts | 2026-11-28 | Waiting |
| Kevin Mutua | Laws of Kenya: Companies Act | 2026-11-10 | Fulfilled |

---

## 6. Fine

**Fields:** Member Name, Book Title, Reason, Amount (KES), Status

| Member Name | Book Title | Reason | Amount (KES) | Status |
| :--- | :--- | :--- | :--- | :--- |
| Kevin Mutua | Chitty on Contracts | Overdue Return | 700 | Unpaid |
| Amina Hassan | Conveyancing Practice in Kenya | Damaged Pages | 1,500 | Paid |
| Faith Wanjiku | Laws of Kenya: Companies Act | Overdue Return | 300 | Waived |

---

## 7. Case Reference

**Fields:** Case Name, Practice Area, Lead Attorney, Related Resource

| Case Name | Practice Area | Lead Attorney | Related Resource |
| :--- | :--- | :--- | :--- |
| Giella v Cassman Brown | Litigation | David Ochieng | Civil Procedure Rules 2024 |
| Salomon v A Salomon & Co | Corporate Law | Faith Wanjiku | Laws of Kenya: Companies Act |
| Apex Towers Lease Dispute | Real Estate | Mercy Chebet | Commercial Lease Agreement |

---

## Assumptions and Questions

### Assumptions
1. Some books are marked **Reference Only** and can only be read inside the library.
2. Only firm staff (Partners, Associates, Pupils, and Paralegals) can borrow books or access digital files.
3. Digital files are not borrowed like physical books, so they only need access levels instead of loan records.

### Questions for @samuelowino
1. @samuelowino Do attorneys and partners pay fines for late books, or do they only get reminder notifications?
2. @samuelowino If the firm owns two copies of the same book, should we list them separately or add a "Copies" field to Book?
3. @samuelowino Should we also keep track of who downloads each digital file?