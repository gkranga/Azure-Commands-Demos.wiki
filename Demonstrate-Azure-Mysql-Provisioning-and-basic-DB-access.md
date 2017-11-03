Following are the steps required to Demonstrate this capability:

1. Provision mySql Azure on Portal and note down the hostname and password.
2. Open the Cloud shell on the Azure portal and perform the following tasks:
````a) Connect to the DB using the command: mysql -h <hostname> -u <username> -p ````
an example command looks as: _mysql -h ossdaykl.mysql.database.azure.com -u ranga@ossdaykl -p _

    b) Enter the password at the prompt
    c) Run the following commands to create the sample DB, table and insert a record and query the DB

**Create Database ossdaykl;**


**Use ossdaykl;**


**Show tables;**

**Create table audience (**
**attendeeID INT UNSIGNED NOT NULL, **
**name char (10) NOT NULL,**
**place char(10) NOT NULL,**
**topic char(20) NOT NULL,**
**primary key (attendeeID)**
**);**

 **Show tables;**

**Describe audience;**

**Insert into audience values (100, 'Ranga', 'KL', 'ManagedDatabaes');**

**Select * from audience;**


This demonstrates how we can interact the the mysql DB with native shell which remains the same for workbench or any other mysql tools.
