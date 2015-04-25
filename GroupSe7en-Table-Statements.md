### Setup 

CREATE TABLE RegSources (  
&nbsp;&nbsp;&nbsp;&nbsp;Id INT PRIMARY KEY,  
&nbsp;&nbsp;&nbsp;&nbsp;Name VARCHAR(20)  
);

CREATE TABLE URLs (  
&nbsp;&nbsp;&nbsp;&nbsp;Id INT AUTO_INCREMENT PRIMARY KEY,  
&nbsp;&nbsp;&nbsp;&nbsp;URL VARCHAR(255),  
&nbsp;&nbsp;&nbsp;&nbsp;Link VARCHAR(25),  
&nbsp;&nbsp;&nbsp;&nbsp;UNIQUE (URL, Link)  
);

CREATE TABLE Devices (  
&nbsp;&nbsp;&nbsp;&nbsp;Model INT PRIMARY KEY,  
&nbsp;&nbsp;&nbsp;&nbsp;Name VARCHAR(50),  
&nbsp;&nbsp;&nbsp;&nbsp;Type VARCHAR(6),  
&nbsp;&nbsp;&nbsp;&nbsp;Carrier VARCHAR(20)  
);  

CREATE TABLE Customers (  
&nbsp;&nbsp;&nbsp;&nbsp;Id INT NOT NULL PRIMARY KEY,  
&nbsp;&nbsp;&nbsp;&nbsp;Zip INT,  
&nbsp;&nbsp;&nbsp;&nbsp;State CHAR(2),  
&nbsp;&nbsp;&nbsp;&nbsp;Gender CHAR(1),  
&nbsp;&nbsp;&nbsp;&nbsp;Income VARCHAR(25),  
&nbsp;&nbsp;&nbsp;&nbsp;Permission VARCHAR(6),  
&nbsp;&nbsp;&nbsp;&nbsp;Language VARCHAR(20),  
&nbsp;&nbsp;&nbsp;&nbsp;RegDate DATE,  
&nbsp;&nbsp;&nbsp;&nbsp;Tier VARCHAR(25),  
&nbsp;&nbsp;&nbsp;&nbsp;NumReg INT  
&nbsp;&nbsp;&nbsp;&nbsp;RegSrc INT
&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (RegSrc) REFERENCES RegSources(Id)
);

CREATE TABLE Emails (  
&nbsp;&nbsp;&nbsp;&nbsp;Id INT PRIMARY KEY,  
&nbsp;&nbsp;&nbsp;&nbsp;Customer INT,  
&nbsp;&nbsp;&nbsp;&nbsp;Domain VARCHAR(20),  
&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN KEY (Customer) REFERENCES Customers(Id)  
);  

CREATE TABLE Registrations (  
&nbsp;&nbsp;&nbsp;&nbsp;Id INT PRIMARY KEY,  
&nbsp;&nbsp;&nbsp;&nbsp;PurchaseDate DATE,  
&nbsp;&nbsp;&nbsp;&nbsp;PurchaseStore VARCHAR(50),  
&nbsp;&nbsp;&nbsp;&nbsp;PurchaseState CHAR(2),  
&nbsp;&nbsp;&nbsp;&nbsp;PurchaseCity VARCHAR(30),  
&nbsp;&nbsp;&nbsp;&nbsp;Ecomm BOOLEAN,  
&nbsp;&nbsp;&nbsp;&nbsp;Serial INT  
);

CREATE TABLE Campaigns (  
&nbsp;&nbsp;&nbsp;&nbsp;Id INT PRIMARY KEY AUTO_INCREMENT,  
&nbsp;&nbsp;&nbsp;&nbsp;Name VARCHAR(50) NOT NULL,  
&nbsp;&nbsp;&nbsp;&nbsp;Audience VARCHAR(25),  
);  

CREATE TABLE Messages (  
&nbsp;&nbsp;&nbsp;&nbsp;DeployId INT PRIMARY KEY,  
&nbsp;&nbsp;&nbsp;&nbsp;DeployDate DATETIME,  
&nbsp;&nbsp;&nbsp;&nbsp;Subject VARCHAR(50),  
&nbsp;&nbsp;&nbsp;&nbsp;Version VARCHAR(25)  
);

CREATE TABLE Events (  
&nbsp;&nbsp;&nbsp;&nbsp;Id INT AUTO_INCREMENT PRIMARY KEY,  
&nbsp;&nbsp;&nbsp;&nbsp;TypeId VARCHAR(20),  
&nbsp;&nbsp;&nbsp;&nbsp;TypeName VARCHAR(20)  
);

***

### Cleanup

DROP TABLE Events;  
DROP TABLE Messages;  
DROP TABLE Campaigns;  
DROP TABLE Registrations;  
DROP TABLE Emails;  
DROP TABLE Customers;  
DROP TABLE Devices;  
DROP TABLE URLs;  
DROP TABLE RegSources;  
