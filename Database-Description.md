#Database Description#

* List of Tables, Attributes and Primary Keys

  RegSources | Attributes | Primary Key
  --------- | :--------: | -------
|| Id | Primary Key
|| Name |

  URLS | Attributes | Primary Key
  --------- | :--------: | -------
|| Id | Primary Key
|| URL |
|| Link |

* Attributes (URL, Link) form a unique key

  Devices | Attributes | Primary Key
  --------- | :--------: | -------
|| Model | Primary Key
|| Name |
|| Type |
|| Carrier |

  Customers | Attributes | Primary Key
  --------- | :--------: | -------
|| Id | Primary Key
|| Zip |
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
|| Id | Primary Key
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
|| Id | Primary Key
|| TypeId |
|| TypeName |
