Changes to the Database Model Design  
Version 1.0.0  
- Assigned attribute types such as int and string to database attributes  
- Changed attribute Link Name of entity set Link to a unique attribute  
*Updated April 15, 2015  
  
Version 1.0.1  
- Assigned relationship set names  
- Added constraint from entity set Emails to entity set Campaign  
- Changed entity set Registration from a weak entity set to a strong entity set  
- Added attribute Reg ID to entity set Registration  
- Added constraint from entity set Registration to entity set Model  
- Changed entity set Stores from a strong entity set to a weak entity set  
*Updated April 17, 2015  
  
Version 1.0.2  
- Split entity set Events to Events and Event Type ID  
- Split entity set Model to Model and Carrier  
- Set attribute Carrier of entity set Carrier as primary key  
- Added attributes Event Type ID and Event Type Name to entity set Event Type  
*Updated April 20, 2015  
  
Version 1.0.3  
- Assigned relationship set names for (Events, Event Type ID) and (Model, Carrier)  
- Changed primary key Audience to attribute of entity set Campaign  
- Set One-to-One relationship set between entity set Stores and entity set Registrations  
- Removed constraint between relationship Bought at and entity set Registrations  
- Removed all discriminators from entity set Stores  
*Updated April 24, 2015  
  
Version 1.0.4 (Why are we preparing for so many potential versions?)  
- Renamed Emails to Messages and made it strong as opposed to weak  
- Removed Campaigns entity, folded it into Messages  
- Aggregated Email Addresses and Messages  
- Removed Events and replaced it's position with Event Type  
- Connected Links to the aggregation of Event Types and Messages  
*Updated April 30, 2015  
  
Version 1.0.5  
- Moved Gender to Customer account  
- Changed Customer Account primary key to include gender and reg_date due to data issues  
*Updated May 5, 2015  
  
Version 1.0.6  
- Added Deployment Date to primary key of messages  
*Updated May 13, 2015  
