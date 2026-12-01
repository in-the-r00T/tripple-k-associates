# ENTITIES FOR TRIPLE K ASSOCIATES LIBRARY

## 1. BOOK
**Attributes:**
- `book_id`(PK) : RED-00001
- `title` : Last Man Standing
- `author(s)` : Alfred Sergent
- `isbn` : 00-11-222-3333-44444
- `publisher` : Kagio Printers
- `year_published` : 2019
- `shelf_location` : Shelf B-11, Row 1
- `category` : Novel
- `status` :  availabile

## 2. MEMBER
**Attributes:**
- `member_id` (PK) : MBR-001
- `full_name` : EUNICE MSOMI
- `role` : Associate 
- `staff_number` : REDUZER-003
- `department` : Litigation
- `email` : eunicemsomi@reduz.co.ke
- `phone` : +254 712 000 111
- `membership_date` : 2026-10-05
- `borrowing_limit` : 10
- `status` : Active - [x]

## 3. LOAN
**Attributes:**
- `loan_id` (PK) : LN-2026-003
- `book_id` (FK→ BOOK) : RED-00002
- `member_id` (FK→ MEMBER) : MBER-002
- `date_issued` : 2026-11-02
- `due_date` : 2026-12-04
- `date_returned` : _______
- `renewed_count` : 5
- `fine_amount` : ______
- `issued_by` : MTABU, MBR-004

## 4. CASE REFERENCE
**Attributes:**
- `case_id` (PK) : CR-002
- `citation` : tka001/2026
- `case_name` : Wantam vs Tutam
- `court` : SODF
- `judge(s)` : SINA MSIMAMO
- `date_judged` : 2026-10-10
- `subject_keywords` : empty, sha, 12th floor
- `related_books` : RED-0001 

## 5. SUBSCRIPTION / JOURNAL
**Attributes:**
- `sub_id` (PK) : SUB-0007
- `title` : Database Practise
- `publisher` : Entities Revision
- `frequency` : Daily
- `coverage` : October 2026 - present
- `renewal_date` : 2027-01-01
- `cost_per_year` : $10,000.00
- `access_type` : Onsite + Online
