If you want to configure PHP Machinist via the bootstrap, you will need to perform two actions:

1. Configure machinist in a PHP file in your Behat bootstrap directory.

    **Example:**
    ```php
    <?php
    // bootstrap/machinist.php

    namespace Application\Bootstrap\Machinist;
    
    use DerpTest\Machnist\Machinist;
    use DerpTest\Machnist\Store\SqlStore;
    
    // Setup a default store to use
    Machinist::Store(SqlStore::fromPdo(new \PDO('sqlite::memory:'));
    
    // Make a blueprint for company
    $company = Machinist::Blueprint(
        'company',
        array(
            'streetAddress' => '123 Any Street',
            'city'          => 'Any Town',
            'state'         => 'NV',
            'zip'           => '89101'
        )
    );
    
    // Make a blueprint for user and define the relationship between user and company
    Machinist::Blueprint(
        'user',
        array(
            'active' => true,
            'company' => Machinist::Relationship($company)
                             ->local('companyId');
        )
    );
    
    ```

2. Enable the PHP Machinist extension in the `behat.yml`

    **Example:**
    ```yaml
    # behat.yml
    default:
       # ...
      extensions:
        \DerpTest\Behat\MachinistExtension\Extension: ~
    ```

The previous examples were based on a SQLite database with two tables. The tables are defined as follows.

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