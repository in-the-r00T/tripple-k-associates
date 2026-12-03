# ENTITIES FOR TRIPLE K ASSOCIATES LIBRARY
This document serves to list the entities that our library should contain together with their identifiers and attributes

## Entities
 1. Book
 2. Member
 3. Loan
 4. Case Reference
 5. Subscription/Journal
 
## 1. BOOK
**Attributes:**
- `book_id`(PK) 
- `title` 
- `author(s)` 
- `isbn` 
- `publisher` 
- `year_published`
- `shelf_location` 
- `category`
- `status`

## 2. MEMBER
**Attributes:**
- `member_id` (PK) 
- `full_name` 
- `role`  
- `staff_number`
- `department`
- `email`
- `phone`
- `membership_date`
- `borrowing_limit`
- `status`

## 3. LOAN
**Attributes:**
- `loan_id` (PK) 
- `book_id` (FK→ BOOK) 
- `member_id` (FK→ MEMBER) 
- `date_issued` 
- `due_date` 
- `date_returned`
- `renewed_count`
- `fine_amount` 
- `issued_by` 

## 4. CASE REFERENCE
**Attributes:**
- `case_id` (PK) 
- `citation` 
- `case_name` 
- `court` 
- `judge(s)`
- `date_judged`
- `subject_keywords`
- `related_books`  

## 5. SUBSCRIPTION / JOURNAL
**Attributes:**
- `sub_id` (PK) 
- `title` 
- `publisher` 
- `frequency` 
- `coverage`
- `renewal_date` 
- `cost_per_year`
- `access_type` 
