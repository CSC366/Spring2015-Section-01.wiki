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

### Deploy Entity Set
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

4. Register From (Customer, Registration) (one to many)

5. Registered (Customer, Device) (one to many)

6. Has (Customer, Email) (one to one)

7. Subscribed (Email, Campaign) (many to one)

8. Gets (Email, EmailEvent) (one to many)

9. Is (Campaign, Deployment) (one to many)

## Entity Relationship Model
![Entity Relationship Model](http://www.gliffy.com/go/publish/image/7740741/L.png)

## Questions
[Q&A](https://github.com/CSC366/Spring2015-Section-01/wiki/SELECT-*-FROM-JoPo;-Q&A)
