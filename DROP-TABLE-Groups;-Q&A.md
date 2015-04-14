# DROP TABLE Groups; Q&A

## Specific Questions
* Account Reg: Can a given Customer ID have multiple Email IDs?
    * Yes
* Device Reg: Can one device be registered multiple times?
Yes
* Device Reg: What is meant by “Number of registrations”?
    * Is this the customers total registration of all time?
        * Should be the same across all registrations for a given customer
* Device Data: Are model numbers unique? Universe Tablet V1 (model is V1) and Planet Tablet V1 (model is V1)
    * device model is unique in data set 4
* General: If data like number of registrations is considered not trusted do you even model it or just throw it out?
    * want to keep the data because we don’t know if it is useful in the future. we need to be 100% sure
* Device Reg: Are serial numbers always unique across all device models?
    * N/A serial number can be null
* Device Reg: What is “Purchase Store Name/State/City” for ecommerce?
    * All are nullable fields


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








