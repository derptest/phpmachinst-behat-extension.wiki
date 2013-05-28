## Not yet implemented

The Doctrine ORM attribute is `doctrine-orm`.  The optional `entity_manager` configuration attribute defines the entity managers to include as data stores.  By default it will only include the default entity manager.

**Default Entity Manager Example:**
```yaml
# behat.yml
default:
  # ...
  extensions:
    \DerpTest\Behat\MachinistExtension\Extension:
      doctrine-orm: ~
```

**Named Entity Manager Example:**
```yaml
# behat.yml
default:
  # ...
  extensions:
    \DerpTest\Behat\MachinistExtension\Extension:
      doctrine-orm:
        entity_managers: [default, reporting]
```