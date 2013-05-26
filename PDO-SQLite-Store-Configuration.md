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
