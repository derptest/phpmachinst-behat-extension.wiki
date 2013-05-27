One of the easier ways to do this is to create a `BeforeScenario` hook using the backing function for the step `thereAreNoMachines()`.  A full definition of hooks can be found [in the Behat documentation](http://docs.behat.org/guides/3.hooks.html).  Hooks can be extremely useful if used correctly and destructive when used incorrectly.  Be sure to read the whole document before implementing a hook.

Here is an example of utilizing the `BeforeScenario` hook to clear the database before each scenario.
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