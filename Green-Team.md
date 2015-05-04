# Green Team

Aaron Pramana, Eric Tran, Josephine Suen, Scott Lam, Tim Mendez

## Links
* [Database Design (PDF)](https://github.com/CSC366/Spring2015-Section-01/blob/master/GreenTeam/GreenTeam_DatabaseRedesign.pdf)
* [Functional Dependencies](#functional-dependencies)
* Logical Database Design
  * [DB-setup.sql](https://github.com/CSC366/Spring2015-Section-01/blob/master/GreenTeam/DB-setup.sql)
  * [DB-cleanup.sql](https://github.com/CSC366/Spring2015-Section-01/blob/master/GreenTeam/DB-cleanup.sql)
* [Q&A](https://github.com/CSC366/Spring2015-Section-01/wiki/Green-Team:-Q&A)

## Change Log

**05/04/15**
* Changed E-R model to reflect one-to-many relationship between Events and SentTo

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
* **CustomerID**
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
* **CampaignName**
* PK_EmailCampaignID is the constraint for primary key CampaignName

**EmailMessages**
* **Audience**
* **Version**
* **SubjectLine**
* PK_EmailMessageID is the constraint for primary key (Audience, Version, SubjectLine)

**EmailAddresses**
* **EmailID**
* EmailDomain
* PK_EmailID is the constraint for primary key EmailID
* EmailID is a foreign key referencing table Customers
  * FK_EmailID is the constraint for foreign key EmailID

**Events**
* EventDate
* **LinkName**
* **LinkURL**
* **EventTypeId**
* PK_Events is the constraint for primary (EventDate, LinkName, LinkURL)
* EventTypeId is a foreign key referencing table EventTypes
  * PK_EventType is the constraint for foreign key EventTypeId
* (LinkName, LinkURL) is a foreign key referencing table Links
  * FK_Links is the constraint for foreign key (LinkName, LinkURL)

**Links**
* LinkName
* LinkURL

**EventTypes**
* **EventTypeId**
* EventTypeName
* PK_EventTypes is the constraint for primary key EventTypeId

**DeviceModels**
* **DeviceModel**
* DeviceName
* DeviceType
* Carrier
* PK_DeviceModel is the constraint for primary key DeviceModel

**Devices**
* **SerialNumber**
* DeviceModel
* PK_SerialNumber is the constraint for primary key SerialNumber
* DeviceModel is a foreign key referencing table DeviceModels
  * FK_DeviceModel is the constraint for foreign key DeviceModels

**Purchases**
* PurchaseDate
* PurchaseStoreName
* PurchaseStoreCity
* PurchaseStoreState
* ECommFlag
* **CustomerID**
* SerialNumber
* Constraint PK_CustomerID is the constraint for primary key CustomerID
* CustomerID is a foreign key referencing table Customers
  * FK_CustomerID is the constraint for foreign key CustomerID
* SerialNumber is a foreign key referencing table Devices
  * FK_SerialNumber is the constraint for foreign key SerialNumber

**Registrations**
* RegistrationDate
* **RegistrationID**
* RegistrationSourceID
* RegistrationSourceName
* DeviceModel
* CustomerID
* SerialNumber
* PK_Registrations is the constraint for primary key RegistrationID
* CustomerID is a foreign key referencing table Customers
  * FK_CustomerID is the constraint for foreign key CustomerID
* SerialNumber is a foreign key referencing table Devices
  * FK_SerialNumber is the constraint for foreign key SerialNumber

## SQL DDL commands
* CREATE TABLE Customers (
  * CustomerID INT PRIMARY KEY,
  * RegSourceID INT,
  * RegSourceName VARCHAR(64),
  * ZIP CHAR(5),
  * State CHAR(2),
  * Gender CHAR(1),
  * IncomeLevel INT,
  * Permission BOOLEAN,
  * Language VARCHAR(64),
  * CustomerTier VARCHAR(64)
  * );

* CREATE TABLE EmailCampaigns (
  * CampaignName VARCHAR(64),
  * CONSTRAINT PK_EmailCampaignID PRIMARY KEY (CampaignName)
  * );

* CREATE TABLE EmailMessages (
  * Audience VARCHAR(64),
  * Version VARCHAR(64),
  * SubjectLine VARCHAR(64),
  * EmailID VARCHAR(64),
  * CONSTRAINT PK_EmailMessageID PRIMARY KEY (Audience, Version, SubjectLine, EmailID)
  * CONSTRAINT FK_EmailID FOREIGN KEY (EmailID) 
  * REFERENCES EmailAddresses(EmailID)
  * );

* CREATE TABLE EmailAddresses (
  * EmailID VARCHAR(64),
  * EmailDomain VARCHAR(64),
  * CustomerID INT,
  * CONSTRAINT PK_EmailID PRIMARY KEY (EmailID),
  * CONSTRAINT FK_CustomerID FOREIGN KEY (FK_CustomerID) 
  * REFERENCES Customers(FK_CustomerID)
  * );

* CREATE TABLE Events (
  * EventDate DATETIME,
  * LinkName VARCHAR(64),
  * LinkURL VARCHAR(128),
  * EventTypeId INT,
  * CONSTRAINT PK_Events PRIMARY KEY (EventDate, LinkName, LinkURL),
  * CONSTRAINT FK_EventType FOREIGN KEY (EventTypeId)
  * REFERENCES EventTypes(EventTypeId),
  * CONSTRAINT FK_Links FOREIGN KEY (LinkName, LinkURL)
  * REFERENCES Links(LinkName, LinkURL)
  * );

* CREATE TABLE Links (
  * LinkName VARCHAR(64),
  * LinkURL VARCHAR(128)
  * );

* CREATE TABLE EventTypes(
  * EventTypeId INT,
  * EventTypeName VARCHAR(64),
  * CONSTRAINT PK_EventTypes PRIMARY KEY (EventTypeId)
  * );

* CREATE TABLE DeviceModels (
  * DeviceModel VARCHAR(64),
  * DeviceName VARCHAR(64),
  * DeviceType VARCHAR(64),
  * Carrier VARCHAR(64),
  * CONSTRAINT PK_DeviceModel PRIMARY KEY (DeviceModel)
  * );

* CREATE TABLE Devices(
  * SerialNumber VARCHAR(64),
  * DeviceModel VARCHAR(64) NOT NULL,
  * CONSTRAINT PK_SerialNumber PRIMARY KEY (SerialNumber),
  * CONSTRAINT FK_DeviceModel FOREIGN KEY (DeviceModel)
  * REFERENCES DeviceModels(DeviceModel)
  * );

* CREATE TABLE Purchases (
  * PurchaseDate DATETIME,
  * PurchaseStoreName VARCHAR(64),
  * PurchaseStoreCity VARCHAR(64),
  * PurchaseStoreState CHAR(2),
  * ECommFlag BOOLEAN,
  * CustomerID INT,
  * SerialNumber VARCHAR(64),
  * CONSTRAINT PK_CustomerID PRIMARY KEY (CustomerID),
  * CONSTRAINT FK_CustomerID FOREIGN KEY (CustomerID) 
  * REFERENCES Customers(CustomerID)
  * CONSTRAINT FK_SerialNumber FOREIGN KEY (SerialNumber) 
  * REFERENCES Devices(SerialNumber)
  * );

* CREATE TABLE Registrations (
  * RegistrationDate DATE,
  * RegistrationID INT,
  * RegistrationSourceID INT,
  * RegistrationSourceName VARCHAR(64),
  * DeviceModel VARCHAR(64),
  * CustomerID VARCHAR(64),
  * SerialNumber VARCHAR(64),
  * CONSTRAINT PK_Registrations PRIMARY KEY (RegistrationID),
  * CONSTRAINT FK_CustomerID FOREIGN KEY (CustomerID) 
  * REFERENCES Customers(CustomerID)
  * CONSTRAINT FK_SerialNumber FOREIGN KEY (SerialNumber) 
  * REFERENCES Devices(SerialNumber)
  * );

* DB-cleanup.sql

  * DROP TABLE Registrations CASCADE CONSTRAINTS;
  * DROP TABLE Purchases CASCADE CONSTRAINTS;
  * DROP TABLE Devices CASCADE CONSTRAINTS;
  * DROP TABLE DeviceModels CASCADE CONSTRAINTS;
  * DROP TABLE EventTypes CASCADE CONSTRAINTS;
  * DROP TABLE Events CASCADE CONSTRAINTS;
  * DROP TABLE EmailAddresses CASCADE CONSTRAINTS;
  * DROP TABLE EmailCampaigns CASCADE CONSTRAINTS;
  * DROP TABLE Customers CASCADE CONSTRAINTS;


