* [E-R Diagram](#e-r-diagram)
* [Entity Sets](#entity-sets)
* [Relationship Sets](#relationship-sets)
* [Aggregates](#aggregates)
* [Functional Dependencies](#functional-dependencies)

## E-R Diagram

![](http://i.imgur.com/RYNKFML.jpg)

## Entity Sets

### EmailCampaigns
Type | Attribute
--- | ---
String | **CampaignName**

### EmailMessages
_Weak Entity Set_  
_Audience, Version, SubjectLine are pseudo IDs_

Type | Attribute
--- | ---
String | **Audience**
String | **Version**
String | **SubjectLine**

### Events
_Weak Entity Set_  
_EventDate is pseudo ID_

Type | Attribute
--- | ---
Timestamp | **EventDate**

### Links
_Weak Entity Set_

Type | Attribute
--- | ---
String | **LinkName** (pseudo ID)
String | **LinkURL** (pseudo ID)

### EventTypes
Type | Attribute
--- | ---
Int | **EventTypeID**
String | EventTypeName

### Devices
Type | Attribute
--- | ---
String | **SerialNumber**

### DeviceModels
Type | Attribute
--- | ---
String | **DeviceModel**
String | DeviceType
String | DeviceName
String | Carrier

### Customers
Type | Attribute
--- | ---
Int | **CustomerID**
Int | ZIP
String | State
String | Gender
String | IncomeLevel
Boolean | Permission
String | Language
String | CustomerTier
Int | NumberOfRegistrations

### EmailAddresses
Type | Attribute
--- | ---
String | **EmailID**
String | EmailDomain

### Registrations
Type | Attribute
--- | ---
Date | RegistrationDate
Int | **RegistrationID**
Int | RegistrationSourceID
String | RegistrationSourceName

## Relationship Sets

### BelongsTo (EmailMessage, EmailCampaign)
_Many-to-one relationship_  
_Identifying relationship for EmailMessage_  
_Required for EmailMessage_

### SentTo (EmailMessage, EmailAddress)
_Many-to-one relationship_  
_Identifying relationship for EmailMessage_  
_Required for EmailMessage_

Type | Attribute
--- | ---
Int | **DeploymentId**
Timestamp | DeploymentDate

### HasLink (EmailMessage, Link)
_Many-to-one relationship_  
_Identifying relationship for Link_  
_Required for Link_

### IsTypeOf (Event, EventType)
_Many-to-one relationship_   
_Identifying relationship for Event_  
_Required for Event_

### HasEmail (Customer, EmailAddress)
_One-to-many relationship_  
_Required for EmailAddress_

### Purchases (Customer, Devices)
_Many-to-many relationship_

Type | Attribute
--- | ---
Date | PurchaseDate
String | PurchaseStoreName
String | PurchaseStoreState
String | PurchaseStoreCity
Boolean | EcommFlag

### Makes (Customer, Registration)
_One-to-many relationship_  
_Required for Registration_

### HasDeviceModel (Registration, DeviceModel)
_Many-to-one relationship_  
_Required for Registration_

### HasDevice (Registration, Device)
_Many-to-one relationship_

### IsKindOf (Device, DeviceModel)
_Many-to-one relationship_  
_Required for Device_

## Aggregates

### Creates (SentTo, Event)
_Many-to-many relationship_  
_Identifying relationship for Event_

## Functional Dependencies

### Account Registration
* (Customer ID) → (Registration Source ID, Registration Source Name, ZIP, State, Gender, Income Level, Permission, Language, Registration Date, Customer Tier)
* (Email ID) → (Customer ID, Email Domain)
* (Registration Source ID) → (Registration Source Name)

### Device Registration
* (Registration ID) → (Customer ID, Registration Source ID, Registration Source Name, Device Model, Serial Number, Purchase Date, Purchase Store Name, Purchase State, Purchase City, Ecomm Flag, Registration Date)
* (Customer ID) → (Number of Registrations)
* (Registration Source ID) → (Registration Source Name)
* (Serial Number) → (Device Model)

### Email Event
* (Event Type ID) → (Event Type Name)

### Device Data
* (Device Model) → (Device Name, Device Type, Carrier)
