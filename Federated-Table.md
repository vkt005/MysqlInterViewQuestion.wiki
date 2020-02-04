**Question 👍  What is Federated Table?**

A federated database system is a type of meta-database management system (DBMS), which transparently maps multiple autonomous database systems into a single federated database.

A Federated Table is a table which points to a table in another MySQL database instance (mostly on another server). It can be seen as a view to this remote database table. Other RDBMS have similar concepts for example database links. 
1. On Federate Table you can perform select Insert delete operations Which ultimately reflect in remote server.
2. Nothing stored in federated table locally.
3. Federated Storage Engine, we will be able to access data from tables of Remote databases rather than local databases. This Federated Engine concept is available from MYSQL 5.3.0 Onwards.

> Use Case : We have two database server Server1 (dbserver1.com) and Database Server2 (dbserver2.com) both database servers is having their own tables. Now I want sales table record which is on dbserver2.com to be available on dbserver1.com Note - only sales table. 

![event](./resources/Screenshot 2020-02-04 11.59.42.png)


STEP 1 -  First Check for Federated Storage Engine. By default Federated Storage Engine will not enabled on the mysql




