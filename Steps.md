Below are some examples and clarifications on how to use the Behat steps provided by the PHP Machinist extension.

### @Given /^the following (\w+) exists:$/
This step will add data to table/collection via a named blueprint.  As it ends with a colon, it will receive data in a table format.  The table header will contain property/field names for the blueprint and the rows of the body will reflect a singular entity each.  For multidimensional documents or Doctrine embedded documents, use dot notation for the column, e.g.: `for.bar.baz`.  Here is an example of a test for a REST implementation based on the blueprint example on the [Configuration wiki page](Configuration):

```gherkin
Scenario: I can read user entries
  Given the following user exists:
    | name | email           | company           |
    | foo  | foo@company.com | name: Company Bar |
    | fiz  | fiz@company.com | name: Baz, Inc    |

```

Please take note to some of the magic behind the scenes. Note that we did not specify a `companyId` column.  We used the named relationship `company` to identify the company entity.  We also provided the value `name: Company Bar` in the first row.  This will perform _find or add_ logic on the blueprint.  If a company with the `name` of `Company Bar` can be found by machinist, it will use that company.  If none is found, it will create a company with the `name` property set to `Company Bar`.  It will use the defaults set forth in the blueprint for the rest of the properties.  This functionality will provide for more concise and highly readable testing steps. 

### @Given /^there are no (\w+) machines$/
Use of this step will either delete all data or truncate the table/collection related to the named blueprint.  This is a useful step to run when you need to reset a particular blueprint that had been populated with default data in a background definition or hook.

### @Given /^there are no machines$/
Use of this step will either delete all data or truncate the tables/collections related to all defined blueprints.  This is a useful step to run and the beginning of every scenario to ensure the state of the tables/collections is known.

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