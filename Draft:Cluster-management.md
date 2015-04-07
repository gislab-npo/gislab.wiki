GIS.lab cluster is managed by decentralized cluster management tool called [Serf](https://www.serfdom.io/intro/), which is based on gossip protocol. Serf is responsible for automatic joining and removing machines to and from GIS.lab cluster and OWS load balancer management. It is also used as interface for running cluster _events_ and _queries_.

## Roles, events and queries
Machines belonging in to GIS.lab cluster are divided in to three roles:
* __server__: GIS.lab server
* __client__: GIS.lab Desktop clients
* __worker__: GIS.lab Worker clients

All machines are capable of running different set of cluster [events](https://www.serfdom.io/docs/commands/event.html) and [queries](https://www.serfdom.io/docs/commands/query.html) depending on their _role_ membership. Events and queries can be send from any machine which is a member of GIS.lab cluster using serf client (serf binary), or programmatically using [RPC mechanism](https://www.serfdom.io/docs/agent/rpc.html). All machines in cluster will receive all events and queries and will decide to respond or not depending on existence of [handler](https://www.serfdom.io/docs/agent/event-handlers.html) responsible for particular event or query.

The main difference between _event_ and _query_ is that while query is designed to send some query and receive response, the purpose of event is just to announce that something has happen or should happen forget without receiving any response. Responses from query can be received in two formats: text or JSON.

# Public events and queries
Here is a list of publicly available events and queries designed for ordinary usage. This list doesn't contain system events and queries which are used for internal GIS.lab cluster management.

Get list of cluster members, theirs roles membership and list of supported events and queries
```
$ sudo serf members
```

Reboot/shutdown all client and worker machines
```
$ sudo serf event reboot
$ sudo serf event shutdown
```

Reboot/shutdown particular client or worker machine
```
$ sudo serf event reboot "<IP address>"
$ sudo serf event shutdown "<IP address>"
```

Get information about actively running desktop client sessions in cluster
```
$ sudo serf query client-session-active
```

Perform shell command on all desktop client and worker machines (command is executet with superuser permissions)
```
$ sudo serf query command "<COMMAND>"
```

Run script published in '~/Project' directory on all desktop client and worker machines (command is executer with user permissions)
```
$ sudo serf query script "<USERNAME>/<SCRIPT-PATH>"
```