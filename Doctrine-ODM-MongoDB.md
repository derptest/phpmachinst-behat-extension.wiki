The `type` for Doctrine MongoDB is `doctrine-mongo` and the `service_id` is the Symfony2 application's service container ID for the document manager that will be used for this Store. No other configuration options are valid for this store.

**Example:**
```yaml
# behat.yml
default:
  # ...
  extensions:
    \DerpTest\Behat\MachinistExtension\Extension:
      store:
        default:
          type:       doctrine-mongo
          service_id: doctrine_mongodb.odm.default_document_manager
```
