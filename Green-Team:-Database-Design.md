![](https://cloud.githubusercontent.com/assets/4530489/7131835/688b2d92-e238-11e4-9852-c25e6c1ddd89.png)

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
_Weak Entity Set_  
_CustomerID is a discriminating attribute_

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