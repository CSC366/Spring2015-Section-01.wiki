**CustomerAccounts**  
attributes: id, customer_id, permission, reg_date, tier, number_registrations  
primary keys: id  
unique: customer_id

**Customers**  
attributes: account, income, zip, state, gender, language  
primary key: account  
foreign keys: “account” referencing table “CustomerAccounts”  

**Carrier**  
attributes: id, name  
primary keys: id  
unique: name

**Models**  
attributes: id, model_id, name, model_type, carrier  
primary key: id  
foreign keys: “carrier” referencing table “Carrier”  
unique: model_id

**Devices**  
attributes: id, serial_num, model  
primary keys: id  
foreign key: “model” referencing table “Models”  
Constraints: Constrained by table “Models”, so “model” cannot be null  
unique: serial_num

**Registrations**  
attributes: id, reg_id, customer, device, model, source_id, source_name, reg_date  
primary keys: id  
foreign keys: customer referencing table CustomerAccounts, model referencing table Models, device referencing table Devices  
Constraints: Constrained by table “Models”, so “model” cannot be null. Constrained by table “CustomerAccounts”, so customer cannot be null  
unique: reg_id

**Stores**  
attributes: id, name, state, city, ecomm, purchase_date  
primary keys: id  
foreign keys: “id” referencing table “Registrations”  

**EmailAddresses**  
attributes: id, email_id, customer, domain  
primary keys: id  
foreign keys: “customer” referencing table “CustomerAccounts”  
Constraints: Constrained by table “CustomerAccounts”, so customer cannot be null 
unique: email_id 

**Messages**  
attributes: id, campaign_name, audience, email, version, subject_line, dep_date, deployment, campaign  
primary keys: id  
foreign keys: “email” referencing table “EmailAddresses”  
unique: (campaign_name, audience, version)  

**Recieve**
attributes: id, message, email
primary id: id
foreign keys: "message" referencing table "Messages", "email" referencing table "EmailAddresses"
unique: (message, email)

**EventTypes**  
attributes: id, type_id, name  
primary keys: id  
unique: type_id

**Generate**  
attributes: id, event_date, email, message, event_type
primary keys: id  
foreign keys: “event_type” referencing table “EventTypes”, “email” referencing table “Emails”, "message" referencing "Messages
unique: (event_date, email, message, event_type)

**Links**  
attributes: id, name, url, message
primary keys: id
foreign keys: "message" referencing "Messages"
unique: (name, url, message)

**Clicked**
attributes: id, generated, link
primary keys: id
foreign keys: "generated" referencing table Generate, "link" referencing table "Links"
unique: (generated, link)
