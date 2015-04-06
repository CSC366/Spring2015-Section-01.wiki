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



## Relationship Sets

## Entity Relationship Model
![](https://lh3.googleusercontent.com/-d21Q73gJ98c/VSMVMANMU-I/AAAAAAAAAgM/bSF3FZidwZY/w358-h515-no/ERDiagram.png)

## Questions
[Q&A](https://github.com/CSC366/Spring2015-Section-01/wiki/SELECT-*-FROM-JoPo;-Q&A)
