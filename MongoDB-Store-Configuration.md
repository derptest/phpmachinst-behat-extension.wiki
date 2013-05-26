The `type` for MongoDB is `mongo` and the `dsn` must follow the [Mongo DSN Format](http://www.php.net/manual/en/mongoclient.construct.php). `user`, `password` and `options` are optional for this store configuration.

**Example:**
```yaml
# behat.yml
default:
  # ...
  extensions:
    \DerpTest\Behat\MachinistExtension\Extension:
      store:
        default:
          type:     mongo
          dsn:      mongodb://username:password@host:port
          database: db
          options:
            replicaSet: rs1
```
_The `username` and `password` for this store can be specified in any of the following:_
* _The `dsn` as defined by the [PHP Mongo Client](http://www.php.net/manual/en/mongoclient.construct.php)_
* _As an `option` as defined by the [PHP Mongo Client](http://www.php.net/manual/en/mongoclient.construct.php)_
* _With the `user` and `password` options of the store_