# PHP Machinist Behat Extension

## Overview
The PHP Machinist Behat Extension allows you to manage data fixtures via simple Behat steps.

## Installation
This extension requires:
* Behat 2.4+
* PHP Machinist 2.0+

Installation is accomplished via [Composer](http://getcomposer.org).

1. Define dependencies in your `composer.json`:
```javascript
	{
	"require": {
	        ...
	
	        "derptest/phpmachinist-behat-extension": "*"
	    }
	}
```

2. Install/update your vendors

3. Activate extension by specifying its class in your `behat.yml`:
```yaml
# behat.yml
default:
  # ...
  extensions:
    \DerpTest\Behat\MachinistExtension\Extension:
      store:
        example:
          type: sqlite
          dsn:  sqlite::memory:
```

## Usage

After installing the extension you will have a few options available to you:

1. Writing features with bundled steps only. In this case, you don’t need to create `bootstrap/` folder or custom `FeatureContext` class - Behat will use default `MachinistContext` by default. To see all available steps, run:

```bash
$ bin/behat -di
```

2. Subcontexting/extending `DerpTest\Behat\Machinist\Extension\Context\RawMachinistContext` in your feature suite. This will give you ability to use preconfigured Machinist instance altogether with some convenience methods:
* `getMachinst()`
* `getBluePrint()`
* `wipeAll()`
`RawMachinistContext` doesn’t provide any hooks or definitions, so you can inherit from it in as many subcontexts as you want - you’ll never get `RedundantStepException`.

3. Extending `DerpTest\Behat\Machinist\Extension\Context\MachinistContext` with one of your contexts. Exactly like previous option, but also provides lot of predefined step definitions out of the box. As this context provides step definitions and hooks, you can use it only once inside your feature context tree.
Keep in mind, that you can not have multiple step definitions with same regex. It will cause `RedundantException`. So, you can inherit from `MachinistContext` only with one of your context/subcontext classes.

4. Subcontexting `DerpTest\Behat\Machinist\Extension\Context\MachinistContext` in your main context. Exactly like previous option, but gives you ability to keep your main context class clean.
```php
<?php
use Behat\Behat\Context\BehatContext;
use DerpTest\Behat\MachinistExtension\Context\MachinistContext;

class FeatureContext extends BehatContext
{
    public function __construct(array $parameters)
    {
        $this->useContext('machinist', new MachinistContext());
    }
}
```

5. Implementing `DerpTest\Behat\MachinistExtension\Context\MachinistAwareInterface` with your context or its subcontexts.

There’s common things between last 5 methods. In each of those, target context will implement `setMachinist(Machinist $machinist)` and `setMachinistParameters(array $parameters)` methods. Those methods would be automatically called immediately after each context creation before each scenario. And this `$machinist` instance will be preconfigured based on the settings you’ve provided in your `behat.yml`.

## Configuration
Configuration of the Machinist extension allows you to pick your Stores and define your Blueprints.  Configuration can be done in the conventional Machinist fashion in a bootstrap file as well as with the Behat YAML.  Please remember that the YAML based configuration allows you to override your settings for multiple environments.

_There are many reason for using code based configuration of store and machines.  If you are migrating from an earlier version of PHP Machinist with Behat, multiple testing platforms that utilize PHP Machinist, or just plain prefer configuring via code over YAML configuration, code configuration may be your best bet.  Either way is perfectly acceptable but the YAML configuration provides for environment based configuration.  For information regarding code based configuration, see the [PHP Machinist](https://github.com/derptest/phpmachinst) documentation._
### Stores
When configuring a store the store definition must provide a unique name.  This name will be used when specifying blueprints.  If the name is `default`, no store name will be required in the blueprint configuration.
There are 5 stores that are currently implemented:
#### SQLite (PDO)
The `type` for SQLite is `sqlite` and the `dsn` must follow the [SQLite PDO DSN format](http://www.php.net/manual/en/ref.pdo-sqlite.connection.php).

**Example:**
```yaml
# behat.yml
default:
  # ...
  extensions:
    \DerpTest\Behat\MachinistExtension\Extension:
      store:
        default:
          type: sqlite
          dsn:  sqlite::memory:
```
_SQLite is fairly popular for PDO testing as it is light weight and does not require a server.  Please keep in mind that a SQLite memory store will not work for Mink tests.  The browser client will not be using the same connection and thus not the same data.  If you want the speed of a memory store, you may want to consider a RAM disk and a file based SQLite store.  You may be able to share a SQLite memory store if you are using Symfony2 and the [Symfony2 Extension](http://extensions.behat.org/symfony2/).  See the Doctrine ORM instructions for that solution._

_**Notice**: When specifying PDO options, use the integer equivalent of the constant._

#### MySQL (PDO)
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