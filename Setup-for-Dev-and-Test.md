### Prerequisites
* [Download and install Sqlite3](https://www.sqlite.org/download.html)
* [Download and install Elasticsearch 2.1](https://www.elastic.co/guide/en/elasticsearch/reference/2.1/_installation.html)
* [Install ES plugins](https://www.elastic.co/guide/en/elasticsearch/plugins/2.1/mapper-size.html)
* Install go1.5.1
   
   We suggest to use [gvm](https://github.com/moovweb/gvm) to manage the golang versions and your GOPATH.
   
   There is a known issue during installing go1.5.1 with GOROOT setting. Following is the solution. Please refer to [this issue](https://github.com/moovweb/gvm/issues/155) for more details.
```bash
    gvm install go1.4
    gvm use go1.4
    export GOROOT_BOOTSTRAP=$GOROOT
    gvm install go1.5.1
    gvm use go1.5.1 --default
    gvm uninstall go1.4
```
   
### Download the project repo

Clone the repository to your src tree of your $GOPATH

```bash
  mkdir -p $GOPATH/src/github.com/vivowares
  cd $GOPATH/src/github.com/vivowares
  git clone https://github.com/vivowares/eywa.git
```

### Build the project

```bash
  go build -a
```

### Set EYWA_HOME environment variable

```bash
  export EYWA_HOME=$GOPATH/src/github.com/vivowares/eywa
```

**Note that `EYWA_HOME` should be absolute path. And you may want to add this environment variable to your bash profile.**

### Run migration for sqlite db

```bash
  ./eywa migrate && ./eywa setup_es
```

If you don't have a config file present in `/etc/eywa`, by default, Eywa creates db file under at `$EYWA_HOME/db/eywa_development.db` for development mode and `$EYWA_HOME/db/eywa_test.db` for test mode. 

You can change the default db location in `configs/eywa_development.yml` and `configs/eywa_test.yml`. We will refer to these two files as **configuration files** from going onwards.


### Start Octopus

Now that you have most of dependencies ready, you can start Eywa by doing:

```bash
  ./eywa serve &
```

Now Eywa should be listening to your port 8080 for http requests and 8081 for websocket. **Hoo-Yah!**


### Run the tests

There are two parts of the tests, unit tests and api tests.
You can use the normal way to start unit tests:

```bash
  go test -v ./...
```

Running the integration test requires to run the Eywa server first. So we recommend to run all the test via the `auto_test.sh` script. 

For example:

```bash
  ./auto_test.sh -v -n 4
```
>Run all the unit tests for 4 times in verbose mode. All log outputs will be generated into auto_test.log, and will be overridden next time you run the tests.

```bash
  ./auto_test.sh -vi -n 4
```
>Run both unit tests and integration tests for 4 times in verbose mode.

There are a bunch of tests for testing race conditions. If you are interested in running the tests util it fails, you can do:

```bash
  ./auto_test.sh -vif -n 1000
```
>It will run the tests for no more than 1000 times or util it fails. Or if you are more aggressive to run it endlessly util something fails. Do:

```bash
  ./auto_test.sh -vif -n 0
```

You can read `./auto_test.sh -h` for more details.