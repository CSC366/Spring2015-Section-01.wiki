
***
# Database Model  
![](http://puu.sh/hpqGT/4c228c67b7.png)

## Entity Sets (Primary keys in italics and bold)
Customer Account(**_Customer Id_** [String], Permission [String], Reg Date [DATE], Customer Tier [String], Number Registrations [Int])

Registrations(**_Reg ID_** [String],Reg Source Id [String], Reg Source Name [String], Reg Date [DATE])

Devices(**_Serial Number_** [String])

Model(**_Device Model_** [String], Device Name [String], Device Type [String], Carrier [String])

Email Addresses(**_Email Id_** [Int], Email Domain [String])

Campaign(**_Campaign Name_** [String], Audience [String])

Link(**Link Name** [String], **_URL_** [String])

Event Type(**_Event Type ID_** [String], Event Type Name)

Carrier(**_Carrier_** [String])

## Weak Entity Sets (Discriminators in bold)

Customer(Income [Double], Zip [Int], State [String], Gender [String], Language [String])

Stores(**Store Name** [String], **Store State** [String], **Store City** [String], **Ecomm Flag** [Int])

Emails(**Version** [Int], **Subject Line** [String], **Deployment Date** [Date], **Deployment Id** [String])

Events(**Event Date** [DATETIME])
  
## Relationship sets (Participating Entities, Type, Weak/Strong, Attributes)
Creates: One-to-One, Weak, none

Makes: Many-to-Many, Weak, none

Bought at: Many-to-One, Strong, Purchase Date

Register: Many-to-One, Weak, none

Is a: Many-to-One, Strong, none

Of a: Many-to-One, Strong, none

Uses: Many-to-One, Strong, none

Links to: One-to-Many, Strong, none

Receive: One-to-Many, Weak, none

Participate in: Many-to-One, Strong, none

Generate: One-to-Many, Strong, none

One of: One-to-Many, Weak, none

Contain: Many-to-One, Weak, none


[MASDA Mainpage](https://github.com/CSC366/Spring2015-Section-01/wiki/MASDA) 