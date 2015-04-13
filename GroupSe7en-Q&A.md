# Questions for Customer
* Does Email ID serve any purpose that Customer ID would? It is not used elsewhere as a reference

It is slightly redundant, as typically the EmailID will be the same as a customerID.  However, it can be different than the customer ID assuming the customer registered under a different email or ID or if they have more than one email.


* What is the Customer Tier field used for?

The Customer Tier field is a way to classify groups of customers, and the tier they are in is based upon the number of registered devices.


* If the customer purchasing and registering are not the same, how is this handled?

The device only belongs and the database only knows who a device is registered to.  There is no information given about the purchase itself from the carrier, etc. it is entered by the customer so is subject to entry error/not necessarily accurate.


* Are devices able to be registered multiple times?

Yes, this is possible.  There is a process that attempts to de-duplicate if there is the same modelID and CustomerID and no SN.  No entries will be removed if the modelId/SN is the same but under a different CustomerID  Essentially, the same device can be registered to multiple customers without any removal or problems.

* Click to Open Rate and Click Rate have identical descriptions, can you distinguish between them?

Under the first report, Click to Open Rate should be

"Unique Emails Clicked/Unique Emails *OPENED*"


* How is the number of registered devices gotten and is there enforcement that they must all be in the database?

Provided by BrandX, unsure meaning currently.

* Are redundant/non-applicable fields intended to be kept?

Keep all fields that are non-reproducable with the remaining information.

* How specific is the Event Date? Day/Hours/Minutes/ms?

Event Date will be provided as a DATETIME