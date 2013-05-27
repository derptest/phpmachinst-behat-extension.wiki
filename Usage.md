# Using the PHP Machinist Behat Extension

After installing the extension you will have a few options available to you:
* <a href="#writing-features-with-bundled-steps-only">Writing features with bundled steps only</a> (Easiest)
* <a href="#sub-context-the-machinist-context-in-your-main-context">Sub-context the Machinist context in your main context</a> (Preferred)
* <a href="#extend-the-raw-machinist-context">Extend the Raw Machinist Context</a>
* [Extend the Machinist Context](#extend-the-machinist-context)
* [Implement the MachinistAwareInterface](#implement-the-machinistawareinterface-in-your-main-context) (Advanced)

### Writing Features with Bundled Steps Only
In this case, you don’t need to create `bootstrap/` folder or custom `FeatureContext` class - Behat will use default `MachinistContext` by default. To see all available steps, run:
```bash
$ bin/behat -di
```

### Sub-context the Machinist Context in Your Main Context
Sub-context `DerpTest\Behat\Machinist\Extension\Context\MachinistContext` in your main context
The result is similar to the previous option, but gives you ability to keep your main context class clean.
```php
<?php
use Behat\Behat\Context\BehatContext;
use DerpTest\Behat\MachinistExtension\Context\MachinistContext;

class FeatureContext extends BehatContext
{
    public function __construct(array $parameters)
    {
        $this->useContext('machinist', new MachinistContext());
    }

    // ...

}
```

### Extend the Raw Machinist Context
Extending `DerpTest\Behat\Machinist\Extension\Context\RawMachinistContext` in your feature suite will give you the ability to access the Machinist instance with the convenience methods `getMachinst()`.  `RawMachinistContext` doesn’t provide any hooks or definitions, so you can inherit from it in as many sub-contexts as you want. You’ll never get `RedundantStepException`.

```php
<?php
use DerpTest\Behat\MachinistExtension\Context\RawMachinistContext;

class FeatureContext extends RawMachinistContext
{
    // ...
}
```

### Extend the Machinist Context
Extending `DerpTest\Behat\Machinist\Extension\Context\MachinistContext` with one of your contexts works exactly like previous option, but also provides lot of predefined step definitions out of the box. As this context provides step definitions and hooks, you can use it only once inside your feature context tree.
Keep in mind, that you can not have multiple step definitions with same regex. It will cause `RedundantException`. So, you can inherit from `MachinistContext` only with one of your context/sub-context classes.
```php
<?php
use DerpTest\Behat\MachinistExtension\Context\MachinistContext;

class FeatureContext extends MachinistContext
{
    // ...
}
```

### Implement the MachinistAwareInterface in Your Main Context
Implementing `DerpTest\Behat\MachinistExtension\Context\MachinistAwareInterface` with your context or its sub-contexts will inject a PHP Machinist instance and the associated parameters via the implemented `setMachinist(Machinist $machinist)` and `setMachinistParameters(array $parameters)` methods. Those methods would be automatically called immediately after each context creation before each scenario. And this `$machinist` instance will be preconfigured based on the settings you’ve provided in your `behat.yml`.  This is an advanced feature and will require an understanding of semantic configuration of the [Symfony Dependency Injection Container](http://symfony.com/doc/current/components/dependency_injection/index.html) to determine the expected structure and the values of the parameters array. 