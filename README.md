This is a PostgreSQL playground, where I am developing a Helm Chart to deploy a POstgreSQL cluster and its required dependencies.
Until now the Helm chart allows to deploy a CLuster using initdb , plus importing data from another Cluster active in the Kubernetes cluster.

In the example-values folder you can find various values for the Helm chart to deploy specific configurations.

- import-micro.yaml contains de values to deploy a new cluster with database named cars, and this database will be bootstraped importing database app from another cluster deployed in kubernetes defined in externalClusters.

- pgbasebackuo-values.yaml contains values to deploy a new cluster from pg_basebackup method. The user specified in the externalCLuster config must have the correct permissions.

Future Work:

- Add TLS auth for local user and externalCLusters
- Add helpers to Helm chart.
- Add schema to Chart
- Add replication cluster feature

----
