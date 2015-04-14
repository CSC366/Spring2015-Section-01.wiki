# DROP TABLE Groups; E-R Model

![DROP TABLE Groups; E-R Model](http://i.imgur.com/E2Kl3Cn.png)

## Entities
* Registration_Sources(Registration Source ID, Registration Source Name)
* Customers(Customer ID, Zip, State, Gender, Income Level, Permission, Language, Registration Date, * * * * Customer Tier, Number of Registrations)
* Email_Addresses(Email ID, Email Domain)
* Device_Models(Device Model, Device Name, Device Type, Carrier)
* Stores(Purchase Store Name, Purchase Store State, Purchase Store City)
* Device_Registrations(Registration ID, Registration Date, Ecomm Flag, Purchase Date, Serial Number)
* Email_Campaign(Audience, Campaign Name, Version, Subject Line, Deployment Date)
* Email_Event_Type(Event Type ID, Event Type Name)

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
* Device_Reg_via(Device_Registrations, Registration_Sources)
    * One-to-many
    * Required
* Purchased_At(Device_Registrations, Stores)
    * One-to-many
    * Optional
* Email_Sent(Email_Addresses, Email_Campaign)
    * Many-to-many
    * Attributes:
        * Deployment ID
* Email_Action(aggregate Email_Sent(Email_Addresses, Email_Campaign), Email_Event_Type)
Many-to-many
    * Attributes:
        * Event Date
        * Link Name
        * URL