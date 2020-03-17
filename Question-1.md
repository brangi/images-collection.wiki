# Question 1

**_A SQL database table has grown very large. It has over 100,000,000 entries. The table is written to and read_**
**_from with some frequency. The table may need to be “sharded” without impacting the use of the software. How_**
**_would you solve this problem? If there is a better solution, what would that be?_**

Given, l there is no much information on the table but assuming the table has no significant relationships and the schema on the table can be altered, the options to scale the table either by sharding or horizontal scale could be achievable.

## Sharding

First I would alter the X table to store a hash id. Second I will make sure the entries (rows) get updated with the generated hash id, this could be done with a script (bash, javascript, ruby) running periodically limiting a number or rows to update. As we know the table keeps growing, the script has to keep updating the rows for the time being to catch up with the missing hasId or create a trigger that generates the hash before insert. Either way before partitioning the data, the hash id has to exist on the entries, provided from a consistent hashing system.

Then in parallel, I would build an infrastructure of nodes where  I would dedicate couple of instances / databases, say 3-5  to serve as the hashing ring. I could use docker containers running Postgres or MySQL in different ports or RDS databases on amazon.
In the client side or rather the server logic which controls CRUD operations and connection to the DB is where 
most of the implementation has to happen where has ring has to map the different instances (port numbers) where the client has to connect.
Finally, with a maintenance time (probably a short down time) and of another script. Migrate the data from X table to the nodes of databases. 

## Horizontal Table Scale

This approach could work if the table X has a distinct attribute that could be easily categorized or in other words group entries by. For example if the user table has address with a zip code, then the entries could be store in replica tables (same schema) with different name for example: USERS_ARIZONA, USERS_TEXAS. 

Both these solutions involve the client knowing metadata of the shard or table. Both of them require testing time. Backups records if available would help a lot to perform the testing. Other option would be to totally replace the Database system to a native masterless or with replica set capabilities for example mongoDB or cassandra.
These database systems offer a more distributed system and scalability is horizontally by adding nodes to cluster without worrying about implementing hashing.