#Database Description#

* List of Tables, Attributes and Primary Keys

  Tables | Attributes | Primary Key
  --------- | :--------: | -------
  RegSources | | 
  || Id | Primary Key
  || Name |
URLs | | 
|| URL | Primary Key
|| Link | Primary Key
Devices | | 
|| Model | Primary Key
|| Name |
|| Type |
|| Carrier |
Customers | | 
|| Id | Primary Key
|| ZIP |
|| State |
|| Gender |
|| Income |
|| Permission |
|| Language |
|| RegDate |
|| Tier |
|| NumReg |
Emails | | 
|| Id |
|| Customer |
|| Domain |
Registrations | | 
|| Id | Primary Key
|| PurchaseDate |
|| PurchaseStore |
|| PurchaseState |
|| PurchaseCity |
|| Ecomm |
|| Serial |
Campaigns | | 
|| Id | Primary Key
|| Name |
|| Audience |
Messages | |
|| DeployId | Primary Key
|| DeployDate | 
|| Subject |
|| Version |
Events | | 
|| TypeId | Primary Key
|| TypeName |


__Identification of any foreign keys (this can be done on separate
lines, in the form, "Attributes X, Y, Z are a foreign key
referencing table R".__  
__Specification of any constraints on the database that cannot be
preserved in the database schema, but must be kept track of by
the software (if such exist).__  