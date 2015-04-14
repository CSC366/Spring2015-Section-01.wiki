# Database Model  
![](http://puu.sh/hddMt/3d199e0698.png)

## Entity Sets (Primary keys in italics and bold)
Customer Account(**_Customer Id_**, Permission, Reg Date, Customer Tier, Number Registrations)

Stores(**_Store Name_**, Store State, Store City, Ecomm Flag)

Model(**_Device Model_**, Device Name, Device Type, Carrier)

Email Address(**_Email Id_**, Email Domain)

Campaign(**_Audience_**, **_Campaign Name_**)

Event(**_Event Type Id_**, Event Type Name, Event Date)

Link(Link Name, **_URL_**)

## Weak Entity Sets

Customer(Income, Zip, State, Gender, Language)

Registration(Reg Source Id, Reg Source Name, Reg Date)

Devices(Serial Number)

Emails(Version, Subject Line, Deployment, Date, Deployment Id)
  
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