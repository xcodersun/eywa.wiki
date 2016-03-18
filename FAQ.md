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

Where is my data stored and how do I download it
------------------------------------------------