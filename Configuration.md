Configuration of the Machinist extension allows you to pick your Stores and define your Blueprints.  Configuration can be done in the conventional Machinist fashion in a bootstrap file as well as with the Behat YAML.  Please remember that the YAML based configuration allows you to override your settings for multiple environments.

_There are many reason for using code based configuration of store and machines.  If you are migrating from an earlier version of PHP Machinist with Behat, multiple testing platforms that utilize PHP Machinist, or just plain prefer configuring via code over YAML configuration, code configuration may be your best bet.  Either way is perfectly acceptable but the YAML configuration provides for environment based configuration.  For information regarding code based configuration, see the [PHP Machinist](https://github.com/derptest/phpmachinst) documentation._

Configuration of PHP Machinist is performed in two segments Stores and Blueprints.

## Stores
Stores must be configured to inform PHP Machinist where to connect and what proprietary Data Manipulation Language (DML) commands for the particular type of store.  Stores are given aliases or names to allow them to more easily be identified when creating the segment for configuration, blueprints.

## Blueprints
Blueprints are the representation of data structures within PHP Machinist.  They are configures with the following:
* Default values for properties of those data entities.  Default values are extremely helpful when dealing with entity properties that are inconsequential to the application logic and flow but are required by the entity definition in the underlying data store.  Having defaults saves a great deal of time as well as reduces clutter in your Behat feature steps as you represent the data in table form.
* Relationships with other blueprints.  These relationships definitions will allow PHP Machinist to link data entities together without the user having to maintain IDs and state.  This is especially helpful for data stores that automatically generate ID values.

### Stores
When configuring a store the store definition must provide a unique name.  This name will be used when specifying blueprints.  If the name is `default`, no store name will be required in the blueprint configuration.

There are two store types currently.  PDO stores and Doctrine stores.

### PDO Stores

PDO stores are for direct connections to the data store.  

* [SQLite (PDO)](PDO-SQLite-Store-Configuration)
* [MySQL (PDO)](PDO-MySQL-Store-Configuration)

### Doctrine Stores

Doctrine stores are specifically for use with the [Behat Symfony2 Extension](http://extensions.behat.org/symfony2/index.html) and require that the extension be installed.

The `type` for MySQL is `mysql` and the `dsn` must follow the [MySQL PDO DSN format](http://www.php.net/manual/en/ref.pdo-mysql.connection.php).  `user`, `password`, and `options` are optional.  `user` will default to `root` as that is common for many development machines.

**Example:**
```yaml
# behat.yml
default:
  # ...
  extensions:
    \DerpTest\Behat\MachinistExtension\Extension:
      store:
        default:
          type:     mysql
          dsn:      mysql:host=localhost;port=3307;dbname=testdb
          user:     mysqlUser
          password: mysqlPassword
          options:
            1002: SET NAMES utf8
```
_**Notice**: When specifying PDO options, use the integer equivalent of the constant._
#### MongoDB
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