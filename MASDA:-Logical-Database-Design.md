**CustomerAccounts**  
attributes: id, customer_id, permission, reg_date, tier, number_registrations  
primary keys: id  

**Customers**  
attributes: account, income, zip, state, gender, language  
primary key: account  
foreign keys: “account” referencing table “CustomerAccounts”  

**Carrier**  
attributes: id, name  
primary keys: id  

**Models**  
attributes: id, model_id, name, model_type, carrier  
primary key: id  
foreign keys: “carrier” referencing table “Carrier”  

**Devices**  
attributes: id, serial, model  
primary keys: id  
foreign key: “model” referencing table “Models”  
Constraints: Constrained by table “Models”, so “model” cannot be null  

**Registrations**  
attributes: id, reg_id, customer, device, model, source_id, source_name, reg_date  
primary keys: id  
foreign keys: customer referencing table CustomerAccounts, model referencing table Models, device referencing table Devices  
Constraints: Constrained by table “Models”, so “model” cannot be null. Constrained by table “CustomerAccounts”, so customer cannot be null  

**Stores**  
attributes: id, name, state, city, ecomm, purchase_date  
primary keys: id  
foreign keys: “id” referencing table “Registrations”  

**EmailAddresses**  
attributes: id, email_id, customer, domain  
primary keys: id  
foreign keys: “customer” referencing table “CustomerAccounts”  
Constraints: Constrained by table “CustomerAccounts”, so customer cannot be null  

**Campaigns**  
attributes: id, audience, campaign  
primary key: id  

**EmailInstances**  
attributes: id, email, version, subject_line, dep_date, deployment, campaign  
primary keys: id  
foreign keys: “email” referencing table “EmailAddresses”, “campaign” referencing table “Campaigns”  
Constraints: Constrained by table “EmailAddresses” so “email” cannot be null. Constrained by table “Campaign” so campaign cannot be null  

**Links**  
attributes: id, name, url  
primary keys: id  

**EventTypes**  
attributes: id, type_id, name  
primary keys: id  

**Events**  
attributes: date, event_type, email_instance, link  
primary keys: date, event_type, email_instance, link  
foreign keys: “event_type” referencing table “EventTypes”, “email_instance” referencing table “EmailInstances”, “link” referencing table “Links”  
Constraints: Constrained by table “Emails”, so “email_instance” cannot be null. Constrained by table “EventTypes”, so “event_type” cannot be null  
