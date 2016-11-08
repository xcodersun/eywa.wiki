**If you are thinking about launching Eywa in production, please check our [FAQ](https://github.com/vivowares/eywa/wiki/FAQ-&-What-you-need-to-know-before-launching-Eywa-in-production) section to get some ideas about recommended configurations.**

Eywa currently uses [sqlite3](https://www.sqlite.org/) as database store, while all the indices are stored in [Elasticsearch](https://www.elastic.co/products/elasticsearch). So to install Eywa, you can either [Run with Docker](https://github.com/vivowares/eywa/wiki/Get-Started#run-with-docker), which bundles everything in one image ready to use, or [Install different components separately](https://github.com/vivowares/eywa/wiki/Get-Started#install-different-components-separately).

Prerequisites
-------------

* Having a running linux server, with suggested minimal configuration of 1 CPU + 1GB Mem.

Run with Docker
---------------

* Install Docker

This [tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-getting-started) provides detailed instructions on how to install docker on ubuntu. For more instructions about other platforms, please hit Docker's [official website](https://www.docker.com/)

The easiest way to install docker is through the command below provided by [DaoCloud.io](https://www.daocloud.io/):

```bash
  curl -sSL https://get.daocloud.io/docker | sh
```

* Running the container, with default minimal setup

```bash
  docker run -t -d -p 8080:8080 -p 8081:8081 -e "ES_HEAP_SIZE=512m" -v /var/elasticsearch:/var/elasticsearch -v /var/eywa:/var/eywa vivowares/eywa:latest
```

This will download our latest docker image and start both Elasticsearch and Eywa in the same container. Elasticsearch will be using minimal configuration of 512mb memory, and Eywa will be using default setup too.
After a couple of seconds or so, Eywa should be listening to both 8080 and 8081 ports.

One thing to note about is these two directories: `/var/elasticsearch` and `/var/eywa`. The first one stores all your indices and the second one stores all your logs, metadata including [channels](https://github.com/vivowares/eywa/wiki/Basic-Concepts#channel), etc. So next time when you restart the docker or, upgrade Eywa with newer version, remember to map the same directory by `-v /var/eywa:/var/eywa` and `-v /var/elasticsearch:/var/elasticsearch` so that all your old data will be retained. 

Eywa by default looks at `/etc/eywa/eywa.yml` for configurations, if you want to provide your own configs you should also do `-v /your/config/dir:/etc/eywa`. For more details about how to configure Eywa, please check out the [Configuration](https://github.com/vivowares/eywa/wiki/Configuration-Details) section.

Once the docker container starts, You can check if eywa is alive by:

```bash
  curl localhost:8080/greeting
```

Which should return something like:

```json
  {"greeting":"I See You..."}
```

Woo-ho, that was easy, Eywa now is ready to serve!

Install different components separately
---------------------------------------

If you want to run each component of Eywa separately, you can follow this instruction to install them one by one.

* [Install Sqlite3](https://www.sqlite.org/download.html) 

    *For Ubuntu, just do `sudo apt-get update && sudo apt-get install sqlite3 libsqlite3-dev -y`.*
* [Install Java](https://www.digitalocean.com/community/tutorials/how-to-install-java-on-ubuntu-with-apt-get)
    
    *For Ubuntu, you can do:*

```bash
  sudo apt-get install python-software-properties -y
  sudo add-apt-repository ppa:webupd8team/java
  sudo apt-get update
  sudo apt-get install oracle-java8-installer
```
* [Install Elasticsearch 2.1](https://www.elastic.co/guide/en/elasticsearch/reference/2.1/_installation.html)

```bash
  wget https://download.elastic.co/elasticsearch/elasticsearch/elasticsearch-2.1.1.deb
  sudo dpkg -i elasticsearch-2.1.1.deb
```
* [Install mapper-size plugin](https://www.elastic.co/guide/en/elasticsearch/plugins/2.1/mapper-size.html)

```bash
  sudo /usr/share/elasticsearch/bin/plugin install mapper-size
```

For information about how to config Elasticsearch, you should be able to find their [official documentation](https://www.elastic.co/guide/en/elasticsearch/reference/2.1/setup-configuration.html) pretty helpful.

And then restart your elasticsearch:

```bash
  sudo service elasticsearch restart
```

* Install go1.5.1

We suggest to use [gvm](https://github.com/moovweb/gvm) to manage golang versions and your $GOPATH. While there is a known issue during installing go1.5.1 with $GOROOT setting, following this solution can help get you through. Please refer to [this issue](https://github.com/moovweb/gvm/issues/155) for more details.

```bash
  gvm install go1.4
  gvm use go1.4
  export GOROOT_BOOTSTRAP=$GOROOT
  gvm install go1.5.1
  gvm use go1.5.1 --default
  gvm uninstall go1.4
```

There is known issue with compiling Go on [macOS Sierra](https://github.com/golang/go/issues/17182) and go1.7.1 is the only one that starts working on macOS Sierra. So please following the solution to install Go.

```bash
  gvm install go1.7.1
  gvm use go1.7.1
  export GOROOT_BOOTSTRAP=$GOROOT
  gvm install go1.7.3
  gvm use go1.7.3 --default
  gvm uninstall go1.7.1
```

* Install Eywa

```bash
  go get github.com/vivowares/eywa
  go install github.com/vivowares/eywa
```

Now you have eywa installed. However, to start the service, you have to provide a configuration file at default location, `/etc/eywa/eywa.yml`.  

Detailed configurations can be found in section [Configuration Details](https://github.com/vivowares/eywa/wiki/Configuration-Details). And there is an [example file](https://github.com/vivowares/eywa/blob/master/configs/eywa.example.yml) which should be able to get you started. Simply copy it form there for now. **Make sure you have the right permissions on all the paths mentioned in that file, and you are connecting Eywa to the right Elasticsearch endpoint**.

Finally, after entering this command, you will be good to go:

```bash
  export EYWA_HOME=$(dirname $(which eywa)); eywa migrate && eywa setup_es && eywa serve &
```

Now Eywa should be serving at port 8080 and 8081. Hoo~





