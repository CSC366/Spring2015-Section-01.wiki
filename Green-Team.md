# Green Team

Aaron Pramana, Eric Tran, Josephine Suen, Scott Lam, Tim Mendez

## Documents
* [Final Project](https://github.com/CSC366/Spring2015-Section-01/blob/master/GreenTeam/FinalDesignReport-GreenTeam.pdf)
* [lab6-GreenTeam.pdf](https://github.com/CSC366/Spring2015-Section-01/blob/master/GreenTeam/lab6-GreenTeam.pdf) - [Data Warehouse](https://github.com/timendez/MarketingDatabase/)
* [lab5-GreenTeam.pdf](https://github.com/CSC366/Spring2015-Section-01/blob/master/GreenTeam/lab5-GreenTeam.pdf)
* [DB-setup.sql](https://github.com/CSC366/Spring2015-Section-01/blob/master/GreenTeam/DB-setup.sql)
* [DB-cleanup.sql](https://github.com/CSC366/Spring2015-Section-01/blob/master/GreenTeam/DB-cleanup.sql)

## [Q&A](https://github.com/CSC366/Spring2015-Section-01/wiki/Green-Team:-Q&A)

## Functional Dependencies

**Account Registration**
* (Customer ID) → (Registration Source ID, Registration Source Name, ZIP, State, Gender, Income Level, Permission, Language, Registration Date, Customer Tier)
* (Email ID) → (Customer ID, Email Domain)
* (Registration Source ID) → (Registration Source Name)

**Registration**
* (Registration ID) → (Customer ID, Registration Source ID, Registration Source Name, Device Model, Serial Number, Purchase Date, Purchase Store Name, Purchase State, Purchase City, Ecomm Flag, Registration Date)
* (Customer ID) → (Number of Registrations)
* (Registration Source ID) → (Registration Source Name)
* (Serial Number) → (Device Model)

**Event**
* (Event Type ID) → (Event Type Name)

**Device Data**
* (Device Model) → (Device Name, Device Type, Carrier)
