# SELECT * FROM JoPo;
![JoPo](http://www.suomenpolkupyoratukku.fi/images/large/jopo24-turkoosi_LRG.jpg)
## Team Members

1. Delaney Giacalone

2. Esha Joshi

3. Nick Verbos

4. Andrew Wang

## Entity Sets

###CustomerEmail Entity Set:
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **email_id** | int | Unique Identifier of the customer email address |
| email_domain | String | Domain of customer email |
| audience | String | Customer segment

### CustomerAccount Entity Set:
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **customer_id** | int | Unique customer Identifier |
| permission | boolean | Optin/optout indicator for marketing communications |
| language | String | Language of customer | 
| customer_tier | String | Tier customer has been assigned to by BrandX |
| gender | char | Gender of customer|
| zip | int | Zip code of customer |
| state | String| State of customer |
| income_level | String | Customer Income |
| num_registrations | int | Number of registrations customer has

###RegistrationLocation Entity Set:
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **registration_source_id** | int | Identifier of the account registration source |
| source_name | int | Name of the registration source

###DeviceRegistration Entity Set
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **registration_id** | int | Unique registration |
| registration_date | Date | The date of registration|

###PurchaseInformation Entity Sets
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **purchase_store_name** | String | Purchase store name |
| **purchase_store_state** | String | Purchase store state |
| **purchase_store_city** | String | Purchase store city |
| ecomm_flag | boolean | ecommFlag

###DeviceSerial Entity Set:
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| serial_number | String | Serial number |

###DevicePurchaseDate Entity Set:
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| purchase_date | Date | Purchase date 

###Event Entity Set:
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| event_date | Date | When event happened

###EventTypes Entity Set:
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **event_type_id** | int | ID for email event types |
| **event_type_name** | String | Email event type

###EmailMessage Entity Set:	
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **campaign_name** | String | Name of email campaign |
| version | String | Creative version |
| subject_line | String | Email subject line |
| audience | String | Customer segment

###Deployment Entity Set:		
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **deployment_id** | int | Batch ID |
| **deployment_date** | Date | When email has been sent

###Link Entity Set:
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **link_name** | String | Link Alias, e.g. Hero Module or Contact Customer Service |
| url | String | Link URL

###DeviceModel Entity Set:
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **device_name** | String | Name of device, such as ‘Constellation 5’ |
| **carrier** | String | AT&T, Version, etc. |
| device_model | String | Model of Device |
| device_type | String | Phone, Tablet, etc.
## Relationship Sets

* Contains(DeviceRegistration, DeviceModel)
  * many-to-one
* DeviceRegistration participates in DeviceModel
* BoughtAt(DeviceRegistration, PurchaseInfo)
  * one-to-one
* DeviceRegistration participates in PurchaseInfo
* OptionallyHas(DeviceRegistration, DeviceInfo)
  * one-to-one
* RegistersDeviceTo(DeviceRegistration, RegistrationLocation)
  * one-to-one
* DeviceRegistration participates in RegistrationLocation
* IsRegisteredVia(CustomerAccount, DeviceRegistration)
  * many-to-many
* DeviceRegistration participates in CustomerAccount
* RegistersAccountTo(CustomerAccount, RegistrationLocation)
  * one-to-one
* CustomerAccount participates in RegistrationLocation
* Possesses(CustomerAccount, CustomerEmail)
  * one-to-many
* IsSentTo(EmailMessage, CustomerEmail)
  * many-to-many
* EmailMessage participates in CustomerEmail
* Happens(Event, IsSentTo(CustomerEmail, EmailMessage))
  * many-to-many
* Link(Links, Happens(Event, IsSentTo(CustomerEmail, EmailMessage)))
  * many-to-many
* Is(Event, EventType)
  * one-to-one
* Event participates in EventType
* ConsistsOf(IsSentTo(CustomerEmail, EmailMessage), Deployments)
  * one-to-many
* Deployments participates in EmailMessage
* LinksTo(EmailMessage, Link)
  * one-to-many
* ClickedLink(Event, Link)
  * one-to-many


## Functional Dependencies

### Account Registration Data
   * EmailID, Registration Date → CustomerID, Registration Source ID, Registration Source Name, Zip, State, Gender, Income Level, Permission, Language, Email Domain, Customer Tier
   * CustomerID, Registration Date → EmailID, Registration Source ID, Registration Source Name, Zip, State, Gender, Income Level, Permission, Language, Email Domain, Customer Tier
   * EmailID → CustomerID, Email Domain
   * CustomerID → Permission, Language, Customer Tier, Gender, Zip, State, Income Level
   * Registration Source ID → Registration Source Name

### Device Registration Data
   * Registration ID → Registration Source Name, Device Model, Serial Number, Purchase Date, Purchase Store Name, Purchase Store City, Ecomm Flag, Registration Date, CustomerID
   * Registration Source ID → Registration Source Name
   * Purchase Store Name → Purchase Store State, Purchase Store City, Ecomm Flag
   * CustomerId → Number of Registrations
   * Serial Number → Device Model, Purchase Date, Purchase Store Name, Purchase Store City, Purchase Store State, Ecomm Flag

### Email Event Data
   * EmailID, Campaign Name, Deployment Date, Event Type ID → Event Type Name
   * Event Type ID, Link Name, URL → Event Type Name
   * Campaign Name, Version, Audience → Subject Line
   * EmailID, Event Date, Deployment ID, Event Type ID → Campaign
   * EmailID → Audience
   * Deployment ID → Deployment Date
   * Link Name → URL

### Device Data 
   * Device Name → Device Type
   * Device Model → Device Type

## Entity Relationship Model
![Entity Relationship Model](http://www.gliffy.com/go/publish/image/7885189/L.png)

## List of Tables
[List of Tables](https://github.com/CSC366/Spring2015-Section-01/tree/master/SELECT*FROMJoPo%3B)

## Change Log
[Change Log](https://github.com/CSC366/Spring2015-Section-01/wiki/SELECT-*-FROM-JoPo;-Change-Log)

## Questions
[Q&A](https://github.com/CSC366/Spring2015-Section-01/wiki/SELECT-*-FROM-JoPo;-Q&A)

## Lab 5 Deliverables

[DB-setup.sql](https://github.com/CSC366/Spring2015-Section-01/blob/master/SELECT*FROMJoPo%3B/DB-setup.sql)

[lab5-SELECT*FROMJoPo;](https://github.com/CSC366/Spring2015-Section-01/blob/master/SELECT*FROMJoPo%3B/lab5-SELECT*FROMJoPo%3B.pdf)

## Lab 6 Deliverable

[lab6-SELECT*FROMJoPo;](https://github.com/CSC366/Spring2015-Section-01/blob/master/SELECT*FROMJoPo%3B/lab6-SELECT*FROMJoPo%3B.pdf)

[DB-Datawarehouse-setup.sql](https://github.com/CSC366/Spring2015-Section-01/blob/master/SELECT*FROMJoPo%3B/DB-Datawarehouse-setup.sql)

## Final Project Deliverable
### [Final Design Report](https://github.com/CSC366/Spring2015-Section-01/blob/master/SELECT*FROMJoPo%3B/cpe-366-final.pdf)
### SQL Files
1. [CREATE TABLE statements for the operational data store](https://github.com/CSC366/Spring2015-Section-01/blob/master/SELECT*FROMJoPo%3B/DB-setup.sql)
1. [CREATE TABLE statements for the data warehouse](https://github.com/CSC366/Spring2015-Section-01/blob/master/SELECT*FROMJoPo%3B/DB-Datawarehouse-setup.sql)
1. [SQL Statements customer reports](https://github.com/CSC366/Spring2015-Section-01/blob/master/SELECT*FROMJoPo%3B/DB-reports.sql)
 
### CSV files 
1. [AccountRegistrationReport.csv](https://github.com/CSC366/Spring2015-Section-01/blob/master/SELECT*FROMJoPo%3B/AccountRegistrationReport.csv)
1. [DeviceRegistrationReport.csv](https://github.com/CSC366/Spring2015-Section-01/blob/master/SELECT*FROMJoPo%3B/DeviceRegistrationReport.csv)
1. [EmailCampaignPerformance.csv](https://github.com/CSC366/Spring2015-Section-01/blob/master/SELECT*FROMJoPo%3B/EmailCampaignPerformance.csv)
