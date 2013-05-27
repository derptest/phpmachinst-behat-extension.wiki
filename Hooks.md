Hooks are a fantastic way to create a known useable state for accurate testing.  The easiest way to explain this is by example.  Let's say that you have an application that always requires login.  In order to login you need an active user.  This leaves you three options: never touch the user table and hope the user used by your tests is never removed or made inactive, create the user in the "Background" section of every feature test, or create a user that is always identical for ever test in the background using a hook.  Here is an example of a feature context that wipes all machines to reset the database to a known state and then adds an active user.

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
      * @BeforeScenario
      */
     public static function cleanDataStoreAndCreateUser(SuiteEvent $event)
     {
         $machinist = $this->getSubcontext('machinist')->getMachinist();
         $machinist->wipeAll();
         $machinist->getBlueprint('user')->make(array(
             'username' => 'defaultUser',
             'password' => md5('defaultPassword'),
             'active'   => true
         ));
     }

     // ***
```
Now, I'm sure none of you would dream to use `md5` for password hashing but I think you get the point.  This is just a simple example of an every day issue in feature testing that can be solved with PHP Machinist and Behat hooks.  A full description of hooks and how they can be used is [in the Behat documentation](http://docs.behat.org/guides/3.hooks.html).  Hooks can be extremely useful if used correctly and destructive when used incorrectly.  Be sure to read the whole document before implementing a hook.
