# Green Team: Q&A
* **Is the Campaign Name of an Email Campaign unique?**  
Yes, Campaign Name is the highest level of a Campaign hierarchy
* What is an Email Event Version?
* **How is the field Income Level represented?  
Is it by brackets or a raw number?** Range (string), but we can format it however we want after we parse it
* **Is a Device Model unique?** Yes (within the Device Data set)
* **Is the Device Model a string or a number?** String
* **Are there multiple Links in each email?** Yes
* How is the Number of Registrations determined? Is it the total or current number of devices?
* **Do the Purchase Date and Registration Date also include the time?**  
Purchase Date and Registration Date DO NOT include time (self-reported by customers or unimportant to know)  
Event Date and Deployment Date DO include time since time of day is useful information
* **How is the Audience represented?**  
Description (string), e.g. "People who have tablets"