This is a PostgreSQL playground, where I am developing a Helm Chart to deploy a POstgreSQL cluster and its required dependencies.
Until now the Helm chart allows to deploy a CLuster using initdb , plus importing data from another Cluster active in the Kubernetes cluster.

In the example-values folder you can find various values for the Helm chart to deploy specific configurations.

- import-micro.yaml contains de values to deploy a new cluster with database named cars, and this database will be bootstraped importing database app from another cluster deployed in kubernetes defined in externalClusters.

- pgbasebackuo-values.yaml contains values to deploy a new cluster from pg_basebackup method. The user specified in the externalCLuster config must have the correct permissions.

Future Work:

- Add TLS auth for local user and externalCLusters
- Add helpers to Helm chart.
- Add replication cluster feature

----


##### Terminology

- **Instance**: PostgreSQL server
- **Primary**: instance that accept read and write operations
- **Replica**: instance replicating from a primary instance by reading WAL.  
- **Hot standby**: replica that accepts read only operations
- **WAL**: Write Ahead Logs, method for ensuring data integrity in database.



##### Architecture

Recommendations from the vendor:
- Deploy in multiple Availability Zones
- Reserve a set of nodes to deploy all your PostgreSQL servers
- Deploy on multi-cluster for Disaster Recovery


PostreSQL must be deployed as a statefulset, as it is a stateful workload. State must be replicated in multiple locations preferably in a continous way.
In the case of PostgreSQL this is done at the application level, thanks to WAL.
It support both asynchronous and synchronous replication.

![[Pasted image 20250808094006.png]]



Every release of the operator is compatible with the same API version.

API reference: https://cloudnative-pg.io/documentation/preview/cloudnative-pg.v1/

ImageCatalog and ClusterImageCatalog objects define images to create a Cluster.
The first is namespaced, while the second is not.

```
apiVersion: postgresql.cnpg.io/v1
kind: ImageCatalog
metadata:
	name: postgresql
	namespace: default
spec:
	images:
		- major: 15
		  image: ghcr.io/cloudnative-pg/postgresql:15.6
		- major: 16
		  image: ghcr.io/cloudnative-pg/postgresql:16.8
		- major: 17
		  image: ghcr.io/cloudnative-pg/postgresql:17.5
```

Then in the Cluster object we reference a major from the catalog:

```
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
	name: cluster-example
spec:
	instances: 3
	imageCatalogRef:
		apiGroup: postgresql.cnpg.io
		kind: ImageCatalog
		name: postgresql
		major: 16
	storage:
		size: 1Gi
```



##### Bootstrap

There are 2 ways to bootstrap a new cluster:
- from scratch (initb)
- from an existing PostreSQL cluster:  (pg_basebackup) or (physical base backup "recovery")

WIth **initdb** we can also import databases from outside kubernetes.
By default initdb is enabled.
**recovery** mode creates a PostgreSQL cluster by restoring from a base backuop of an existing cluster and if needed replaying all the available WAL files.
**pg_basebackup** creates a PostreSQL cluster by cloning an existing one of the same major version through the *streaming replication protocol* . This is usweful for migrating databases.

The last two can be used to spin up replica clusters.

**externalClusters** section can be configured to access one or more PostgreSQL clusters as sources. This is used for importing databases, cross-region replication and recovery from physical base backup.

externalClusters can be used to define pg_basebackup and recovery fields.
app
![[Pasted image 20250808115930.png]]

When providing a password for an externalCLuster, PostrgeSQL saves the password at /controller/external/NAME/pgpass .


> [!NOTE] Note
> PGDATA is mounted on /var/lib/postgresql/data

###### Bootstrap an empty cluster (initdb)

First it creates a PGDATA folder using initdb native command. That creates a user named app. Then sets the password for that user. Finally creates a database called app owned by the user app.

```
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
	name: cluster-example-initdb
spec:
	instances: 3
	bootstrap:
		initdb:
			database: app
			owner: app
			secret:
				name: app-secret
			storage:
				size: 1Gi
```

You can add some options and postinit queries with define directives in the manifest.

###### Bootstrap from another cluster

You can bootstrap a cluster from another one of the same major version. This can be done connection directly to the source cluster (pg_basebackup) or via an existing base backup.

The source cluster must be defined in externalClusters.
With pg_basebackup once the cloning operation is complete the operator takes full ownership of the cluster: overrides config parameters, resets superuser password, creates streaming_replica user...

Streaming replication can authenticate in the source instance using username/pass or TLS. The user must have correct permissions.

For example:

```
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
	name: target-db
spec:
	instances: 3
	imageName: ghcr.io/cloudnative-pg/postgresql:17.5
	
	bootstrap:
		pg_basebackup:
			source: source-db
			
	storage:
		size: 1Gi
		
	externalClusters:
	- name: source-db
	  connectionParameters:
		host: source-db.foo.com
		user: streaming_replica
	  password:
		name: source-db-replica-user
		key: password
```


