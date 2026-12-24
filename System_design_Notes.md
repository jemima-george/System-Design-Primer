# Introduction to System Design 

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
- load balancers balances requests across servers - manage traffic
- replicas or copices of database can also be used to keep a backup and manage database failure
- shards splits database across machines has primary and copied databases
- CDN - serves content from nearer locations to reduce time spent to return or travel 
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

## Scalability:

### Deploy Applications:
- Deploy applications to the internet by scaling on servers
- Can use hosting companies that provide servers to deploy but these companies have access to your application
- Amazon web services provide amazon EC2 instances - elastic compute cloud which allows you to service and spawn your own virtual machines. It also can automatically scale up or down based on performance. If the performes or traffic to the application is suddenly high, we can automatically have more instances available. If performance is low, we can terminate some machines.

### Vertical Scaling:
- Common method to handle more users or traffic 
- If running low on ram or cpu or disk space, use better or higher ram or disk space
- Use More higher resources
- Problem: can update only one machine and much higher costs 

### Horizontal Scaling:
- Architect system to use multiple cheaper hardwares instead
- Use multiple servers 
- If we get multiple inbound http requests / trafiic, we want to distribute them to the various web servers
- Use load balancer to distribute the different clients trying to access the server 

### Load Balancing:
- distribute traffic across various backenend servers
- instead of returning ip address of any of the servers
- When user enters a domain.com, return ip address of the load balancer and let the load balancer direct how to route 
- Load balancer has a public ip address and the backend servers do not need public ip addresses and can have private ones
- DNS server translates host names into ip addresses and vice versa
- ennumerate ip address and the load balancer will return different ip addresses after each request

### Domain Name System(DNS):
- DNS represents a domain eg: www.google.com to connect to an IP address
- provides information about which DNS server to contact when doing a lookup
- Services such as CloudFlare and Route 53 provide managed DNS services
- useful to route traffic coming to a web server using methods like weighted rounf robin, latency based and geolocation based
- can cause  slight delay but information can be cached to reduce that

## Content delivery network(CDN)
- HOW content is globally distributed network of proxy servers, serving content from locations closer to the user
- main content in one server is copied into multiple other proxy servers in other regions and when user requests for the contect, it is served from closest server with that content
- CDNs such as Amazon's CloudFront support dynamic content
- Push and Pull CDN
- Push CDNs receive new content by providing content, uploading directly to the CDN and rewriting URLs to point to the CDN. Content is uploaded only when it is new or changed, minimizing traffic, but maximizing storage.
- Pull CDNs grab new content from your server when the first user requests the content. They minimize storage space on the CDN, but can create redundant traffic if files expire and are pulled before they have actually changed. Traffic is spread out more evenly with only recently-requested content remaining on the CDN.
- CDN costs could be significant depending on traffic




### Session Handling Issue:
- Factor out various types of sessions states
- File server or a hard drive that is connected to all the servers so that the hard drive stores any session data
- Can write sessions into a database like mySQL

### RAID:
- RAID - Redundant array of independent disks
- Can come in diff forms
- Assume to have multiple har drives and stripe data across the disks
- can have 2 drives that store same data - useful if one drive dies and can retrieve data from other drive



