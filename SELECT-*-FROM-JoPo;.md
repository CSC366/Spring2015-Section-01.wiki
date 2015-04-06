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
| customerID | int | Unique customer Identifier |
| *emailID | string | Unique Identifier of the customer email address |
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
| regSourceID | int | Identifier of the account registration source |
| regSourceName | string | Name of the registration source |

### Device Entity Set
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| *customerID | int | Unique customer identifier |
| *deviceModel | string | Device model |
| *serialNumber | int | Serial number | 
| purchaseDate | string | Purchase date |
| ecommFlag | boolean | Indicator if purchased on ecomm site |
| numReg | int | Number of registrations customer has |
| regDate | string | The date of registration |
| regID | int | Unique registration |

### Store Entity Set
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| storeID | int | store id |
| storeName | string | Purchase store name |
| storeState | string | Purchase store state |
| storeCity | string | Purchase store city |

### Customer Events Entity Set
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| customerID | int | Unique customer identifier |
| linkName | string | Link Alias, e.g. Hero Module or Contact Customer Service |
| url | string | Link URL |

### Email Entity Set
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| emailID | int | Email ID (unique) |
| audience | string | Customer segment |
| campaignName | string | Name of email campaign |
| subjectLine | string | Email subject line |
| version | int | Creative version |

### Deploy Entity Set
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| deployDate | string | When email has been sent |
| deployID | int | Batch ID |

### Event Entity Set
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| eventTypeID | int | ID for email types |
| eventTypeName | string | Email Type |
| eventDate | string | When event happened |

### Device Data Entity Set
| Name        | Type           | Description  |
| ------------- |:-------------:| -----:|
| model | string | Model of Device, relationship with Device Registration Data (#2) |
| name | string | Name of device, such as ‘Constellation 5’ |
| type | string | Phone, Tablet, etc. |
| carrier | string | AT&T, Version, etc. |


## Relationship Sets
1. Device Data ← Device Registration Data
1. * model ← deviceModel (many to one)
2. Account Registration Data ← Device Registration Data
2. * customerID ← customerID (one to one)
2. * regSourceID ← regSourceID (one to one)
2. * regSourceName ← regSourceName (one to one)
3. Account Registration Data ← Email Event Data
3. * customerID ← customerID (one to one)
4. Account Registration Data ← Registration


## Entity Relationship Model
![](https://lh3.googleusercontent.com/-d21Q73gJ98c/VSMVMANMU-I/AAAAAAAAAgM/bSF3FZidwZY/w358-h515-no/ERDiagram.png)

## Questions
[Q&A](https://github.com/CSC366/Spring2015-Section-01/wiki/SELECT-*-FROM-JoPo;-Q&A)
