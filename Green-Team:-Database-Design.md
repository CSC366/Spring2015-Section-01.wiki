![](http://i.imgur.com/paZWUtR.jpg)

## Entity Sets

### EmailCampaigns
Type | Attribute
--- | ---
String | **CampaignName**
String | **Audience**
String | **Version**
String | **SubjectLine**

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

### EmailMessages
Type | Attribute
--- | ---

## Relationship Sets

## Aggregates