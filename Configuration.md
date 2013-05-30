**BE SUPER CAREFUL WITH DASHES (-) IN YOUR CONFIG AS THEY MAY BE CONVERTED TO UNDERSCORES (_) AND YOU MAY GET BLUEPRINT OR STORE NOT FOUND ERRORS IF  YOU USE THEM**

Configuration of the Machinist extension allows you to pick your Stores and define your Blueprints.  Configuration can be done in the conventional Machinist fashion in a bootstrap file as well as with the `behat.yml`.  Please remember that the YAML based configuration allows you to override your settings for multiple environments.  There is a quick om enabling the context for bootstrap configuration [here](Bootstrap Configuration).

_There are many reason for using code based configuration of store and machines.  If you are migrating from an earlier version of PHP Machinist with Behat, multiple testing platforms that utilize PHP Machinist, or just plain prefer configuring via code over YAML configuration, code configuration may be your best bet.  Either way is perfectly acceptable but the YAML configuration provides for environment based configuration.  For information regarding code based configuration, see the [PHP Machinist](https://github.com/derptest/phpmachinst) documentation._

Configuration of PHP Machinist is performed in three segments: general settings, Stores and Blueprints.

## General Settings
The following general settings are available:
* `truncate_on_wipe`: This setting will determine if `wipe()` and `wipeAll()` and their associated Behat steps will remove data via a delete command or use truncate on data stores that support a truncate.  _This setting defaults to `false`._
    ```yaml
    # behat.yml
    default:
      # ...
      extensions:
        \DerpTest\Behat\MachinistExtension\Extension:
          truncate_on_wipe: true
    ```

## Stores
Stores must be configured to inform PHP Machinist where to connect and what proprietary Data Manipulation Language (DML) commands for the particular type of store.  Stores are given aliases or names to allow them to more easily be identified when creating the segment for configuration, blueprints.

When configuring a store the store definition must provide a unique name.  This name will be used when specifying blueprints.  If the name is `default`, no store name will be required in the blueprint configuration.

There are currently two types of stores: native stores and doctrine stores.

### Native Stores

PDO stores are for direct connections to the data store.  

* [SQLite (PDO)](PDO-SQLite-Store-Configuration)
* [MySQL (PDO)](PDO-MySQL-Store-Configuration)
* [MongoDB](MongoDB-Store-Configuration)

### Doctrine Stores (coming soon)

Doctrine stores are specifically for use with the [Behat Symfony2 Extension](http://extensions.behat.org/symfony2/index.html) and require the extension to be installed.  Doctrine stores require no store or blueprint configuration as it will use the information in the Doctrine object manager to automatically determine that data.

* [Dotrine (ORM)](Doctrine-ORM) _This is the Doctrine implementation for relational databases. **Not yet implemented**_
* [Doctrine MongoDB (ODM)](Doctrine-ODM-MongoDB) _This is the MongoDB implementation of Doctrine ODM for document databases. **Not yet implemented**_

## Blueprints

Blueprints are the representation of data structures within PHP Machinist.  They are configured with the following:
* Default values for properties of those data entities.  Default values are extremely helpful when dealing with entity properties that are inconsequential to the application logic and flow but are required by the entity definition in the underlying data store.  Having defaults saves a great deal of time as well as reduces clutter in your Behat feature steps as you represent the data in table form.
* Relationships with other blueprints.  These relationships definitions will allow PHP Machinist to link data entities together without the user having to maintain IDs and state.  This is especially helpful for data stores that automatically generate ID values.

### Blueprint properties
Blueprints have the following properties:
* `store` is the defined Machinist store that houses the table or collection for the blueprint.  If no value is provided, the `default` store will be used.
* `entity` is the name of the table or collection in the store that the blueprint define.  If no value is given, the blueprint identifier will be used.
* `defaults` is a hash of entity properties and their values
* `relationships` is a definition with a name to identify the relationship and the following properties:
    * The blueprint for the relationship is the key of the relationship definition with the following properties
        * `foreign` is the name of the ID property in the foreign blueprint to relate to the owning blueprint.  If not value is given, it will default to `id`
        * `local` the name of the property on the owning blueprint that has the value of the foreign ID.  If no value is given it will default to the concatenation of the `entity` value and `Id`.  For example, if the `entity` value was `customer`, the default `local` value would be `customerId`.

### Examples
The following examples are based on a SQLite database with two tables.  The tables are defined as follows.

* user
    * id
    * name
    * email
    * companyId
    * active

* company
    * id
    * name
    * streetAddress
    * city
    * state
    * zip



#### Explicit Names
```yaml
# behat.yml
default:
  # ...
  extensions:
    \DerpTest\Behat\MachinistExtension\Extension:
      store:
        default:
          type:     sqlite
          dsn:      sqlite::memory:
      blueprint:
        company:
          entity: company
          store:  default
          defaults:
            streetAddress: 123 Any Street
            city:          Any Town
            state:         NV
            zip:           89101
        user:
          entity: user
          store: default
          defaults:
            active: true
          relationships:
            company:
              local:   companyId
              foreign: id
```

#### Utilizing Defaults Names
```yaml
# behat.yml
default:
  # ...
  extensions:
    \DerpTest\Behat\MachinistExtension\Extension:
      store:
        default:
          type:     sqlite
          dsn:      sqlite::memory:
      blueprint:
        company:
          defaults:
            streetAddress: 123 Any Street
            city:          Any Town
            state:         NV
            zip:           89101
        user:
          defaults:
            active: true
          relationships:
            company: ~
```