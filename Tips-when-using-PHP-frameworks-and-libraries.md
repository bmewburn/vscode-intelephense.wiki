# Tips when using PHP frameworks and libraries

Intelephense does not run any PHP code and instead statically analyses it. If the framework defines types at runtime, uses interfaces heavily, uses a lot of `__get`/`__call`/`__callStatic` magic, and/or has insufficient type declarations/annotations then this can lead to reduced language intelligence being provided. Undefined symbol diagnostics may appear even though the code may work when executed. 

For example, the framework may return an interface from a helper method but the project has been bootstrapped to use a particular concrete type that has additional methods not declared on the interface.

```php
<?php

interface View {}

class CustomView implements View
{
  public function customViewMethod() {}
}

function view(): View
{
  //some code that happens to return CustomView at runtime based on some bootstrapping code or config
}

view()->customViewMethod(); //undefined method 😭
```

There are several ways to workaround the problem above. These workarounds can fall into two categories. Either they become of the project executable code itself, or they are are defined in a non-executable helper file and are there only to override the default Intelephense behaviour.

#### Solutions that form part of the exectuabe code.

```php

<?php

//Assign the return value to a variable and narrow the type
$view = view();
if (! $view instanceof CustomView) {
  throw new Exception('Unexpected View instance');
}
$view->customViewMethod();

//or

/** @var CustomView $view */
$view = view();
$view->customViewMethod();

//A custom helper could also be created and called instead to narrow the type
function customView(): CustomView
{
  $view = view();
  assert($view instanceof CustomView);
  return $view;
}

$view = customView();
```

#### Solutions that do not form part of the project executable code and only inform intelephense.

```php
<?php
//Create a helper file and add it to your workspace. eg intelephense_helper.php

//Declare a different signature for the view function. One that declares the concrete return type.
function view(): CustomView {}

//Or add the undefined method to the interface instead.
interface View
{
  function customViewMethod();
}
```

There are also packages that provide or generate IDE helper files that may improve the experience when using various frameworks and libraries. 
For example:
https://github.com/barryvdh/laravel-ide-helper
