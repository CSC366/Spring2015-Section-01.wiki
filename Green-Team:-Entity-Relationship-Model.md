# Initial E-R Model

![](https://cloud.githubusercontent.com/assets/4530489/7040585/9933f7ec-dd85-11e4-846f-80654cc56ee5.png)

### Email Campaigns
String Campaign Name  
String Audience  

### Emails
String Subject Line  
Date Deployment Date  
Int Deployment ID  

### Events
Int Event Type ID  
String Event Type Name  

### Triggers(Customer, Event...)
Date Event Date  
String Link Name  
String URL  

### Devices
String Device Model  
String Device Name  
String Device Type  
String Carrier  

### Purchases(Customer, Device)
Date Purchase Date  
String Purchase Store Name  
String Purchase Store State  
String Purchase Store City  
Boolean Ecomm Flag  

### Registers(Customer, Device)
Date Registration Date  
Int Registration ID  
Int Registration Source ID  
String Registration Source Name  
String Device Name  
Int Serial Number  

### Customers
Int Customer ID  
String Audience  
String Email ID  
Int ZIP  
String State  
String Gender  
String Income Level  
Boolean Permission  
String Language  
String Email Domain  
String Customer Tier  
Int Number of Registrations  
