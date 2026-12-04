| Entity | Identifier | Attributes |
|---|---|---|
| Legal Resource | `resource_id` | `title`, `resource_type`, `jurisdiction`, `publication_year` |
| Library Copy | `copy_id` | `resource_id` (references Legal Resource), `location_id` (references Library Location), `status` |
| Library Location | `location_id` | `name`, `shelf_label` |
| Borrower | `borrower_id` | `name`, `department` |
| Loan | `loan_id` | `copy_id` (references Library Copy), `borrower_id` (references Borrower), `borrowed_on`, `due_date`, `returned_on` |