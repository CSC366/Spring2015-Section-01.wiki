## GroupSe7en
## Members
* Matt Versaggi
* Nick Donaldson
* Brandon Livitski
* Max Linsenbard


# Simplified Database Design (Lab 1)
[Simple Database Design Image](http://i.imgur.com/qapWaYN.png)

# Database Design Document (Lab 2)
[ER Model PDF Download](https://www.lucidchart.com/publicSegments/view/552b0de4-2044-4e28-81af-69180a00ce7d)

# Database Redesign (Lab 3)
[ER Model PDF Download](https://www.lucidchart.com/publicSegments/view/5535433a-cb90-4e9e-a1e3-68410a00c8b8)

## List of Entity Sets
* __Device Details:__  

  Type        | Attribute 
  ----------- | --------- 
  INT | Model(Primary Key)   
  VARCHAR(50) | Name   
  VARCHAR(6) | Type   
  VARCHAR(20) | Carrier   
* __Customer:__  

  Type        | Attribute 
  ----------- | --------- 
  INT | CustomerKey(Primary Key)
  VARCHAR(30) | CustomerID   
  INT | ZIP  
  CHAR(2) | State  
  CHAR(1) | Gender  
  VARCHAR(25) | Income Level  
  VARCHAR(6) | Permission  
  VARCHAR(20) | Language  
  DATE | Registration Date   
  VARCHAR(25) | Customer Tier  
  INT | Number of Registrations  
* __Registration Sources:__  
  
  Type        | Attribute
  ----------- | ---------
  INT | Registration Source ID(Primary Key)  
  VARCHAR(20) | Registration Source Name  
* __Email ID's:__  

  Type        | Attribute
  ----------- | ---------
  INT | EmailID(Primary Key) 
  VARCHAR(20) | Email Domain
* __Campaigns:__  

  Type        | Attribute
  ----------- | ---------
  VARCHAR(50) | Campaign Name(Primary Key)  
  VARCHAR(25) | Audience  
* __EmailMessages:__  

  Type        | Attribute
  ----------- | ---------
  INT | Deployment ID(Primary Key)  
  DATETIME | Deployment Date  
  VARCHAR(50) | Subject Line  
  VARCHAR(25) | Version  
* __Events:__  

  Type        | Attribute
  ----------- | ---------
  INT | Event Type ID(Primary Key)  
  VARCHAR(20) | Event Type Name  
* __Links:(Weak)__  

  Type        | Attribute
  ----------- | ---------
  VARCHAR(25) | Link Name(Pseudo-Id)  
* __URL's:__  

  Type        | Attribute
  ----------- | ---------
  VARCHAR(255) | URL(Primary Key)  
* __Device Registrations__  

  Type        | Attribute
  ----------- | ---------
  INT | Registration ID(Primary Key)  
  DATE | Purchase Date  
  VARCHAR(50) | Purchase Store Name  
  CHAR(2) | Purchase Store State  
  VARCHAR(30) | Purchase Store City  
  BOOLEAN | Ecomm Flag  
  INT | Serial Number  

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

### Functional Dependencies (Lab 3)
* Registration Source ID -> Registration Source Name
* CustomerID -> Registration Date, Zip, State, Gender, Income Level, Permission, Language, Customer Tier, Number of Registrations, RegistrationSourceId, RegistrationSourceName
* EmailID -> CustomerID, Email Domain
* RegistrationID -> Device Model, Serial Number, RegistrationDate, Purchase Date, Purchase Store Name, Purchase Store State, Purchase Store City, Ecomm Flag
* Event Type ID -> Event Type Name
* Device Model -> Device Name, Device Type, Carrier

### Change Log (Lab 3)
There are the following differences between the Lab 2 and Lab 3 submissions:
* ‘Come from’ relationship added between Registrations and RegistrationSources entities
* Arrow direction from Customers to EmailIds switched; many EmailIds can be registered by a customer
* Arrow added from EmailMessages to EmaildIds; many email messages can be associated with one Id
* Arrow added from Events to EmailMessages; many events can be triggered from 1 email message
* EmailID attribute removed from Customer and put into EmailIds entity.
* EmailDomain attribute moved to EmailId from Customer
* Added CustomerKey to Customer table for better scalability.
* Changed name of relationship between Events and Links to get rid of duplicate entries.

# Lab 5
## Final ER Model (other data above)
[lab5-groupSe7en.pdf](https://www.lucidchart.com/publicSegments/view/553e8665-8c68-4de5-8534-3fad0a00d9ba)

## Database Setup SQL file
[DB-setup.sql](https://github.com/CSC366/Spring2015-Section-01/blob/master/Team_Se7en/DB-setup.sql)

### Change Log (Lab 5)
* 4/27 - Removing relation from EmailIDs to Campaigns since they're not directly related.
* 4/27 - Completely revamped ER model based on changes discussed in class on Mon. 4/27.
* 4/27 - Removed some details from the DeviceDetails entity since we learned much of the data was incomplete. Renamed entity back to Devices.
* 4/27 - created an aggregation around emails and emailMessages (now named just messages) since they're required to distinctly identify one another.
* 4/27 - created an aggregation around the email/Messages aggregate and the Events entity so that a relation could be made from the whole block of EmailIDs/Messages/Events to Campaigns and EventTypes.
* 4/29 Made email messages weak with sentTo being the owning relationship
* 4/29 Changed deviceDetails to devices
* 4/29 Made the line from emailMessages to distribute bolded
* 4/29 Contains should point to emailMessages instead of the aggregate

## Other Linked Pages
* [GroupSe7en Q&A] (https://github.com/CSC366/Spring2015-Section-01/wiki/GroupSe7en-Q&A)
* [QA Notes] (http://pastebin.com/wYjq4pJX)
* [Database Description (Lab 3)] (https://github.com/CSC366/Spring2015-Section-01/wiki/Database-Description)

# Lab 6
Here is a pdf document with our Lab 6 Data Warehouse ER model, Relational Tables, attributes, and normalization notes.
* [lab6-GroupSe7en.pdf](https://www.lucidchart.com/publicSegments/view/55593a0e-2f1c-4f1a-a33d-7cce0a004433)
