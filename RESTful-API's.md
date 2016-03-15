Admin Endpoints
---------------

#### Login Eywa via as Admin

This endpoint is used to login Eywa, and get the `auth_token` for later communication.

**request**

```bash
  curl -XGET -u root:waterISwide http://<eywa_server>:<eywa_port>/admin/login
```

**response**

```json
{
  "auth_token":"qUGsp3hRAHOnhd2Dg9xyc69AMShbkAdWJ5HUL4WmN4EKV2CDqe09kqdecEs6FD6ieJVnHqaKr9QMS2p0qFrjk2hLN-3uA-7TZe_HveOmUcd4txVjT45ES_O9rj8MXXYfKJoEMNxX4eQWlbqeDmA1bDUMzzuPAb74099yHOtB6goVB4M6Yw_T8u0gn3PYYBAwzl2ydxioDJajCSWCLjmk6nJAWIuOfjNyA1s-WOgjMmqK9ze9k1nFzGbeveMofaA5gw3Pkwj4cQgp4IUPGLjSJ2w5y3B3NBVXkJwe-P32_1mOnilgBuYtu3OEHV02dxqgdvAOxvYWdUhlcBPf3B2DJ_RvNGcl0hCde2HWdmvmgm-ZcJf-I7hgNjTFDiE_SeKgDS_cqMdkziiv6mWhQwTEGhO9i8OVVU2d_SLQP0uUxRq_v2bAsh8IQC-hCxbOjKN-3EQmfqlCSjua9uYeh570EmVXpEzCeExlsq9YNOB0YyuR-_mdT2jggyTa3es4XInld5n7-e6jdpS-1lHKxeSMkSK-sCsNSQpKHEnGwIsj",
  "expires_at":1458111140885
}
```

This returns the `auth_token` and its expiration time. By default, a auth_token expires in 24 hours. You can update this setting in configuration file of via API dynamically.


#### Get current Settings

**request**

```bash
  curl -XGET -H 'Authentication: <auth_token>' http://<eywa_server>:<eywa_port>/admin/configs
```

**response**

```json
{
  "service": {
    "host": "localhost",
    "api_port": 8080,
    "device_port": 8081
  },
  "security": {
    "dashboard": {
      "username": "root",
      "token_expiry": "24h0m0s"
    }
  },
  "connections": {
    "registry": "memory",
    "nshards": 8,
    "init_shard_size": 1024,
    "http": {
      "timeouts": {
        "long_polling": "10m0s"
      }
    },
    "websocket": {
      "request_queue_size": 8,
      "timeouts": {
        "write": "4s",
        "read": "5m0s",
        "request": "4s",
        "response": "16s"
      },
      "buffer_sizes": {
        "write": 1024,
        "read": 1024
      }
    }
  },
  "indices": {
    "disable": false,
    "host": "localhost",
    "port": 9200,
    "number_of_shards": 8,
    "number_of_replicas": 0,
    "ttl_enabled": false,
    "ttl": "0"
  },
  "database": {
    "db_type": "sqlite3",
    "db_file": "/var/eywa/eywa.db"
  },
  "logging": {
    "eywa": {
      "filename": "/var/eywa/eywa.log",
      "maxsize": 1024,
      "maxage": 7,
      "maxbackups": 5,
      "level": "info",
      "buffer_size": 512
    },
    "indices": {
      "filename": "/var/eywa/indices.log",
      "maxsize": 1024,
      "maxage": 7,
      "maxbackups": 5,
      "level": "warn",
      "buffer_size": 512
    },
    "database": {
      "filename": "/var/eywa/db.log",
      "maxsize": 1024,
      "maxage": 7,
      "maxbackups": 5,
      "level": "warn",
      "buffer_size": 512
    }
  }
}
```

Some security settings are hidden from the response.

#### Update the Settings Dynamically

**request**

```bash
curl -XPUT -H 'Authentication: <auth_token>' "http://<eywa_server>:<eywa_port>/admin/configs" -d '{
  "connections": {
    "http": {
      "timeouts": {
        "long_polling": "300s"
      }
    }
  }
}'
```

This updates the http long-polling timeouts dynamically. 
**response**

It returns the similar response as [getting the current settings](https://github.com/vivowares/eywa/wiki/RESTful-API's#get-current-settings), with updated values. 

If you are updating username or password, upon success, you will be required to login again with the updated credentials.

**Note that while dynamic settings allow you to change Eywa's behavior without restarting the server, all the updated settings are not persisted. Once Eywa is restarted, they will be gone. So please always make sure your configuration file is updated too.**





API Endpoints
-------------