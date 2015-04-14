### Place your Team's Q/A here. Please try to not add any redundant information.

# Data Information
## Account Registration Data
* **Customers can only have one account**
>  If I made two accounts, I would be two separate “customers”

* **Are email ID and customer ID different? Purpose of email ID?**
> Possible for one customer ID to have multiple email IDs

* **What is Income data**
>    * Will be a range, probably a string

* **What is the Customer tier attribute**
> * Identifies different groups of customers
> * Platinum, Gold, Silver
> * Number of products of Brand X owned by customer
> * More products = higher tier
> * Based on number of products registered

* **How are Email ID and Customer ID different? Why have both?**
> * Customer ID uniquely identifies customers
> * Email ID uniquely identifies email addresses
> * They will not always be the same, as customers have the ability to update their email address.
>    * This means that one Customer ID may relate to 2+ Email IDs

## Device Registration Data
* **Do device registrations have a source? Or is that only for accounts?**
> Devices can be registered in store or online. Same thing goes for customer accounts.

* **Can there be multiple registrations per device? Can multiple people be registered to the same device at the same time?**
>    * Yes, theoretically but will have difference RegistrationId
>    * Deduplication should take care of this issue though
>    * Will keep only most recent record of device type
>    * No serial numbers on two registrations (two devices) will end up with just one device registration
>    * Device CAN be registered again by a different customer
>    * Deduplication looks at customer and model
>    * If customer is different, it won’t drop one of the registrations

* How is device registered to a customer?
> Device is attached to the person who registered it

* **Possible for one device to have multiple purchase dates, but the same customer cannot purchase the same device twice**

* **Brand X does not sell products directly**
> *Carriers, etc do not give sales data back
> *All purchase info is found through registration data
> *Purchase date is self-reported

* **Are serial numbers always unique?**
> Serial number is self-reported, so it may not be accurate and may be null.


## Email Event Data
* **Is the Campaign Name of an Email Campaign unique?**  
>Yes, Campaign Name is the highest level of a Campaign hierarchy

* **What are the the "version" and "Audience" attributes used for?**
> version and Audience is used for emails.
> * Audiences:
>    * Recent owners
>    * People with phones
>    * etc
> * What is an Email Event Version? 
> Description (string) of different emails that are part of the same Email Campaign. For example, it can differentiate emails sent on different days in a period of time or A/B testing.

* **Campaign name identifies email event?**
>    * Name is one of the keys that identifies unique event
>    * Customer ID, Campaign Name, Deployment ID, Event Type ID defines a unique event

* **Email can and will have multiple links**
> For a given campaign, an email may have 10-20 links

* **Click to Open Rate and Click Rate have identical descriptions, can you distinguish between them?**
> Under the first report, Click to Open Rate should be "Unique Emails Clicked/Unique Emails OPENED"

* **How specific is the Event Date? Day/Hours/Minutes/ms?**
> Event Date will be provided as a DATETIME

* **How many distinct links do you use? Less than 1,000? A million?**
> a lot

* **Do all emails in a batch version have identical subject, link, etc?**
> * Yes
> * Batches are the same email to a different set of people

## Device Data
* **Device model**
  > Unique across all models, but not in data overall

# Other
* **How will we know what data types to choose?  Can we assume them?**
> Assume datatypes, but change it when you get the data files.

* **Some fields will be nullable, some will not**
>  Some fields can never be null (Campaign name, Customer name)

