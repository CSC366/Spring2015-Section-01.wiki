**1. What is the "customer tier" field in account registration data?**
   
   -Determined by number of products you have REGISTERED from BrandX. Tiers are bronze, silver, gold, etc.

**2. Is the "customer tier" field related to the "audience" field?**
   
   -No.

**3. What is the "version" field in email event data?**
   
   -For campaigns with multiple touches, subsequent emails will have a new version as well as deployment date
   -Version is a string.
   -Multiple creative versions may be sent in the same campaign at the same time.

**4. Is the "version" field related to the "audience" field?**
   
   -No.

**5. Can a device be registered more than once?registered by a new customer.**
   
   -Yes. Either a device can be registered both online AND in store, or it can be registered, sold, 
    and registered by a new customer.
   -A device may also have multiple purchase dates, but not by the same customer.

**6. Can we get better than date granularity from the "Event Date" field of the Email Event Data?**
   
   -Yes, precise time of day.

**7. Are device model numbers unique?**
   
   -Yes.

**8. How many distinct links do you use? Less than 1,000? A million?**
   
   -A lot.

**9. Do all emails in a batch version have identical subject, link, etc?**
   
   -Yes.
