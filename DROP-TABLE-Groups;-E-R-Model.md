# DROP TABLE Groups; E-R Model

![DROP TABLE Groups; E-R Model](http://i.imgur.com/MAuzvT7.png)

## Entities
* Registration_Sources(Registration Source ID (String), Registration Source Name (String))
* Customers(Customer ID (String))
* Email_Addresses(Email ID (String), Email Domain (String))
* Device_Models(Device Model (String), Device Name (String), Device Type (String), Number of Registrations (Int))
* Stores(Purchase Store Name (String), Purchase Store State (String), Purchase Store City (String))
* Device_Registrations(Registration ID (String), Registration Date (Date), Ecomm Flag (Boolean), Purchase Date (Date), Serial Number (String))
* Email_Campaign(Audience (String), Campaign Name (String), Version (String), Subject Line (String), Deployment Date (Date))
* Email_Event_Type(Event Type ID (String), Event Type Name (String))
* Email_Link(URL (String), Link Name (String))
* Carrier_Table(Carrier(String))
* Customers_Data(Zip (Int), State (String), Gender (String), Income Level  (String), Permission (Boolean), Language (String), Registration Date (Date), Customer Tier (String))

## Relationships
* Cust_Reg_via(Customers, Registration_Sources)
    * One-to-many
    * Required
* Has_email(Customers, Email_Addresses)
    * One-to-many
    * Required
* Owned_by(Device_Registrations, Customers)
    * One-to-Many
    * Required
* Registered_Device(Device_Registrations, Device_Models)
    * One-to-many
    * Optional
* Carrier_Table_via(Carrier_Table, Device_Models)
    * One-to-many
    * Required
* Device_Reg_via(Device_Registrations, Registration_Sources)
    * One-to-many
    * Required
* Purchased_At(Device_Registrations, Stores)
    * One-to-many
    * Optional
* Email_Sent(Email_Addresses, Email_Campaign)
    * Many-to-many
    * Attributes:
        * Deployment ID (String)
* Has_Data(Customers, Customers_Data)
    * One-to-Many
    * required
* Email_Action(aggregate Email_Sent(Email_Addresses, Email_Campaign), Email_Event_Type)
Many-to-many
    * Attributes:
        * Event Date (Date)
      