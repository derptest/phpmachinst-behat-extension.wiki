The `type` for Doctrine ORM is `doctrine-orm`.  The optional `entity_manager` option defines the entity manager for the store.  It is the named entity manager you would use when retrieving it from the entity manager repository.  If you are not sure of the name and only have one entity manager in your application, it is likely default. If no value is supplied for `entity_manager`, the default entity manager will be used. No other configuration options are valid for this store.

**Default Entity Manager Example:**
```yaml
# behat.yml
default:
  # ...
  extensions:
    \DerpTest\Behat\MachinistExtension\Extension:
      store:
        default:
          type:       doctrine-orm
```

**Named Entity Manager Example:** _the default entity manager is used simply as an example
```yaml
# behat.yml
default:
  # ...
  extensions:
    \DerpTest\Behat\MachinistExtension\Extension:
      store:
        default:
          type:           doctrine-orm
          entity_manager: default
```