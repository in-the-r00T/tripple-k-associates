#                                          LAW FIRM LIBRARY ENTITIES

## ENTITIES 
> Sample attributes for a Law Firm Library Database.

## furnitures

| Attributes                      |  Identifier     |
|:-------------------------------:|:---------------:|
| StaffId                         | ForeignKey      |
| Name                            |                 |
| Material                        |                 |
| Location                        |                 |
| BarcodeId                       |   Identifier    |
| State                           |                 |
| DateAcquired                    |                 |
| StaffId                         |    Foreign Key  |


## books

| Attributes                      | Identifier      |
|:-------------------------------:|:---------------:|
| Title                           |                 |
| ISBN                            |  Identifier     |
| Genre                           |                 |
| Author                          |                 |
|  Available                      |                 |
| DateAcquired                    |                 |

## staffs 

| Attributes                      | Identifier      |
|:-------------------------------:|:---------------:|
| Firstname                       |                 |
| Lastname                        |                 |
| UniqueID                        |    Identifier   |
| SocialNo                        |  Identifier     |
| Email                           |                 |
|  DepartmentName                 |                 |
| DateofEmployment                |                 |
| EmploymentStatus                |                 |

##  borrows

|Attributes                       | Identifier      |
|:-------------------------------:|:---------------:|
| BorrowersId                     |     ForeignKey  |
| UniqueId                        |  Identifier     |
| BorrowedBookISBN                |     ForeignKey  |
| BorrowedBookTitle               |    ForeignKey   |
| BorrowingDate                   |                 |
| ReturningDate                   |                 |


## electronics 

| Atttributes                     |    Identifier   |
|:-------------------------------:|:---------------:|
| StaffId                         | Foreignkey      |
| Name                            |                 |
| Brand                           |                 |
| BarcodeId                       |  Identifier     |
| State                           |                 |
| Functional                      |                 |
| DateAcquired                    |                 |

## borrowers

| Attribute                       |  Identifier     |
|:-------------------------------:|:---------------:|
| Firtname                        |                 |
| Lastname                        |                 |
| UniqueId                        | Identifier      |
| Phone                           |                 |
| SocialId                        | Identifier      |
| Email                           |                 |
| DateRegistered                  |                 |
