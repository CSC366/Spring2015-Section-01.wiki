# Database Model  
![](http://puu.sh/hd9YW/3179401328.png)

## Entity Sets (Primary keys in italics and bold)
Customer Account(**_Customer Id_**, Permission, Reg Date, Customer Tier, Number Registrations)

Stores(**_Store Name_**, Store State, Store City, Ecomm Flag)

Model(**_Device Model_**, Device Name, Device Type, Carrier)

Email Address(**_Email Id_**, Email Domain)

Campaign(**_Audience_**, **_Campaign Name_**)

Event(Event Type Id, Event Type Name, Event Date)

Link(Link Name, **_URL_**)

## Weak Entity Sets

Customer(Income, Zip, State, Gender, Language)

Registration(**_Reg Source Id_**, Reg Source Name, Reg Date)

Devices(**_Serial Number_**)

Emails(**_Version_**, **_Subject Line_**, Deployment, Date, Deployment Id)
  
  
[MASDA Mainpage](https://github.com/CSC366/Spring2015-Section-01/wiki/MASDA) 