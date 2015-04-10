# Green Team: Q&A
1. **Is the Campaign Name of an Email Campaign unique?**  
Yes, Campaign Name is the highest level of a Campaign hierarchy
1. **What is an Email Event Version?**  
Description (string) of different emails that are part of the same Email Campaign. For example, it can differentiate emails sent on different days in a period of time or A/B testing.
1. **How is the field Income Level represented? Is it by brackets or a raw number?**  
Range (string), but we can format it however we want after we parse it
1. **Is a Device Model unique?**  
Yes (within the Device Data set)
1. **Is the Device Model a string or a number?**  
String
1. **Are there multiple Links in each email?**  
Yes
1. **How is the Number of Registrations determined? Is it the total or current number of devices?**  
Number of Registrations is the total number of devices registered by a customer. It is possible for this number to be 0 if a customer registers an account with a device. The number should be the same across all records for a customer in the Device Registration Data set. The logic behind the count is not important.
1. **Do the Purchase Date and Registration Date also include the time?**  
Purchase Date and Registration Date DO NOT include time (self-reported by customers or unimportant to know)  
Event Date and Deployment Date DO include time since time of day is useful information
1. **How is the Audience represented?**  
Description (string), e.g. "People who have tablets"