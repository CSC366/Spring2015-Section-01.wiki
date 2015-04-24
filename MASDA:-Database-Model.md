
***
# Database Model  
![](http://puu.sh/hplXa/6352ce0e46.png)

## Entity Sets (Primary keys in italics and bold)
Customer Account(**_Customer Id_** [String], Permission [String], Reg Date [DATE], Customer Tier [String], Number Registrations [Int])

Registrations(**_Reg ID_** [String],Reg Source Id [String], Reg Source Name [String], Reg Date [DATE])

Stores(**_Store Name_** [String], Store State [String], Store City [String], Ecomm Flag [Int])

Model(**_Device Model_** [String], Device Name [String], Device Type [String], Carrier [String])

Email Address(**_Email Id_** [Int], Email Domain [String])

Campaign(**_Audience_** [String], **_Campaign Name_** [String])

Link(**Link Name** [String], **_URL_** [String])

## Weak Entity Sets

Customer(Income [Double], Zip [Int], State [String], Gender [String], Language [String])

Devices(Serial Number [String])

Emails(Version [Int], Subject Line [String], Deployment Date [Date], Deployment Id [String])

Event(Event Type Id [String], Event Type Name [String], Event Date [DATETIME])
  
## Relationship sets (Participating Entities, Type, Weak/Strong, Attributes)
create: One-to-One, Weak, none

make: Many-to-Many, Weak, none

Bought at: Many-to-One, Strong, Purchase Date

register: Many-to-One, Weak, none

is a: Many-to-One, Strong, none

of a: Many-to-One, Strong, none

uses: Many-to-One, Strong, none

link to: One-to-Many, Strong, none

receive: One-to-Many, Weak, none

Participate in: Many-to-One, Strong, none

generate: One-to-Many, Strong, none

one of: One-to-Many, Weak, none

contain: Many-to-One, Weak, none


[MASDA Mainpage](https://github.com/CSC366/Spring2015-Section-01/wiki/MASDA) 