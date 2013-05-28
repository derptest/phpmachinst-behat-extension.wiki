** Not yet implemented **

The `type` for Doctrine ORM is `doctrine-orm`.  The optional `entity_manager` configuration option defines the entity managers to include as data stores.  By default it will include all entity managers.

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
        entity_manager: [default, reporting]
```