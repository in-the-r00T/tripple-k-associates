# Triple K Law Firm Library System: Entities, Attributes and Identifiers


| No. | Entity | Identifier (Primary Key) | Attributes |
|---:|---|---|---|
| 1 | Book | `Book_ID` (PK) | `Title`, `ISBN` (Unique), `Edition`, `Publication_Year`, `Publication_Date`, `Genre`, `Subject`, `Language`, `Volume`, `Publisher_ID` (FK), `Category_ID` (FK), `Shelf_ID` (FK), `Availability_Status` |
| 2 | Author | `Author_ID` (PK) | `First_Name`, `Last_Name`, `Other_Names`, `Biography`, `Nationality`, `Email` |
| 3 | Publisher | `Publisher_ID` (PK) | `Publisher_Name`, `Address`, `Email`, `Phone_Number`, `Website`, `Country` |
| 4 | Book Category | `Category_ID` (PK) | `Category_Name`, `Category_Description`, `Legal_Discipline` |
| 5 | Member | `Member_ID` (PK) | `First_Name`, `Last_Name`, `Email` (Unique), `Phone_Number`, `Department_ID` (FK), `Job_Title`, `Membership_Date`, `Membership_Status` |
| 6 | Librarian | `Librarian_ID` (PK) | `First_Name`, `Last_Name`, `Email` (Unique), `Phone_Number`, `Employee_Number` (Unique), `Username` (Unique), `Password_Hash`, `Employment_Status` |
| 7 | Loan / Borrowing | `Loan_ID` (PK) | `Book_ID` (FK), `Member_ID` (FK), `Librarian_ID` (FK), `Borrow_Date`, `Due_Date`, `Return_Date`, `Loan_Status` |
| 8 | Reservation | `Reservation_ID` (PK) | `Book_ID` (FK), `Member_ID` (FK), `Reservation_Date`, `Expiry_Date`, `Reservation_Status` |
| 9 | Fine | `Fine_ID` (PK) | `Loan_ID` (FK), `Member_ID` (FK), `Fine_Amount`, `Fine_Date`, `Payment_Status`, `Payment_Date` |
| 10 | Shelf / Library Location | `Shelf_ID` (PK) | `Shelf_Number`, `Floor_Number`, `Section`, `Physical_Location`, `Shelf_Capacity` |
| 11 | Legal Document | `Document_ID` (PK) | `Document_Title`, `Document_Type`, `Case_ID` (FK, where applicable), `Case_Number`, `Court_Name`, `Jurisdiction`, `Publication_Date`, `Document_Date`, `Document_Version`, `Document_Status`, `File_Location` |
| 12 | Legal Case | `Case_ID` (PK) | `Case_Number`, `Case_Title`, `Court`, `Judge`, `Jurisdiction`, `Filing_Date`, `Judgment_Date`, `Case_Status` |
| 13 | Digital Resource | `Resource_ID` (PK) | `Resource_Title`, `Resource_Type`, `URL`, `File_Format`, `Access_Level`, `Upload_Date`, `Category_ID` (FK) |
| 14 | Department | `Department_ID` (PK) | `Department_Name`, `Department_Description`, `Department_Head`, `Office_Location` |
| 15 | Book Author | `Book_Author_ID` (PK) | `Book_ID` (FK), `Author_ID` (FK), `Author_Role`; combination of `Book_ID` and `Author_ID` must be unique |

---

## Identifier Definitions

| Identifier | Description |
|---|---|
| PK (Primary Key) | Uniquely identifies each record in an entity. |
| FK (Foreign Key) | References the primary key of another entity to establish a relationship. |
| Unique | Ensures that an attribute's value is not duplicated within the entity. |
| Composite Identifier | Uses two or more attributes together to uniquely identify a record. |

## Entity Relationships

| No. | Relationship | Cardinality |
|---:|---|---|
| 1 | Publisher to Book | One-to-Many |
| 2 | Book Category to Book | One-to-Many |
| 3 | Shelf to Book | One-to-Many |
| 4 | Book to Author (through Book Author) | Many-to-Many |
| 5 | Department to Member | One-to-Many |
| 6 | Member to Loan | One-to-Many |
| 7 | Book to Loan | One-to-Many over time |
| 8 | Librarian to Loan | One-to-Many |
| 9 | Member to Reservation | One-toi-Many |
| 10 | Book to Reservation | One-to-Many over time |
| 11 | Loan to Fine | One-to-Many |
| 12 | Legal Case to Legal Document | One-to-Many |
| 13 | Book Category to Digital Resource | One-to-Many |

