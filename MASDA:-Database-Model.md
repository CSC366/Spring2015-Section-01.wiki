# Database Model  
![](http://puu.sh/hdcp4/3de2cdfa1b.png)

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
  
## Relationship sets
Customer/ Customer Account:

Customer Account/ Registration:

Registration/ Stores:

Registration/ Devices:

Registration/ Model:

Devices/ Model:

Customer Account/ Email Address:

Email Address/ Emails:

Emails/ Campaign:

Emails/ Event:

Event/ Link: 


[MASDA Mainpage](https://github.com/CSC366/Spring2015-Section-01/wiki/MASDA) 