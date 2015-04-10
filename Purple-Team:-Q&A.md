1. Customer ID, registration ID - int or string, length?  
2. What is the "customer tier" field in account registration data?
   
   -determined by number of products you have REGISTERED from BrandX. Tiers are bronze, silver, gold, etc
3. Is the "customer tier" field related to the "audience" field?
   
   -no
4. What is the "version" field in email event data?
   
   -For campaigns with multiple touches, subsequent emails will have a new version as well as deployment date
   -version is a string
   -multiple creative versions may be sent in the same campaign at the same time
5. Is the "version" field related to the "audience" field?
   
   -no
6. Can a device be registered more than once?registered by a new customer.
   
   -yes. Either a device can be registered both online AND in store, or it can be registered, sold, 
    and registered by a new customer.
   -A device may also have multiple purchase dates, but not by the same customer
7. Can we get better than date granularity from the "Event Date" field of the Email Event Data?
   
   -yes, precise time of day
8. Are device model numbers unique?
   
   -yes
9. What type of locations? Stores, registrations sources?
10. Do we need a table for information about specific phones, or will this be contained in the registration data?
11. In report 2, account registration report, do you want the count of customer IDs for each combination of state, month, and permission?
12. How many distinct links do you use? Less than 1,000? A million?
   
   -a lot
13. Do all emails in a batch version have identical subject, link, etc?
   
   -yes
