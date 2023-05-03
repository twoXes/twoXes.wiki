# Mongo Atlas

* Mongo was created in 2007 with the intent of being a PaaS. 
* MongoDB **stores** documents (objects) in a format called BSON, requiring a primary key (_id), often **queried** in JSON.
* Mongo works on the concept of collections and documents rather than tables, rows, and columns. 
  * Documents = key:value
* [Wired Tiger](https://www.mongodb.com/docs/manual/core/wiredtiger/) is the storage enginge.  
  * WiredTiger cache is the larger of 1/2 (RAM - 1GB) or 256MB
* When you ask MongoDB for data, it returns a pointer to the result set called a cursor, which we can do things to, such as counting or skipping ahead, before actually pulling down data.
* Cluster in MongoDB is either a: 
  * **Replica set** - the [replication](https://www.mongodb.com/basics/replication) of a group of MongoDB servers that hold copies of the same data
  * **Sharded Cluster** - aka horizontal scaling, where data is distributed across many servers.

Mongo Replication
---

Mongo Replication = keeping multiple copies of data on physically isolated servers.

With MongoDB, replication is achieved through a replica set. Writer operations are sent to the primary server (node), which applies the operations across secondary servers, replicating the data. 

If the primary server fails (through a crash or system failure), one of the secondary servers takes over and becomes the new primary node via election. If that server comes back online, it becomes a secondary once it fully recovers, aiding the new primary node.

Mongo use a [novel variation](https://www.usenix.org/conference/nsdi21/presentation/zhou#:~:text=MongoDB%20provides%20linearizability%20and%20tolerates,protocol%20that%20derives%20from%20Raft.) of the [raft protocol](https://thesecretlivesofdata.com/raft/) | [video](https://youtu.be/04ZI8HpFnCA)

![image](https://user-images.githubusercontent.com/64801585/232793548-c9467aa1-4a2d-4e67-a281-50b835d21ca2.png)

At most, one primary node must exist, and its role is to receive all write operations. All changes on the primary node’s data sets are recorded in a special capped collection called the [operation log (oplog)](https://docs.mongodb.com/manual/core/replica-set-oplog/).

The replication from the primary node’s oplog to the secondaries happens asynchronously, which allows the replica set to continue to function despite potential failure of one or more of its members. If the current primary node suddenly becomes unavailable, an election will take place to determine the new primary node. In the scenario of having two secondary nodes, one of the secondary nodes will become the primary node:

![image](https://user-images.githubusercontent.com/64801585/232793819-1275227f-0a6d-4c95-a1ab-10d510134ae3.png)


Mongo Sharding
---

A sharded cluster in MongoDB is a collection of datasets distributed across many shards (servers) in order to achieve horizontal scalability and better performance in read and write operations.

![image](https://user-images.githubusercontent.com/64801585/232794560-3bcfe01c-f10f-4fca-933c-63707fe34b69.png)


MongoDB Atlas supports three types of sharding policy, enabling administrators to accommodate diverse query patterns:

- **Range-based sharding**: Documents are partitioned across shards according to the shard key value. Documents with shard key values close to one another are likely to be co-located on the same shard. This approach is well suited for applications that need to optimize range-based queries.
- **Hash-based sharding**: Documents are uniformly distributed according to an MD5 hash of the shard key value. Documents with shard key values close to one another are unlikely to be co-located on the same shard. This approach guarantees a uniform distribution of writes across shards, provided that the shard key has high cardinality, making it optimal for write-intensive workloads.
- **Zones**: MongoDB Zones which allow precise control over where data is physically stored, accommodating a range of deployment scenarios. For example by geography, by hardware configuration, or by application.

[Atlas Preconfigured Security Features](https://www.mongodb.com/docs/atlas/setup-cluster-security/#preconfigured-security-features)
---

- Encryption in-transit - Atlas requires TLS/SSL to encrypt the connections to your databases.
- Encryption at-rest - By default, Atlas encrypts all data stored on your Atlas database deployments
- VPC - All Atlas projects with one or more M10+ dedicated clusters receive their own dedicated VPC. Atlas deploys all dedicated clusters inside this VPC.
- IP Access List - Atlas only allows client connections to the database deployment from entries in the project's IP access list. To connect, you must add an entry to the IP access list.

# Links

- Mongo [Code](https://github.com/mongodb/mongo) | [website](https://www.mongodb.com/)
- Mongo Atlas Kubernetes Operator [code](https://github.com/mongodb/mongodb-atlas-kubernetes) | [documentation](https://www.mongodb.com/docs/atlas/atlas-operator/)
- [Mongo Atlas Terraform Provider](https://github.com/mongodb/terraform-provider-mongodbatlas) 
- [MongoDB Atlas — Technical Overview & Benefits](https://medium.com/@nparsons08/mongodb-atlas-technical-overview-benefits-9e4cff27a75e)
- [MongoDB Limitations & Thresholds](https://www.mongodb.com/docs/manual/reference/limits/) 
- [Awesome Mongo](https://github.com/ramnes/awesome-mongodb) 
- [PyMongo](https://pymongo.readthedocs.io/en/stable/index.html)
- [MongoDB + FastApi](https://www.mongodb.com/developer/languages/python/python-quickstart-fastapi/)

# PostGres