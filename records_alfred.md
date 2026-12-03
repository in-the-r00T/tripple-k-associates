# Law Firm Library System: Entities and Sample Records

**Name:** Alfred Arusei  
**Task:** Issue #35 - List Entities and Sample Records

---

## 1. Book

**Fields:** Title, Author, ISBN, Practice Area, Format

| Title | Author | ISBN | Practice Area | Format |
| :--- | :--- | :--- | :--- | :--- |
| Laws of Kenya: Companies Act | Kenya Law | 978-9966-821-04-1 | Corporate Law | Both |
| Chitty on Contracts | Hugh Beale | 978-0-414-09074-3 | Litigation | Physical |
| Conveyancing Practice in Kenya | Tom Ojienda | 978-9966-7448-2-9 | Real Estate | Physical |

---

## 2. BookItem

**Fields:** Item Code, Book Title, Shelf Location, Status

| Item Code | Book Title | Shelf Location | Status |
| :--- | :--- | :--- | :--- |
| COPY-001 | Laws of Kenya: Companies Act | Shelf A-1 | On Loan |
| COPY-002 | Laws of Kenya: Companies Act | Shelf A-1 | Available |
| COPY-003 | Chitty on Contracts | Shelf B-4 | On Loan |
| COPY-004 | Conveyancing Practice in Kenya | Shelf C-2 | Reference Only |

---

## 3. Digital File

**Fields:** File Name, File Type, Practice Area, Uploaded By, Access Level

| File Name | File Type | Practice Area | Uploaded By | Access Level |
| :--- | :--- | :--- | :--- | :--- |
| M&A Checklist Template | DOCX | Corporate Law | Faith Wanjiku | All Staff |
| Civil Procedure Rules 2024 | PDF | Litigation | David Ochieng | All Staff |
| Commercial Lease Agreement | DOCX | Real Estate | Mercy Chebet | Attorneys Only |

---

## 4. Member

**Fields:** Full Name, Role, Practice Area, Email, Phone

| Full Name | Role | Practice Area | Email | Phone |
| :--- | :--- | :--- | :--- | :--- |
| Faith Wanjiku | Partner | Corporate Law | f.wanjiku@tripplek.co.ke | +254 711 204 510 |
| Kevin Mutua | Associate | Litigation | k.mutua@tripplek.co.ke | +254 722 891 344 |
| Amina Hassan | Pupil | Real Estate | a.hassan@tripplek.co.ke | +254 700 412 980 |

---

## 5. Loan

**Fields:** Member Name, Item Code, Book Title, Borrow Date, Due Date, Status

| Member Name | Item Code | Book Title | Borrow Date | Due Date | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Kevin Mutua | COPY-003 | Chitty on Contracts | 2026-11-18 | 2026-11-25 | Overdue |
| Faith Wanjiku | COPY-001 | Laws of Kenya: Companies Act | 2026-11-26 | 2026-12-03 | Active |
| Amina Hassan | COPY-002 | Laws of Kenya: Companies Act | 2026-11-05 | 2026-11-12 | Returned |

---

## 6. Reservation

**Fields:** Member Name, Book Title, Request Date, Status

| Member Name | Book Title | Request Date | Status |
| :--- | :--- | :--- | :--- |
| Faith Wanjiku | Chitty on Contracts | 2026-11-24 | Waiting |
| Amina Hassan | Chitty on Contracts | 2026-11-28 | Waiting |
| Kevin Mutua | Laws of Kenya: Companies Act | 2026-11-10 | Fulfilled |

---

## 7. Fine

**Fields:** Member Name, Book Title, Reason, Amount (KES), Status

| Member Name | Book Title | Reason | Amount (KES) | Status |
| :--- | :--- | :--- | :--- | :--- |
| Kevin Mutua | Chitty on Contracts | Overdue Return | 700 | Unpaid |
| Amina Hassan | Conveyancing Practice in Kenya | Damaged Pages | 1,500 | Paid |
| Faith Wanjiku | Laws of Kenya: Companies Act | Overdue Return | 300 | Waived |

---

## 8. Download

**Fields:** Member Name, Resource Title, Resource Type, Download Date

| Member Name | Resource Title | Resource Type | Download Date |
| :--- | :--- | :--- | :--- |
| Faith Wanjiku | Laws of Kenya: Companies Act | Digital Book | 2026-11-20 |
| Kevin Mutua | Civil Procedure Rules 2024 | Digital File | 2026-11-22 |
| Amina Hassan | M&A Checklist Template | Digital File | 2026-11-27 |

---

## 9. Case Reference

**Fields:** Case Name, Practice Area, Lead Attorney, Related Resource

| Case Name | Practice Area | Lead Attorney | Related Resource |
| :--- | :--- | :--- | :--- |
| Giella v Cassman Brown | Litigation | David Ochieng | Civil Procedure Rules 2024 |
| Salomon v A Salomon & Co | Corporate Law | Faith Wanjiku | Laws of Kenya: Companies Act |
| Apex Towers Lease Dispute | Real Estate | Mercy Chebet | Commercial Lease Agreement |

---

## Assumptions

1. Some physical book copies are marked **Reference Only** and can only be read inside the library.
2. Only firm staff (Partners, Associates, Pupils, and Paralegals) can borrow books or access digital files.
3. All library members, including Partners and Associates, pay fines for overdue, damaged, or lost books.
4. Individual physical copies are tracked in **BookItem** and linked to **Book** so the firm can manage multiple copies of the same title independently.
5. **Book** includes a **Format** field (`Physical`, `Digital`, `Both`) to distinguish physical titles from downloadable digital editions.
6. Digital files and digital books are not borrowed like physical copies; member downloads are tracked in the **Download** entity alongside file access levels.
