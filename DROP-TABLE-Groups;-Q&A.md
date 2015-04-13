# DROP TABLE Groups; Q&A

## Specific Questions
**Device Reg: Can multiple devices be registered in the same registration?**

**Account Reg: Can a given Customer ID have multiple account registrations?**

**Email Event Data: Is version for the specific campaign or campaign and audience together?**

**Email Event Data: What is subject line connected to? Same for every version? Campaign? Audience?**

**Device Data: What do devices names look like? Are they the same for all modes in a device family? ie Color, storage size, carrier**

**Account Reg: Registration Source and Name - are they shared between Account and Device Registration or are they unique?**

**Email Event Data: Is Deployment Date linked to each email? (Exact time it was sent?) Or was it the time the batch was sent?**

**Email Event Data: Is the “Event Type ID” unique to each type?**

## Other Questions and Notes

* Are email ID and customer ID different? Purpose of email ID?**
    * Possible for one customer ID to have multiple email IDs
* Customer tier attribute
    * Identifies different groups of customers
    * Platinum, Gold, Silver
    * Number of products of Brand X owned by customer
    * More products = higher tier
    * Based on number of products registered
* Brand X does not sell products directly
    * Carriers, etc do not give sales data back
    * All purchase info is found through registration data
    * Purchase date is self-reported
* Device is attached to the person who registered it
* Devices can be registered multiple times by multiple customers?
    * Yes, theoretically
    * Deduplication should take care of this issue though
    * Will keep only most recent record of device type
    * No serial numbers on two registrations (two devices) will end up with just one device registration
    * Device CAN be registered again by a different customer
    * Deduplication looks at customer and model
    * If customer is different, it won’t drop one of the registrations
* Campaign name identifies email event?
    * Name is one of the keys that identifies unique event
    * Customer ID, Campaign Name, Deployment ID, Event Type ID defines a unique event
* Same customer can get different versions of same campaign email
* Different audiences can get same email campaign, version, subject
* Audiences:
    * Recent owners
    * People with phones
    * etc
* Version, audience, subject line will not always be populated
    * Only if there is a difference somewhere
    * All the same, then audience and subject line will be null
* Some fields will be nullable, some will not
    * Some fields can never be null (Campaign name, Customer name)
* Device model
    * Unique across all models, but not in data overall
* Income data
    * Will be a range, probably a string
* Email can and will have multiple links
* Customer number of registrations
    * Received from Brand X
    * They look at the number of devices that customers have registered
    * Can be 0
* Purchase date doesn’t include time, registration date might include time (will be consistent)
* Number of registrations from customer should be kept, just because we’re not sure what it really is
    * Some registrations might not be included in dataset
    * This field doesn’t matter all that much for this exercise
* Possible for one device to have multiple purchase dates, but the same customer cannot purchase the same device twice
* Customers can only have one account
    * If I made two accounts, I would be two separate “customers”
* Campaign IDs can be different campaign with the same name
* Batches are the same email, different people
* Device Reg: Can multiple devices be registered in the same registration?
    * No, they will all have separate registration ID








