#Questions:  
Q1: Do we need all the attributes/data for our database design? (Are we allowed to not include attributes?)  
A1: If we are 100% sure we can retrieve that data from our remaining data.  
Q2: What are we designing for? A general database for all information? Or for specifically the 3 reports we are given?  
A2:  
Q3: Can a device be registered multiple times? By different/same person(s) as well? (Possible multiple device registration IDs per person)  
A3: Yes. But by different people.  
Q4: Can a device be purchased multiple times? (One device ID with multiple purchase id, dates, etc.)  
A4: Yes. But only by different people.  
Q5: Can numerous accounts be held by one customer?  
A5: One customer for each account. But a customer can have multiple emails.  
Q6: One campaign for one email?  
A6: There can multiple emails sent in one campaign.  
Q7: Can one account have more than one email?  
A7: Yes. An account/customer can have multiple emails associated with it.  
Q8: Device registered by a customer or account?  
A8: A customer is an account. Device registered by email.    
Alex  
Q1: How are we supposed to include foreign keys in our design?  
Don't    
[MASDA Mainpage](https://github.com/CSC366/Spring2015-Section-01/wiki/MASDA)