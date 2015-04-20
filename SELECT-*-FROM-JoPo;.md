# SELECT * FROM JoPo;
![JoPo](http://www.suomenpolkupyoratukku.fi/images/large/jopo24-turkoosi_LRG.jpg)
## Team Members

1. Delaney Giacalone

2. Esha Joshi

3. Nick Verbos

4. Andrew Wang

## Entity Sets
### Customer Entity Set
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **customerID** | int | Unique customer Identifier |
| emailID | string | Unique Identifier of the customer email address |
| zip | int | Zip code of customer |
| state | string | State of customer |
| gender | char | Gender of customer |
| incomeLevel | string | Customer Income |
| permission | string | Optin/optout indicator for marketing communications |
| language | string | Language of customer |
| emailDomain | string | Domain of customer email |
| customerTier | string | Tier customer has been assigned to by BrandX |
| regDate | string | The date of registration |

### Registration Entity Set
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **regSourceID** | int | Identifier of the account registration source |
| regSourceName | string | Name of the registration source |

### Device Entity Set
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| customerID | int | Unique customer identifier |
| deviceModel | string | Device model |
| serialNumber | int | Serial number | 
| purchaseDate | string | Purchase date |
| ecommFlag | boolean | Indicator if purchased on ecomm site |
| numReg | int | Number of registrations customer has |
| regDate | string | The date of registration |
| **regID** | int | Unique registration |

### Store Entity Set
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **storeID** | int | store id |
| storeName | string | Purchase store name |
| storeState | string | Purchase store state |
| storeCity | string | Purchase store city |

### Customer Events Entity Set
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **customerID** | int | Unique customer identifier |
| linkName | string | Link Alias, e.g. Hero Module or Contact Customer Service |
| url | string | Link URL |

### Email Entity Set
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **audience** | string | Customer segment |
| **campaignName** | string | Name of email campaign |
| subjectLine | string | Email subject line |
| **version** | int | Creative version |

### Deployment Entity Set
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| deployDate | string | When email has been sent |
| **deployID** | int | Batch ID |

### Event Entity Set
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **eventTypeID** | int | ID for email types |
| eventTypeName | string | Email Type |
| **eventDate** | string | When event happened |

### Device Data Entity Set
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| **model** | string | Model of Device, relationship with Device Registration Data (#2) |
| **name** | string | Name of device, such as ‘Constellation 5’ |
| type | string | Phone, Tablet, etc. |
| **carrier** | string | AT&T, Version, etc. |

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