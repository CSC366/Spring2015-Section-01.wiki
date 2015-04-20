## GroupSe7en
## Members
* Matt Versaggi
* Nick Donaldson
* Brandon Livitski
* Max Linsenbard


## Simplified Database Design (Lab 1)
[Simple Database Design Image](http://i.imgur.com/qapWaYN.png)

## Database Design Document (Lab 2)
[ER Model PDF Download](https://www.lucidchart.com/publicSegments/view/552b0de4-2044-4e28-81af-69180a00ce7d)

## Database Redesign (Lab 3)
[ER Model PDF Download](https://www.lucidchart.com/publicSegments/view/5535433a-cb90-4e9e-a1e3-68410a00c8b8)
| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |
## List of Entity Sets
* __Device Details:__  
  | Type        | Attribute |
  | ----------- | --------- |
  | INT | Model(Primary Key) |  
  | VARCHAR[50] | Name |  
  | VARCHAR[6] | Type |  
  | VARCHAR[20] | Carrier |  
* __Customer:__  
  CustomerID(Primary Key)  
  (EmailID)removed  
  ZIP  
  State  
  Gender  
  Income Level  
  Permission  
  Language  
  Registration Date  
  Email Domain (moved to EmailID)  
  Customer Tier  
  Number of Registrations  
* __Registration Sources:__  
  Registration Source ID(Primary Key)  
  Registration Source Name  
* __Email ID's:__  
  EmailID(Primary Key) 
  Email Domain
* __Campaigns:__  
  Campaign Name(Primary Key)  
  Audience  
* __EmailMessages:__  
  Deployment ID(Primary Key)  
  Deployment Date  
  Subject Line  
  Version  
* __Events:__  
  Event Type ID(Primary Key)  
  Event Type Name  
* __Links:(Weak)__  
  Link Name(Pseudo-Id)  
* __URL's:__  
  URL(Primary Key)  
* __Device Registrations__  
  Registration ID(Primary Key)  
  Purchase Date  
  Purchase Store Name  
  Purchase Store State  
  Purchase Store City  
  Ecomm Flag  
  Serial Number  

## List of Relationship Sets
* __Has(Registrations, DeviceModels)(Many-to-One):__

* __Performs(Customer, Registrations)(Many-to-Many):__ 

* __RegistersWith(Customers, RegistrationSources)(Many-to-One):__     

* __Have(Customers, EmailIDs)(Many-to-One):__  

* __PartOf(EmailIDs, Campaigns)(Many-to-Many):__  

* __Receives(EmailIDs, EmailMessages)(Many-to-Many):__  

* __Distribute(Campaigns, EmailMessages)(Many-to-Many):__  

* __Contains(EmailMessages, Links)(One-to-Many):__  

* __Prompt(EmailMessages, Events)(One-to-Many):__  

* __Contains(Events, links)(Many-to-One):__  

* __PointTo(Links, URLs)(Many-to-One)(Weak set identifier):__  


## Linked Pages
* [GroupSe7en Q&A] (https://github.com/CSC366/Spring2015-Section-01/wiki/GroupSe7en-Q&A)
* [QA Notes] (http://pastebin.com/wYjq4pJX)