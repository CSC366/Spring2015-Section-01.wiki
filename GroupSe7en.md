## GroupSe7en
## Members
* Matt Versaggi
* Nick Donaldson
* Brandon Livitski
* Max Linsenbard

## ER Diagram
![](http://i.imgur.com/qapWaYN.png)

## List of Entity Sets

* __Device Details:__  
  Model(Primary Key)  
  Name  
  Type  
  Carrier  
* __Devices:(Weak)__  
  Model(Pseudo-Id)  
  Serial Number  
* __Customer:__  
  CustomerID(Primary Key)  
  EmailID  
  ZIP  
  State  
  Gender  
  Income Level  
  Permission  
  Language  
  Registration Date  
  Email Domain  
  Customer Tier  
  Number of Registrations  
* __Registration Sources:__  
  Registration Source ID(Primary Key)  
  Registration Source Name  
* __Email ID's:__  
  EmailID(Primary Key)  
* __Campaigns:__  
  Campaign Name(Primary Key)  
  Audience  
* __Sent Emails:__  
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


## Linked Pages

* [GroupSe7en Q&A] (https://github.com/CSC366/Spring2015-Section-01/wiki/GroupSe7en-Q&A)
* [QA Notes] (http://pastebin.com/wYjq4pJX)