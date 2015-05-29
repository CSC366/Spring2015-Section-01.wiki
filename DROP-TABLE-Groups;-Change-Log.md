# DROP TABLE Groups; Change Log


* Changed name of Email_Campaign to Email_Variant. (4/15/15)
* Culled out of Email_Event attributes URL and Link Name and made a new Entity called Email_Link. (4/15/15)
* Added types to the E-R Model’s Entities and Relationship. (4/15/15)
* Removed from Device Models attribute Carrier and made a new Entity called Carrier_Table (4/24/15)
* Changed name of Email_Variant to Messages (4/27/15)
* Added Messages_Key to Email_Link (4/27/15)
* Added an aggregate around the aggregate (around Email_Addresses, and Messages) and Email_Event_Type. (4/27/15)
* Made Email_Link a weak entity set.  (4/27/15)
* Added Has_Link relationship between Email_Link and Messages. (4/27/15)
* Added unique constraints to all the models. (4/27/15)
* Remove Name, State from Stroes Table in sql file. (4/27/15)
* Change all VARCHAR from 1000 to 100
* Add Keys to Entities Description. (4/27/15)  
* Add new aggregate to Entities Description. (4/27/15) 
* Move Deploument_Date from Messages to Email_Sent. (4/27/15)
* Culled from Customers all attributes but Customer ID and made a new Entity called Customers_Data. (4/28/15)
* Culled from Customers attribute Number of Registrations and placed into the Device Registrations Entity. (4/28/15)
* Added Has_Data relationship between Customers and Customers_Data (4/28/15)
* Expanded Email_Sent unique constraint to include Deployment ID and Date (4/29/15)
* Made an entry set called Email_Line with a weak relationship with Messages (5/06/15)

