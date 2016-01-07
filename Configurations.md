## Configurations

Octopus reads configurations from one please, octopus.yml. This page will tell you how to tune each of the configurations.

### The default octopus.yml

```
service:
  host: localhost
  http_port: 8080
  ws_port: 8081
  pid_file: /var/octopus/octopus.pid
connections:
  registry: memory
  nshards: 4
  init_shard_size: 128
  request_queue_size: 8
  expiry: &expiry 300s
  timeouts:
    write: 2s
    read: *expiry
    request: 2s
    response: 8s
  buffer_sizes:
    read: 1024
    write: 1024
indices:
  host: localhost
  port: 9200
  number_of_shards: 8
  number_of_replicas: 0
  ttl_enabled: true
  ttl: '336h'
database:
  db_type: sqlite3
  db_file: /var/octopus/octopus.db
```

## Details

| name        | description  |
| :------------- |:-------------|
|service.host| Host name of octopus that will be bind to.|
|service.http_port| HTTP port of octopus that will be listening to.|
|service.ws_port| Websocket port of octopus that will be listening to.|
|service.pid_file| File that records the current running octopus' pid. (Not recommended to change)|
|connections.registry| Registry which stores the information about the connection. So far we only support in-memory registry. Redis, Dynamo, or Other key-value stores will be supported soon.|
|connections.nshards| Number of shards that tracks websocket connections. Tune this with respect to number of your cores. Suggest values is from 2 x nprocs to 3 x nprocs.|
|connections.init_shard_size| Initial size of each shard. Increase this if you have more than 10k devices to get connected at the time of starting Octopus.|
|connections.request_queue_size| Each websocket connections can queue up some requests. Increase this size if you have bursts of requests going into one single connection and that connection won't be able to consume quickly. Any request that gets backlogged beyond this size, will be dropped and returned as failure.|
|connections.expiry| Websocket clients need to regularly Ping octopus in order to keep the connection alive. Tune this parameter if your client is Pinged less often than per 5 min.|
|connections.timeouts.write| If the request to the client takes more than this value, connection will be considered dead.|
|connections.timeouts.read| Alias to `connections.expiry`.|
|connections.timeouts.request| If the requests are not sent successfully within this value, request will be considered failure. The cause can either be connection slowness of too many requests are queued up. Connection won't be considered dead as oppose to `connections.timeouts.write`.|
|connections.timeouts.response|For some requests that require clients' response, the requester wait for this amount of time. Increase it if you know you local network is slow.|
|connections.buffer_sizes.read| The buffer size for reading from the client.|
|connections.buffer_sizes.write| The buffer size for writing to the client.|
|indices.host|The Elasticsearch host. (More indexing engine will be supported soon, such as Influxdb.)|
|indices.port|The Elasticsearch port.|
|indices.number_of_shards|The number of shards of time series data. The default value may gave you enough performance already.|
|indices.number_of_replicas| The number of replicas of time series data. If you are running with micro services separately and you need data redundancy, increase this value. But indexing latency will be introduced.|
|indices.ttl_enabled| Enable the data retention.|
|indices.ttl| The time series data retention period.|
|database.db_type| The type of database, default: sqlite3.  MySql or Postgres will be supported soon.|
|database.db_file| The database file for sqlite3. |