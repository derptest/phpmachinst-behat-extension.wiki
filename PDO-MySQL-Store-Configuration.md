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
