Octopus is designed in a layered fashion. On the top it has API layer, and then comes with Connection Manager. Data is indexing by Connection Manager into Index Engine. 

#### API layer

> This layer is served mostly for data visualizations. It consists of defining [channels](https://github.com/vivowares/octopus/wiki/Basic-Concepts#channel), [dashboards](https://github.com/vivowares/octopus/wiki/Basic-Concepts#dashboard) and also [query handlers](#).

#### Connection Manager

> On the lower level, Connection Manager keeps track of all connected websocket connections. Reclaim the resource once device is disconnected. Handles message passing between M2M(machine to machine) or S2M (server to machine)

> Currently Octopus is a just single node application. [Clustering](https://github.com/vivowares/octopus/wiki/Road-Map) feature is under heavy development, and we are looking forward to releasing it in the first half of 2016.

#### Indexing Engine

> Octopus uses [Elasticsearch](https://www.elastic.co/products/elasticsearch) as indexing engine. We've heard of requests of using other NoSql databases such as [influxdb](https://influxdata.com/) or [mongodb](https://www.mongodb.org/). Supporting them will be discussed but Elasticsearch will be more than capable for most of the requirements.

