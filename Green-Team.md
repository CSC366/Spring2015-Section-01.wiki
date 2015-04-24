# Green Team

Aaron Pramana, Eric Tran, Josephine Suen, Scott Lam, Tim Mendez

## Links
* [Database Design (PDF)](https://github.com/CSC366/Spring2015-Section-01/blob/master/GreenTeam/GreenTeam_DatabaseRedesign.pdf)
* [Functional Dependencies](#functional-dependencies)
* Logical Database Design
  * DB-setup.sql
  * DB-cleanup.sql
* [Q&A](https://github.com/CSC366/Spring2015-Section-01/wiki/Green-Team:-Q&A)

## Change Log

**04/24/15**
* Moved Audience, Version, and SubjectLine from EmailCampaigns to EmailMessages
* Changed Events to weak entity set
* Added Links weak entity set
* Added HasLink relationship set
* Changed HasA to HasEmail
* Added HasDeviceModel relationship set
* Changed Contains to HasDevice
* Added participation requirements to description of relationship sets

## Functional Dependencies

**Account Registration**
* (Customer ID) → (Registration Source ID, Registration Source Name, ZIP, State, Gender, Income Level, Permission, Language, Registration Date, Customer Tier)
* (Email ID) → (Customer ID, Email Domain)
* (Registration Source ID) → (Registration Source Name)

**Registration**
* (Registration ID) → (Customer ID, Registration Source ID, Registration Source Name, Device Model, Serial Number, Purchase Date, Purchase Store Name, Purchase State, Purchase City, Ecomm Flag, Registration Date)
* (Customer ID) → (Number of Registrations)
* (Registration Source ID) → (Registration Source Name)
* (Serial Number) → (Device Model)

**Event**
* (Event Type ID) → (Event Type Name)

**Device Data**
* (Device Model) → (Device Name, Device Type, Carrier)

## Logical Database Design

**Customers**
* CustomerID PRIMARY KEY
* RegSourceID
* RegSourceName
* ZIP
* State
* Gender
* IncomeLevel
* Permission
* Language
* CustomerTier

**EmailCampaigns**
* CampaignName
* CONSTRAINT PK_EmailCampaignID PRIMARY KEY (CampaignName)

**EmailMessages**
* Audience
* Version
* SubjectLine
* CONSTRAINT PK_EmailMessageID PRIMARY KEY (Audience, Version, SubjectLine)

**EmailAddresses**
* EmailID
* EmailDomain
* CONSTRAINT PK_EmailID PRIMARY KEY (EmailID)
* CONSTRAINT FK_EmailID FOREIGN KEY (EmailID) REFERENCES Customers(EmailID)

**Events**
* EventDate
* LinkName
* LinkURL
* EventTypeId
* CONSTRAINT PK_Events PRIMARY KEY (EventDate, LinkName, LinkURL)
* CONSTRAINT PK_EventType FOREIGN KEY (EventTypeId) REFERENCES EventTypes(EventTypeId)
* CONSTRAINT FK_Links FOREIGN KEY (LinkName, LinkURL) REFERENCES Links(LinkName, LinkURL)

**Links**
* LinkName
* LinkURL

**EventTypes**
* EventTypeId
* EventTypeName
* CONSTRAINT PK_EventTypes PRIMARY KEY (EventTypes)

**DeviceModels**
* DeviceModel
* DeviceName
* DeviceType
* Carrier
* CONSTRAINT PK_DeviceModel PRIMARY KEY (DeviceModel)

**Devices**
* SerialNumber
* DeviceModel
* CONSTRAINT PK_SerialNumber PRIMARY KEY (SerialNumber)
* CONSTRAINT FK_DeviceModel FOREIGN KEY (DeviceModel) REFERENCES DeviceModels(DeviceModel)

**Purchases**
* PurchaseDate
* PurchaseStoreName
* PurchaseStoreCity
* PurchaseStoreState
* ECommFlag
* CustomerID
* SerialNumber
* CONSTRAINT PK_CustomerID PRIMARY KEY (CustomerID)
* CONSTRAINT FK_CustomerID FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
* CONSTRAINT FK_SerialNumber FOREIGN KEY (SerialNumber) REFERENCES Devices(SerialNumber)

**Registrations**
* RegistrationDate
* RegistrationID
* RegistrationSourceID
* RegistrationSourceName
* DeviceModel
* CustomerID
* SerialNumber
* CONSTRAINT PK_Registrations PRIMARY KEY (RegistrationID)
* CONSTRAINT FK_CustomerID FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
* CONSTRAINT FK_SerialNumber FOREIGN KEY (SerialNumber) REFERENCES Devices(SerialNumber)

## SQL DDL commands
* CREATE TABLE Customers (
  * CustomerID INT PRIMARY KEY,
  * RegSourceID INT,
  * RegSourceName VARCHAR(64),
  * ZIP INT,
  * State CHAR(2),
  * Gender CHAR(1),
  * IncomeLevel INT,
  * Permission BOOLEAN,
  * Language VARCHAR(64),
  * CustomerTier VARCHAR(64)
  * );