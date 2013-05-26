# PHP Machinist Behat Extension

## Overview
The PHP Machinist Behat Extension allows you to manage data fixtures via simple Behat steps.

## Installation
This extension requires:
* Behat 2.4+
* PHP Machinist 2.0+

Installation is accomplished via [Composer](http://getcomposer.org).

1. Define dependencies in your composer.json:
```javascript
	{
	"require": {
	        ...
	
	        "derptest/phpmachinist-behat-extension": "*"
	    }
	}
```

2. Install/update your vendors

3. Activate extension by specifying its class in your behat.yml:
```yaml
# behat.yml
default:
  # ...
  extensions:
    \DerpTest\Behat\MachinistExtension\Extension:
      store:
        example:
          type: sqlite
          dsn:  sqlite::memory:
```

## Usage
