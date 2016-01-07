## Use Docker to deploy Octopus

### Prerequisites
* Having a running linux server, with suggested minimal configuration of 1 CPU + 1GB Mem.
* [Install Docker](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-getting-started). For more instructions about installing docker on other platform, please hit Docker's [official website](https://www.docker.com/)

### Running the container

```
docker run -d -p 8080:8080 -p 8081:8081 -e "ES_HEAP_SIZE=512m" -v /var/elasticsearch:/var/elasticsearch -v /var/octopus:/var/octopus vivowares/octopus
```

This will download the latest docker image and start both Elasticsearch and Octopus in the same container.
After 30 seconds or so, Octopus should be listening to your 8080 and 8081 port for services.

### Configurations

The docker image comes with all default configurations for both Octopus and Elasticsearch.
You can customize with your own configurations by mounting `/etc/octopus/` and `/etc/elasticsearch`. 
So if you have your own `octopus.yml` on your docker host at `/etc/octopus/octopus.yml`. You can do 

```
docker run -d -p 8080:8080 -p 8081:8081 -e "ES_HEAP_SIZE=512m" -v /var/elasticsearch:/var/elasticsearch -v /var/octopus:/var/octopus -v /etc/octopus:/etc/octopus vivowares/octopus
```

This will override the default configuration file for Octopus.
For more detailed information about `octopus.yml`, please check [Configurations](#Octopus Configurations).

And for more information about how to configurate Elasticsearch, please hit [here](https://www.elastic.co/guide/en/elasticsearch/reference/2.1/setup-configuration.html).

### Running micro services separately

It's often not suggested to run multiple micro services in side of one container. Docker image for running only Octopus will be coming soon.