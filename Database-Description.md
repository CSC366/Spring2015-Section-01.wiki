#Database Description#

* List of Tables, Attributes and Primary Keys

  RegSources | Attributes | Primary Key
  --------- | :--------: | -------
|| Id | Primary Key
|| Name |

  URLS | Attributes | Primary Key
  --------- | :--------: | -------
|| URL | Primary Key
|| Link | Primary Key

  Devices | Attributes | Primary Key
  --------- | :--------: | -------
|| Model | Primary Key
|| Name |
|| Type |
|| Carrier |

  Customers | Attributes | Primary Key
  --------- | :--------: | -------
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
|| RegSrc |

* Attribute RegSrc is a foreign key referencing Id in table "RegSources"

  Emails | Attributes | Primary Key
  --------- | :--------: | -------
|| Id |
|| Customer |
|| Domain |

* Customer is a foreign key referencing Id in table "Customers"

  Registrations | Attributes | Primary Key
  --------- | :--------: | -------
|| Id | Primary Key
|| PurchaseDate |
|| PurchaseStore |
|| PurchaseState |
|| PurchaseCity |
|| Ecomm |
|| Serial |

  Campaigns | Attributes | Primary Key
  --------- | :--------: | -------
|| Id | Primary Key
|| Name |
|| Audience |

  Messages | Attributes | Primary Key
  --------- | :--------: | -------
|| DeployId | Primary Key
|| DeployDate | 
|| Subject |
|| Version |

  Events| Attributes | Primary Key
  --------- | :--------: | -------
|| TypeId | Primary Key
|| TypeName |


__Identification of any foreign keys (this can be done on separate
lines, in the form, "Attributes X, Y, Z are a foreign key
referencing table R".__  
__Specification of any constraints on the database that cannot be
preserved in the database schema, but must be kept track of by
the software (if such exist).__  