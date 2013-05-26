The `type` for Doctrine MongoDB is `doctrine-mongo`. The optional `service_id` is the Symfony2 application's service container ID for the document manager that will identify which document manager to use for this Store.   If no option is specified, the default document manager service `doctrine_mongodb.odm.document_manager` will be used. No other configuration options are valid for this store.

**Default Document Manager Example:**
```yaml
# behat.yml
default:
  # ...
  extensions:
    \DerpTest\Behat\MachinistExtension\Extension:
      store:
        default:
          type:       doctrine-mongo
```

**Named Document Manager Example**: _the example uses the service ID for default document manager as an example_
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