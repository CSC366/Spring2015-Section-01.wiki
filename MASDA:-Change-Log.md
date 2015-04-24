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
- Created Functional Dependencies Table  
*Updated April 17, 2015  
  
Version 1.0.2  
- Edited Functional Dependencies Table  
- Split entity set Events to Events and Event Type ID  
- Split entity set Model to Model and Carrier  
- Set attribute Carrier of entity set Carrier as primary key  
- Added attributes Event Type ID and Event Type Name to entity set Event Type  
*Updated April 20, 2015  
  
Version 1.0.3  
- Assigned relationship set names for (Events, Event Type ID) and (Model, Carrier)  
- Changed primary key Audience to attribute of entity set Campaign  
- Added constraint between relationship Bought at and entity set Stores  
- Removed constraint between relationship Bought at and entity set Registrations
*Updated April 24, 2015  