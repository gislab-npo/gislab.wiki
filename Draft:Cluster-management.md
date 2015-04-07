GIS.lab cluster is managed by decentralized cluster management tool called [Serf](https://www.serfdom.io/intro/), which is based on gossip protocol. Serf is responsible for automatic joining and removing machines to and from GIS.lab cluster and OWS load balancer management. It is also used as interface for running cluster _events_ and _queries_.

## Roles, events and queries
Machines belonging in to GIS.lab cluster are divided in to three roles:
* __server__: GIS.lab server
* __client__: GIS.lab Desktop clients
* __worker__: GIS.lab Worker clients

All machines are capable of running different set of cluster [events](https://www.serfdom.io/docs/commands/event.html) and [queries](https://www.serfdom.io/docs/commands/query.html) depending on their _role_ membership. Events and queries can be send from any machine which is a member of GIS.lab cluster using serf client (serf binary), or programmatically using [RPC mechanism](https://www.serfdom.io/docs/agent/rpc.html). All machines in cluster will receive all events and queries and will decide to respond or not depending on existence of [handler](https://www.serfdom.io/docs/agent/event-handlers.html) responsible for particular event or query.

The main difference between _event_ and _query_ is that while query is designed to send some query and receive response, the purpose of event is just to announce that something has happen or should happen without receiving any response.

Responses from query can be received in two formats: text or JSON and are limited to 1024 bytes. Make sure, that you limit verbosity of your commands when using _command_ or _script_ queries, for example by redirecting all command output to /dev/null and printing only overall command status when command is finished.

## Public events and queries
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

Perform shell command on all desktop client and worker machines (command is executed with superuser permissions)
```
$ sudo serf query command "<COMMAND>"
```

Run script published in '~/Project' directory on all desktop client and worker machines (command is executer with user permissions)
```
$ sudo serf query script "<USERNAME>/<SCRIPT-PATH>"
```

### Example queries
Get uptime of all client and worker machines
```
$ sudo serf query command uptime

Query 'command' dispatched
Response from 'w10':  15:52:58 up  4:22,  0 users,  load average: 0.01, 0.03, 0.05
Response from 'c50':  15:52:58 up  4:17,  1 user,  load average: 0.03, 0.07, 0.13
Total Responses: 2
```

Perform performance test of parallel write to network share
```
$ sudo serf query -timeout=60s command 'dd if=/dev/zero of=/mnt/barrel/file-$(hostname).io bs=1M count=1000'

Query 'command' dispatched
Ack from 'server.gis.lab'
Ack from 'w10'
Ack from 'c50'
Response from 'w10': 1000+0 records in
1000+0 records out
1048576000 bytes (1.0 GB) copied, 14.7506 s, 71.1 MB/s
Response from 'c50': 1000+0 records in
1000+0 records out
1048576000 bytes (1.0 GB) copied, 15.6153 s, 67.2 MB/s
Total Acks: 3
Total Responses: 2
```

Perform performance test of parallel read from network share
```
$ sudo serf query -timeout=60s command 'dd if=/mnt/barrel/disk-$(hostname).io of=/dev/zero bs=1M count=1000

Query 'command' dispatched
Ack from 'server.gis.lab'
Ack from 'w10'
Ack from 'c50'
Response from 'w10': 1000+0 records in
1000+0 records out
1048576000 bytes (1.0 GB) copied, 10.4422 s, 100 MB/s
Response from 'c50': 1000+0 records in
1000+0 records out
1048576000 bytes (1.0 GB) copied, 13.9329 s, 75.3 MB/s
```

Install Emacs to all client and worker machines
```
$ sudo serf query -timeout=60s command 'DEBIAN_FRONTEND=noninteractive apt-get install -yq emacs23-nox > /dev/null && echo DONE'
```

Verify that Emacs is installed
```
$ sudo serf query -timeout=60s command 'dpkg -l | grep emacs23-nox'
```