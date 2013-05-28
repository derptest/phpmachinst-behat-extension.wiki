## Not yet implemented

The configuration for Doctrine MongoDB is `doctrine-mongo`. The "default" document manager will be access by default.  To specify individual document managers or a non-default document manager, you will need to specify the document managers to include in the ` document-managers` attribute.

**Default Document Manager Example:**
```yaml
# behat.yml
default:
  # ...
  extensions:
    \DerpTest\Behat\MachinistExtension\Extension:
      doctrine-mongo: ~
```
**Named Document Managers Example:**
```yaml
# behat.yml
default:
  # ...
  extensions:
    \DerpTest\Behat\MachinistExtension\Extension:
      doctrine-mongo:
        document-managers: [
          doctrine_mongodb.odm.default_document_manager,
          doctrine_mongodb.odm.reporting_document_manager,
        ]
```