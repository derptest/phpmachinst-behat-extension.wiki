## Before we get started
### Special Values in Steps
In cases where data is specified in steps, special values need to be used for values that cannot be accurately represented by text.  Those values are defined as:
* {null}: Use a `null` value
* {true}: Use the boolean value of `true`
* {false}: Use the boolean value of `false`

### Multidimensional/Embedded Documents in Steps
For multidimensional documents or Doctrine embedded documents, use dot notation for the name of a property/column, e.g.: `for.bar.baz`.

## Using Steps
Below are some examples and clarifications on how to use the Behat steps provided by the PHP Machinist extension.

### Given /^the following "(?P(?:[^"]|\")*)" data exists:$/
This step will add data to table/collection via a named blueprint.  As it ends with a colon, it will receive data in a table format.  The table header will contain property/column names for the blueprint and the rows of the body will reflect a singular entity each.  Here is an example of a test for a REST implementation based on the blueprint example on the [Configuration wiki page](Configuration):

```gherkin
Scenario: I can read user entries
  Given the following "user" data exists:
    | name | email           | company           |
    | foo  | foo@company.com | name: Company Bar |
    | fiz  | fiz@company.com | name: Baz, Inc    |

```

Please take note to some of the magic behind the scenes. Note that we did not specify a `companyId` column.  We used the named relationship `company` to identify the company entity.  We also provided the value `name: Company Bar` in the first row.  This will perform _find or add_ logic on the blueprint.  If a company with the `name` of `Company Bar` can be found by machinist, it will use that company.  If none is found, it will create a company with the `name` property set to `Company Bar`.  It will use the defaults set forth in the blueprint for the rest of the properties.  This functionality will provide for more concise and highly readable testing steps. 

### @Then /^the following "(?P(?:[^"]|\")*)" is found:$/
This step will verify that records can be found in the table/collection for the named blueprint.  Here is an example of a test for an implementation based on the blueprint example on the [Configuration wiki page](Configuration).  Please note that relationships work the same in finding entities as well as saving them:

```gherkin
Scenario: I can create users
  # ...

  Then then following "user" data is found:
    | name | email           | company           | active  |
    | foo  | foo@company.com | name: Company Bar | {true}  |
    | fiz  | fiz@company.com | name: Baz, Inc    | {false} |

```
### Then /^only the following "(?P(?:[^"]|\")*)" data is found:$/
This step works just like the previous step with one exception.  This step verifies that the table/collection for the named blueprint contains **only** the data specified in the table.

### Then /^there is no "(?P(?:[^"]|\")*)" data$/
This step works in a similar manner to the previous steps.  This step verifies that the table/collection for the named blueprint contains no data.

### Given /^I wipe all "(?P(?:[^"]|\")*)" data$/
Use of this step will either delete all data or truncate the table/collection related to the named blueprint.  This is a useful step to run when you need to reset a particular blueprint that had been populated with default data in a background definition or hook.

### Given /^I wipe all data$/
Use of this step will either delete all data or truncate the tables/collections related to all defined blueprints.  This is a useful step to run and the beginning of every scenario to ensure the state of the tables/collections is known.  This is usually best suited as a hook.  See the [Hooks](Hooks) wiki page for more information.