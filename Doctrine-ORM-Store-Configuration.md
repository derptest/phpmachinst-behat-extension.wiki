The `type` for Doctrine ORM is `doctrine-orm`.  Either one of the optional `service_id` or `entity_manager` options are valid for defining the entity manager for the store. The `service_id` is the Symfony2 application's service container ID for the document manager. The `entity_manager` is the named entity manager you would use when retrieving it from the entity manager repository.  If you are not sure of the name and only have one entity manager in your application, it is likely default. If no value is supplied by either `service_id` or `entity_manager`. `default` will be assumed. No other configuration options are valid for this store.

**Example:**
```yaml
# behat.yml
default:
  # ...
  extensions:
    \DerpTest\Behat\MachinistExtension\Extension:
      store:
        default:
          type:       doctrine-orm
          entity_manager: default
```