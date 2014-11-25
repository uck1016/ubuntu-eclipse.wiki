Easy questions:
1) What is MySQL cluster?
Answer: MySQL Cluster is a highly scalable, real-time, ACID-compliant transactional database, combining 99.999%
availability with the low TCO of open source. [ third paragraph in reference 3]
OR
MySQL Cluster is a technology that enables clustering of in-memory databases in a shared-nothing system. The shared-nothing architecture enables the system to work with very inexpensive hardware, and with a minimum of specific requirements for hardware or software [first paragraph in reference 1]
2) What do we mean by a in memory database system? 
Answer: A database which stores the entire table data in main memory and primarily relies on it, contrasting to the disk storage systems. [under Data Node section in reference 2]
3) Name the three different types of nodes implemented in My SQL cluster.
Answer: Management Node, SQL Node and Data Node. [Reference 2]

Ref:
http://dev.mysql.com/doc/refman/5.6/en/mysql-cluster-overview.html (c1)
http://dev.mysql.com/doc/refman/5.6/en/mysql-cluster-basics.html (e2 & e3)
http://www.mysql.com/why-mysql/white-papers/guide-to-scaling-web-databases-with-mysql-cluster/ (c3) 
http://messagepassing.blogspot.co.uk/2012/03/cap-theorem-and-mysql-cluster.html (c2)

Challenging Questions:
1) Give a pictorial representation of all the components in MySQL cluster showing the relationship between them.
Answer: [ pictorial representation in Reference 1]
2) With respect to CAP's theorem, which type of a system is MySQL cluster and explain why?
Answer: 
A single MySQL Cluster prioritizes data consistency over availability when network partitions occur.
A pair of asynchronously replicating MySQL Clusters prioritizes service availability over data consistency when network partitions occur and a brief comment about how it happens to be the case. So you can have it both ways with MySQL Cluster !! [explained under section "Back to MySQL Cluster - which does it provide?" in reference 4]
3) Describe the self-healing recovery mechanism in MySQL cluster?
MySQL Cluster detects any failures instantly and control is automatically failed over to other active
nodes in the cluster, without interrupting service to the clients.
• In the event of a failure, the MySQL Cluster nodes are able to self-heal by automatically restarting
and re-synchronizing with the rest of the cluster, all of which is completely transparent to the
application.
• The data within a data node is synchronously replicated to all nodes within the Node Group. If a
data node fails, then there is always at least one other data node storing the same information.
• In the event of a data node failure, the MySQL Server or application node can use any other data
node in the node group to execute transactions. The application simply retries the transaction and
the remaining data nodes will successfully satisfy the request.
[the mechanism is explained in page 13 of reference 3]
 
Ref:
https://blogs.oracle.com/MySQL/entry/nosql_memcached_api_for_mysql
http://scriptingmysql.wordpress.com/2014/05/01/use-mysql-to-store-nosql-and-sql-data-in-the-same-database-using-memcached-and-innodb/

http://www.slideshare.net/jdduncan/my-sql-tutorialoscon2012

