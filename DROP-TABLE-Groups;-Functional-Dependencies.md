# DROP TABLE Groups; Functional Dependencies

### Account Registration
* Email ID --> Customer ID, Email Domain
* Customer ID, Email ID --> Registration Date, Zip, State, Gender, Income Level, Permission, Language, Customer Tier
* Registration Source ID --> Registration Source Name

### Device Registration
* Registration Source ID --> Registration Source Name
* Registration ID --> Device Model, Serial Number, Registration Date, Purchase ID, Customer ID, Registration Source ID, Number of Registrations, Purchase Store Name
* Purchase Store Name --> Purchase Store State, Purchase Store City, Ecomm Flag
* Serial Number --> Device Model

### Email Event
* Event Type ID --> Event Type Name
* Email ID, Audience, Campaign Name, Version, Subject Line --> Deployment ID, Deployment Date
* Email ID, Audience, Campaign Name, Version, Subject Line, Event Date --> Event Type ID, Link Name, URL

### Device
* Device Model --> Device Name, Device Type, Carrier

