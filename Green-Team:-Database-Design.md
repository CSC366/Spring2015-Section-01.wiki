* [Functional Dependencies](#functional-dependencies)
* [E-R Diagram](#e-r-diagram)
* [Entity Sets](#entity-sets)
* [Relationship Sets](#relationship-sets)
* [Aggregates](#aggregates)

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

## E-R Diagram

![](https://cloud.githubusercontent.com/assets/4530489/7131921/22c774d6-e239-11e4-99aa-79b1fea5ad27.png)

## Entity Sets

### EmailCampaigns
Type | Attribute
--- | ---
String | **CampaignName**
String | **Audience**
String | **Version**
String | **SubjectLine**

### EmailMessages
_Weak Entity Set_

### Events
Type | Attribute
--- | ---
Datetime | **EventDate**
String | **LinkName**
String | **LinkURL**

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

### SentTo (EmailMessage, EmailAddress)
_Many-to-one relationship_  
_Identifying relationship for EmailMessage_

Type | Attribute
--- | ---
Int | **DeploymentId**
Date | DeploymentDate

### IsTypeOf (Event, EventType)
_Many-to-one relationship_

### HasA (Customer, EmailAddress)
_One-to-many relationship_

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

### Contains (Registration, Device)
_Many-to-one relationship_

### IsKindOf (Device, DeviceModel)
_Many-to-one relationship_

## Aggregates

###Creates (SentTo, Event)
_Many-to-many relationship_