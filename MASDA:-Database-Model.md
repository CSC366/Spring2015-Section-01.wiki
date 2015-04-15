
***
# Database Model  
![](http://puu.sh/hddMt/3d199e0698.png)

## Entity Sets (Primary keys in italics and bold)
Customer Account(**_Customer Id_** [String], Permission [String], Reg Date [DATE], Customer Tier [String], Number Registrations [Int])

Stores(**_Store Name_** [String], Store State [String], Store City [String], Ecomm Flag [Int])

Model(**_Device Model_** [String], Device Name [String], Device Type [String], Carrier [String])

Email Address(**_Email Id_** [Int], Email Domain [String])

Campaign(**_Audience_** [String], **_Campaign Name_** [String])

Link(**Link Name** [String], **_URL_** [String])

## Weak Entity Sets

Customer(Income [Double], Zip [Int], State [String], Gender [String], Language [String])

Registration(Reg Source Id [String], Reg Source Name [String], Reg Date [DATE])

Devices(Serial Number [String])

Emails(Version [Int], Subject Line [String], Deployment Date [Date], Deployment Id [String])

Event(Event Type Id [String], Event Type Name [String], Event Date [DATETIME])
  
## Relationship sets (Participating Entities, Type, Weak/Strong, Attributes)
Customer/ Customer Account: One-to-One, Weak, none

Customer Account/ Registration: Many-to-Many, Weak, none

Registration/ Stores: Many-to-One, Strong, Purchase Date

Registration/ Devices: Many-to-One, Weak, none

Registration/ Model: Many-to-One, Strong, none

Devices/ Model: Many-to-One, Strong, none

Customer Account/ Email Address: One-to-Many, Strong, none

Email Address/ Emails: One-to-Many, Weak, none

Emails/ Campaign: Many-to-One, Strong, none

Emails/ Event: One-to-Many, Strong, none

Event/ Link: Many-to-One, Strong, none


[MASDA Mainpage](https://github.com/CSC366/Spring2015-Section-01/wiki/MASDA) 