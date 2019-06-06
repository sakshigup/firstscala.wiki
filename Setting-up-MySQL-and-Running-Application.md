**1.** Install MySQL on your system.


https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-16-04

**2.** Start your MySQL server. Provide the password you setup while installing.

* mysql -u root -p


**3.** Create the following databases:


* create database userdb;


* create database assetdb;


* create database bookingdb;

**4.** Create the required tables, follow the below steps:


* use userdb;

**a)** 
create table IF NOT EXISTS snapshot(

persistence_id VARCHAR(255) UNIQUE, 

sequence_number BIGINT(20) UNIQUE, 

created BIGINT(20) DEFAULT NULL, 

snapshot blob DEFAULT NULL, 

PRIMARY KEY(persistence_id, sequence_number));

**b)**
create table IF NOT EXISTS journal(

ordering BIGINT(20) UNIQUE AUTO_INCREMENT,

deleted BOOLEAN DEFAULT 0, 

persistence_id VARCHAR(255) DEFAULT NULL, 

sequence_number BIGINT(20) DEFAULT NULL, 

message blob DEFAULT NULL, 

tags VARCHAR(255) DEFAULT NULL, PRIMARY KEY(ordering));
<br>
<br>
* use assetdb;

**a)**
create table IF NOT EXISTS snapshot(

persistence_id VARCHAR(255) UNIQUE, 

sequence_number BIGINT(20) UNIQUE, 

created BIGINT(20) DEFAULT NULL, 

snapshot blob DEFAULT NULL, 

PRIMARY KEY(persistence_id, sequence_number));


**b)**
create table IF NOT EXISTS journal(

ordering BIGINT(20) UNIQUE AUTO_INCREMENT,

deleted BOOLEAN DEFAULT 0, 

persistence_id VARCHAR(255) DEFAULT NULL, 

sequence_number BIGINT(20) DEFAULT NULL, 

message blob DEFAULT NULL, 

tags VARCHAR(255) DEFAULT NULL, PRIMARY KEY(ordering));


<br>
<br>
* use bookingdb;

**a)**
create table IF NOT EXISTS snapshot(

persistence_id VARCHAR(255) UNIQUE, 

sequence_number BIGINT(20) UNIQUE, 

created BIGINT(20) DEFAULT NULL, 

snapshot blob DEFAULT NULL, 

PRIMARY KEY(persistence_id, sequence_number));


**b)**
create table IF NOT EXISTS journal(

ordering BIGINT(20) UNIQUE AUTO_INCREMENT,

deleted BOOLEAN DEFAULT 0, 

persistence_id VARCHAR(255) DEFAULT NULL, 

sequence_number BIGINT(20) DEFAULT NULL, 

message blob DEFAULT NULL, 

tags VARCHAR(255) DEFAULT NULL, PRIMARY KEY(ordering));
<br>






**5.** Run “sbt runAll” from RAP-Services.