> [!NOTE] Note
> Alldata writeen in the source database between the start and the end of the snapshot will be copied to the target database using a second connection.



##### Importing databases

The import opration is based on the concept of logical backups. Relies on pg_dump and pg_restore.

You have to create a new database with initb and pass as parameter the import.
There are 2 types of import:
- microservice
- monolith

In the microservices import roles are not imported and only one database can be specified.
For example:

```
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
	name: cluster-microservice
spec:
	instances: 3

	bootstrap:
		initdb:
			import:
				type: microservice
				databases:
					- angus
				source:
					externalCluster: cluster-pg96

	storage:
		size: 1Gi
		
	externalClusters:
	- name: cluster-pg96
	  connectionParameters:
		  host: pg96.local
		  user: postgres
		  dbname: postgres
	  password:
	    name: cluster-pg96-superuser
		key: password
```


> [!NOTE] Remember
> If no user/password is defined in the initdb section, it defaults to app and random password (secret is automatically created)

The database defined in initdb.database will be the one where the data will be imported.

In the monolyth approach you can specify a set of roles and databases to import from the source into the destination cluster.


> [!important] Title
> If WAL disk is full POstgreSQL will stop working. In this case expand PVC and increase size in the Cluster resource.


If a primary fails, but its PVC is healthy it tries to create a new pod and resynchronize to that PVC.
When a primary fails, the pod is removed from -r and -rw services.

A reasonable value for shared_buffer param (caching data), is 25% of rhe memory in the pod.

Rolling upgrades are started when:
- imageName is changed
- imageCatalog is updated
- a change in cionfiguration requires restart
- change on resources
- change on size of PVC
- after the Operator is updated

During the rolling upgrade service endpoints move so applications can ignore the endpoint which is being upgraded.

There are 2 types of updates:
- **unsupervised**: managed entirely by kubernetes. This strategy offers two methods for the primary: **restart** or **switchover**. The first one simply restarts the primery pod , while the second gives the primary role to another pod which has already been updated.
- **supervised**: when the rolling upgrade is suspended after all replicas are upgraded and manual intervention is required.

##### Replication

Replication within a cluster happens at the application layer.
Replication is performed at application level, not at storage level, with WAL. If instances are more than 1, streaming replicas are managed.
A user streaming_replica is created by the operator. Communication between replicas is encrypted TLS out of the box.

Synchronous replication is by default disabled, but when active there are 2 options:
- **quorum-based**: transaction commits are halted until WAL records are replicated to a minimum of standby replicas.
- **priority-based**: makes transaction commits wait until their WAL records are replicated to the requested number of synchronous standbys chosen based on their priorities.

##### Backup
Backup is made at physical level (filesystem). Backup infrastructure is made up of:
- WAL archives: transactional logs
- Physical base backups: the actual data

WAL archive is fundamental for continous backup: hot backups and PITR. 
Replica clusters also use WAL to synchronize.
With WAL RPO is less than 5 mins.

Object store backups require WAL and only accept hot backups. It uses Barman cloud plugin.
While snapshots are based onkubernetes CSI of the underlying storage.

##### WAL

Write-Ahead Log (WAL) archiving in CloudNativePG is the process of continuously shipping WAL files to a designated object store from the PostgreSQL primary. These archives are essential for enabling Point-In-Time Recovery (PITR) and are a foundational component for both object store and volume snapshot-based backup strategies.

##### Storage

You can store in different volumes the following:
- PGDATA
- WAL
- tablespaces


##### Certificates

To set up a cluster, we need:
- CA certificate
- Server TLS certificate signed by the CA
- Client CA certificate
-  Streaming replication client certificate generated by the client CA

Operator an be configured to use certificates created with cert-manager. In this case you have to create a secret containing the CA, and another secret containing the crt and key of the TLS server.


```
apiVersion: postgresql.cnpg.io/v1 
kind: Cluster 
metadata: 
	name: cluster-example 
spec: 
	instances: 3 
	certificates: 
		serverCASecret: my-postgresql-server-ca 
		serverTLSSecret: my-postgresql-server
		clientCASecret: my-postgres-client-cert 
		replicationTLSSecret: my-postgres-client-cert
	storage: 
		storageClass: standard 
		size: 1Gi
```


> [!NOTE] Note
> If you want that the operator reload the the cluster when a certificate is updated, use the label cnpg.io/reload in the secret.


The operator can also auto manage the certificates. It creates a self-signed CA and signs and renews all certificates. 
In this case, the Client CA is the same  as the Server CA.

##### Replica Clusters

Replica clusters are designed to replicate data from another PostgreSQL cluster.  You may want to have a replica cluster for:
- High availability and disaster recovery. *Distributed Topology*
- read-only replicas. *Standalone Replica Cluster*

In the replica cluster no changes in database, roles nor catalog are pemimtted, until the replica cluster is promoted to primary.


