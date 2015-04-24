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
| customer_id | int | Unique customer Identifier |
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

###DeviceInformation Entity Set:
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **serial_number** | String | Serial number |
| device_model | String | Device model |
| purchase_date | Date | Purchase date 

###Event Entity Set:
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **email_id** | int | Unique identifier of the email ID |
| **event_type_id** | int | ID for email event types |
| event_date | Date | When event happened

###EventTypes Entity Set:
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **event_type_id** | int | ID for email event types |
| **event_type_name** | String | Email event type

###Campaign Entity Set:	
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **campaign_name** | String | Name of email campaign |
| **version** | String | Creative version |
| subject_line | String | Email subject line |
| audience | String | Customer segment

###Deployment Entity Set:		
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **deployment_id** | int | Batch ID |
| deployment_date | Date | When email has been sent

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

1. Belongs (Device, DeviceModel) 
   * many to one
   * Device Participates in Device Model
2. Sells (Store, Device) 
  * one to many
  * Device participates in Store
3. Completes (Customer, Registration) 
  * one to one
  * Customer participates in Registration
4. Registers (Customer, Device) 
  * many to many
  * Device participates in Customer
5. Receives (Customer, EmailMessage) 
  * many to many
6. Subscribes (EmailMessage, Campaign) 
  * many to many
  * EmailMessage participates in Campaign
7. Has (EmailMessage, EmailEvent) 
  * one to many
8. Is (Campaign, Deployment) 
  * one to many
  * Deployment participates in Campaign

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
   * EmailID, Campaign Name, Deployment Date, Event Type Name → Event Type ID
   * Event Type ID, Link Name, URL → Event Type Name
   * Campaign Name, Version, Deployment ID → Subject Line, Audience
   * EmailID, Event Date, Deployment ID, Event Type ID → Campaign
   * EmailID → Audience
   * Deployment ID → Deployment Date
   * Link Name → URL

### Device Data 
   * Device Name, Carrier → Device Model, Device Type

## Entity Relationship Model
![Entity Relationship Model](http://www.gliffy.com/go/publish/image/7740741/L.png)

## Change Log
* Added functional dependencies 

## Questions
[Q&A](https://github.com/CSC366/Spring2015-Section-01/wiki/SELECT-*-FROM-JoPo;-Q&A)