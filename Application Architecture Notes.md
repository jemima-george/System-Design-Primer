# Application Architecture & Data Flow
_Refer Application architecture in System Design Notes as well_

## Client-server architecture:
- one client to server connection - one http request to server and gets content from database
- server runs http request - gte, post, del etc - API
- API - reuests or menu of things to ask server to do
- save data on database to send back to frontend
- latency is how long to get response
- throughput is number of requests a server can handle
- when app is not able to manage traffic or there is an issue, it shows in latency and throughput values

### Useful system architecture tools 
- when no. of users grows, load balancers, caches, shardes, CDN are used to mange them
- when throughput is low, multiple users wait in queue for the response from server to return which makes the systems lag
- can scale up or scale out
- scale out uses multiple servers instead of one bugger machine and it uses load balance to direct traffic across the servers
- for database to not read every data to get result - use index
- cache which keeps answers separte and avoid repoetion of tasks    
- update cache when the value or reponse changes 
- cache is used to manage the huge amount of requests to read than write like a newspaper online - only few editors compared to millions who read
- load balancers balances requests across servers - manage traffic
- replicas or copices of database can also be used to keep a backup and manage database failure
- shards splits database across machines has primary and copied databases
- CDN - serves content from nearer locations to reduce time spent to return or travel - reduce latency
- to handle work that is too slow based on queue, best to use a message queue,workers and retries for failed work
- message queue to order what the machine should complete - put slow work for later
- workers take message out of queue to do slow part in the background
- splitting app into microservices to avoid all users using different servers at the same place
- microservices 
- rate limiter reduces rate in which requests go into the load balancer to the servers. this prevents a bot or code to create many simulateous request that crash or overload the server.

### Example architecture:
- http request comes into app from nearest CDN edge
- processes request in one of the servers and use database and returns output 
- request carries a unique key and passes through rate limiter and it is then picked by the load balancer
- load balancer chooses a healthy, stateless server 
- server checks key in shared store  and writes or updates the database - primary one first
updates old answer from cache 
- when task is done, message goes into queue and and response is returned to client
- monitored by dashboard

## Database integration:
- Relational database management system (RDBMS) is a database like SQL where a collection of data items is organized in tables.
- Reads and write data stored

Methods to scale databases:
1. Master-slave replication - 

Master serves reads and writes, replicating writes to one or more slaves, which serve only reads. Slaves can also replicate to additional slaves in a tree-like fashion. 
If master goes offline, the system can continue to operate in read-only mode until a slave is promoted to a master or a new master is kept.
Disadvantage: Additional logic is needed to promote a slave to a master, 

2. Master-master replication -

Both masters serve reads and writes and coordinate with each other on writes. If either master goes down, the system can continue to operate with both reads and writes. You need a load balancer or you'll need to make changes to your application logic to determine where to write. It increases write latency due to synchronization as databases is copied.
Disadvantage for replication: potential for loss of data if the master fails before any newly written data can be replicated. if more writes are replayed to the read replicas, the read replicas can get slowed down with replaying writes and not do many reads. more read slaves, the more you have to replicate, which leads to greater replication lag.

3. Federation -

Federation (or functional partitioning) splits up databases by function. For example, instead of a single database, you could have three databases: forums, users, and products for less read and write traffic to each database and therefore less replication lag. Smaller databases result in more data that can fit in memory.
Disadvantage:  not effective if your schema requires huge functions or tables, update your application logic to determine which database to read and write, adds more hardware and additional complexity

4. Sharding -

Sharding distributes data across different databases uch that each database can only manage a subset of the data. As the number of users increases, more shards are added to the cluster. It results in less read and write traffic, less replication, and more cache hits.  Index size is also reduced which generally improves performance with faster queries. If one shard goes down, the other shards are still operational, although you'll want to add some form of replication to avoid data loss, adds more hardware and additional complexity. Needs a loadbalancer to direct traffic or request into one of the databases. 

5. Denormalization -

Denormalization attempts to improve read performance at the expense of some write performance. Redundant copies of the data are written in multiple tables to avoid expensive joins. Some RDBMS such as PostgreSQL and Oracle support materialized views which handle the work of storing redundant information and keeping redundant copies consistent. techniques such as federation and sharding, managing joins across data centers further increases complexity. Denormalization might reduce the need for such complex joins.
Disadvantage: Data is duplicated, Constraints can help redundant copies of information stay in sync which increases complexity of the database design, heavy write load might perform worse than its normalized counterpart.

