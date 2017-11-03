This demo must be done after the Demo1 has been set up. This demo shows the following capabilities of mySql managed service on Azure:
1) How the dynamic scaling of DB compute capacity works without any down time.
2) To show this demo, the mysql shell prompt on the azure shell must be active and perform the query as shown in the previous Demo.
3) While the shell is active run the following az cli command from another terminal where az cli is set up. It is assumed that the mysql DB setup in the previous demo with 100 compute units.

**az mysql server update -g <resource group name> -n <mysql DB servername> --compute-units 200**

it takes about 30 seconds for az cli to respond. When the result shows up, go back to cloud shell prompt and run the sql query again and notice that the time showed on the console but the query was successful. 

It is the same mechanism that is used to provide HA to mysql DB.
