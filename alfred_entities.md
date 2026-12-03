# Tripple K Law Firm Library System — Entities, Attributes & Identifiers

**Contributor:** Alfred Arusei  
**Issue:** #37

## Notation Key
- `#` — **Unique Identifier (UID)** (uniquely identifies each record)
- `*` — **Mandatory Attribute** (must have a value)
- `o` — **Optional Attribute** (may be left blank)

---

## 1. BOOK
Physical books, statutes, and law reports held in the firm's library.
- `#` `book_id` *(Identifier)*
- `*` `title`
- `*` `author`
- `o` `isbn` *(Alternate Identifier)*
- `*` `practice_area`
- `*` `status` *(Available, On Loan, Reference Only)*

---

## 2. DIGITAL_FILE
Electronic legal documents, templates, and statutes stored in the system.
- `#` `file_id` *(Identifier)*
- `*` `file_name`
- `*` `file_type` *(PDF, DOCX, XLSX)*
- `*` `practice_area`
- `*` `uploaded_by` *(References MEMBER.member_id)*
- `*` `access_level` *(All Staff, Attorneys Only, Partners Only)*

---

## 3. MEMBER
Firm staff who borrow physical books or access digital files.
- `#` `member_id` *(Identifier)*
- `*` `full_name`
- `*` `role` *(Partner, Associate, Pupil, Paralegal)*
- `*` `practice_area`
- `*` `email` *(Unique)*
- `*` `phone`

---

## 4. LOAN
Records when a member borrows a physical book and when it is due back.
- `#` `loan_id` *(Identifier)*
- `*` `member_id` *(References MEMBER.member_id)*
- `*` `book_id` *(References BOOK.book_id)*
- `*` `borrow_date`
- `*` `due_date`
- `o` `return_date`
- `*` `status` *(Active, Returned, Overdue)*

---

## 5. RESERVATION
Hold requests placed by members for books currently on loan.
- `#` `reservation_id` *(Identifier)*
- `*` `member_id` *(References MEMBER.member_id)*
- `*` `book_id` *(References BOOK.book_id)*
- `*` `request_date`
- `*` `status` *(Waiting, Ready for Pickup, Fulfilled, Cancelled)*

---

## 6. FINE
Penalties issued for overdue returns or damaged/lost books.
- `#` `fine_id` *(Identifier)*
- `*` `loan_id` *(References LOAN.loan_id)*
- `*` `member_id` *(References MEMBER.member_id)*
- `*` `reason` *(Overdue Return, Damaged Pages, Lost Item)*
- `*` `amount_kes`
- `*` `status` *(Unpaid, Paid, Waived)*

---

## 7. CASE_REFERENCE
Links legal cases handled by the firm to relevant library resources.
- `#` `case_id` *(Identifier)*
- `*` `case_name`
- `*` `practice_area`
- `*` `lead_attorney` *(References MEMBER.member_id)*
- `o` `related_book_id` *(References BOOK.book_id)*
- `o` `related_file_id` *(References DIGITAL_FILE.file_id)*
