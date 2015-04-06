GIS.lab cluster is managed by decentralized cluster management tool called [Serf](https://www.serfdom.io/intro/), which is based on gossip protocol. Serf is responsible for automatic joining and removing machines from GIS.lab cluster and OWS load balancer management. It is also used as interface for running cluster _tasks_ and _queries_.

## Roles, tasks and queries
Machines belonging in to GIS.lab cluster are divided in to three roles:
* __server__: GIS.lab server
* __client__: GIS.lab Desktop clients
* __worker__: GIS.lab Worker clients

All machines are capable of running different set of cluster _tasks_ and _queries_ depending on their _role_ membership.