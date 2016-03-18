Change Username and Password
----------------------------

When you are planning to use Eywa for production use. You will have to change the username and password for sure.
It's always recommended to change that in your config file before starting your server. 

Try override these settings in your file:

```yaml
  security:
    dashboard:
      username: root
      password: waterISwide
```

Please refer to [Configuration Details](https://github.com/vivowares/eywa/wiki/Configuration-Details) for more details.

Change AES Credentials
----------------------------

AES credentials are the secrets keys helps encrypt and decrypt your auth tokens. Same as username and password, you will also want to change them before launching your service. They can be any 16bytes strings.

```yaml
  security:
    aes:
      key: abcedfg123456789
      iv: zzzxxxmmmddd78
```


Use SSL
-------
To protect your data and if you are not running everything behind your firewall. *You will always want to use SSL.* To do so, you need to have your own SSL certificate. You can either buy the certificate from agents or create your own.

To create your own certificate, you can follow [this instruction](https://support.rackspace.com/how-to/generate-a-csr-with-openssl/).

Once you have your certificate ready, simply put them on your server and mention both of your `cert` file and `key` file in your config.

```yaml
  security:
    ssl:
      cert_file:  <path/to/cert/file>
      key_file:   <path/to/key/file>
```

Data Retention
--------------

With default configuration, data is stored permanently. However, as your devices are sending data on a daily base, Eywa won't be able to hold all the data, unless, you are running Eywa with infinite storage. So, to tell Eywa how long data should be kept, you just need to modify the [configuration](https://github.com/vivowares/eywa/wiki/Configuration-Details#configuration-file) file with `indices.ttl_enabled` set to `true`, and provide a ttl value with `indices.ttl`. 

```yaml
indices:
  ttl_enabled: true
  ttl: 14d
```

The above example sets the `ttl` to be 2 weeks. 

**Note that ttl of an indexed data won't be changed. That means if you have data that was not set with ttl they will never expire, even if you have just changed the ttl. We will provide an API to help delete those data. And once you changed the config, you will need to restart the container, which will setup the ES configuration for you again and make the ttl enabled.**

Download Data
----------------

So you know data can be expired, and you can't store data in Eywa forever. And more importantly, you need your data for other sorts of processing, such as archiving, data mining, or more. How do you download the data from Eywa?

Please check the API for [downloading raw data](https://github.com/vivowares/eywa/wiki/Query-Eywa#query-for-raw-data) for details.