6. SQL tuning -

SQL tuning is a broad topic and it is important to benchmark and profile to simulate and uncover bottlenecks which needs tunning for better performance. Benchmark - Simulate high-load situations with tools such as ab. Profile - Enable tools such as the slow query log to help track performance issues.
examples:
- MySQL dumps to disk in contiguous blocks for fast access.
- Use CHAR instead of VARCHAR for fixed-length fields as CHAR effectively allows for fast, random access, whereas with VARCHAR, you must find the end of a string before moving onto the next one.
- Use TEXT for large blocks of text such as blog posts.
- Use INT for larger numbers up to 2^32 or 4 billion.
- Use DECIMAL for currency for floating point representation 
- Avoid storing large BLOBS, store the location of where to get the object instead.
- Set the NOT NULL constraint where applicable to improve search performance.
- USE INDICES - Columns that you are querying (SELECT, GROUP BY, ORDER BY, JOIN) could be faster with indices.
- Writes could also be slower since the index also needs to be updated. When loading large amounts of data, it might be faster to disable indices, load the data, then rebuild the indices.

Best practices:
- Avoid expensive joins - denormalize where performance demands it.
- Partition tables - break up a table by putting hot spots in a separate table to help keep it in memory.
- Tune the query cache - to avoid any performance issues.

SQL Databases: PostgreSQL, MySQL.

7. NoSQL

NoSQL is a collection of data items represented in a key-value store, document store, wide column store or a graph database. Data is denormalized and joins are generally done in the application code. 
NoSQL Databases: MongoDB, Cassandra.

key-value store:
- Abstraction: hash table
- generally allows for O(1) reads and writes and is often backed by memory or SSD
-  allow for storing of metadata with a value.
- high performance and are often used for simple data models or for rapidly-changing data like in-memory cache layer

Document store:
- key-value store with documents stored as values
- centered around documents (XML, JSON, binary, etc),
- provide APIs or a query language to query based on the internal structure of the document itself
- document stores like MongoDB and CouchDB also provide a SQL-like language to perform complex queries. DynamoDB supports both key-values and documents.

Wide column store:
- basic unit of data is a column (name/value pair)
- column can be grouped in column families (analogous to a SQL table). 
- high availability and high scalability
- often used for very large data sets.

Graph database:
- each node is a record and each arc is a relationship between two nodes.
- optimized to represent complex relationships with many foreign keys or many-to-many relationships.
- offer high performance for data models with complex relationships
- Many graphs can only be accessed with REST APIs.

Properties:
- Basically available - the system guarantees availability.
- Soft state - the state of the system may change over time, even without input.
- Eventual consistency - the system will become consistent over a period of time, given that the system doesn't receive input during that period.


## Basic design trade-offs:
Performance vs scalability:
- A service is scalable if it results in increased performance in a manner proportional to resources added
- performance problem, your system is slow for a single user.
- scalability problem, your system is fast for a single user but slow under heavy load.

Latency vs throughput:
- Latency is the time to perform some action or to produce some result.
- Throughput is the number of such actions or results per unit of time.
- aim for maximal throughput with acceptable latency

Availability vs consistency:
- AP - availability and partition tolerance
- Responses return the most readily available version of the data available on any node, which might not be the latest. 
- Writes might take some time to propagate when the partition is resolved.
- AP is a good choice if the business needs to allow for eventual consistency or when the system needs to continue working despite external errors.

## Basic architecture diagram for a full-stack application:

- Map the flow from user input to backend processing and database interaction.
- Identify where an AI service can be integrated into an application.

![alt text](system_architecture_diagram.png)

Design choices and their trade-offs:
1. Client side - frontend for the user experience 
2. Server side - backend to handles business logic, user authentication, and database interactions.
3. Databases - integral to full-stack applications, and the choice between SQL (Relational) and NoSQL (Non-relational) databases is critical
4. Define user requirements
5. Choose Full stack - MEAN, MERN, LAMP
6. API design
7. Secuirty - Input validation and sanitization, Implementing HTTPS, Regular security audits and vulnerability assessments
8. Testing and monitoring