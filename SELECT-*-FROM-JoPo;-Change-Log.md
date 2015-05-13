**Change Log**

**Version 1.1** (Lab2 -- April 13, 2015)
* Created entity sets based on initial interpretation of the data schema
* Determined relationship sets and their participation and multiplicity constraints

**Version 1.2** (April 20, 2015)
* Split larger entities into more, smaller entities
* Updated entity sets to reflect more complex relationships (initial diagram was too basic)

**Version 2.0** (Lab3 -- April 24, 2015)
* Determined Functional Dependencies for each dataset
* Revised Entity Sets to be based on Functional Dependencies
* Updated E-R Diagram to include aggregation for when an event occurs in relation to emails sent out for a campaign
* Made Events a weak entity set because it determines EventType and the aggregation relationship between Campaign and CustomerEmail

**Version 3.0** (Lab5 -- May 13,2015)
 * Added DB-setup.sql
 * Split up SerialNumber and PurchaseDate
 * DeploymentId and DeploymentDate are primary keys rather than just DeploymentId

