Below are some examples and clarifications on how to use the Behat steps provided by the PHP Machinist extension.

### Given there are no machines

### @Given /^there are no (\w+) machines$/

### @Given /^there are no machines$/
Use of this step will either delete all data for all machines or truncate the tables/collections if configured to do so.  This is a useful step to run and the beginning of every scenario to ensure the state of the tables/collections is known.

One of the easier ways to do this is to create a `BeforeScenario` hook.  A full definition of hooks can be found [in the Behat documentation](http://docs.behat.org/guides/3.hooks.html).  Here is an example of utilizing the `BeforeScenario` hook to clear the database before each scenario.
```php
use Behat\Behat\Context\BehatContext;
use DerpTest\Behat\MachinistExtension\Context\MachinistContext;

class FeatureContext extends BehatContext
{
    /**
     * Initializes context.
     * @param array $parameters context parameters
     */
    public function __construct(array $parameters)
    {
        $this->useContext('machinist', new MachinistContext());
    }

     /**
      * @BeforeSuite
      */
     public static function prepare(SuiteEvent $event)
     {
         $this->getSubcontext('machinist')->thereAreNoMachines();
     }

     // ***
```