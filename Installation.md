# Requirements
* PHP >= 5.4.0
* WordPress >= 4.7

# 1. Require or download

**Option A - Using [Composer]:** _(Recommended)_

```command
composer require rebelcode/cronarchy
```

**Option B - Manually:** _(Not recommended)_

1. Download a release version of this repository from the [Releases] page.
2. Extract the `cronarchy` directory into your project.
3. In your project, `require_once` the files in the `cronarchy/src/` directory.
4. Give up and use Composer 😅

# 2. Set up the daemon script

The daemon script is included this package's `bin/` directory. When installing through Composer, this script will be available in your root package's `vendor/bin` directory.

However, you will need to create your own entry point script that loads the cronarchy classes and then loads the actual daemon script. You can place this script anywhere in your project. For the below example, we'll assume that the script `my-daemon.php` is placed in the project's `includes/` directory; a typical practice for WordPress plugins and themes.

If you installed Cronarchy through Composer, this is trivial. Simply require the autoloader and then the actual daemon:

```php
<?php
// my-daemon.php

require_once __DIR__ . '/vendor/autoload.php';
require_once __DIR__ . '/vendor/bin/cronarchy-daemon.php';
```

If you installed manually, you will need to require the files in Cronarchy's `src/` directory instead of the autoloader and use the correct path to the daemon script. Better yet, just use Composer! 😅

# 3. Set up the client

The client needs to set up a `Table` instance for the cron jobs table, a `JobManager` instance for managing the cron jobs, a `DaemonRunner` instance that controls the execution of the daemon script and a `Cronarchy` instance to contain all of them.

If that sounds scary, don't worry! The [`Cronarchy::setup()`] static method simplifies this process.

If, however, you're using a DI container and want to create overridable services for each of the aforementioned instance, you're more than welcome. We recommend taking a look at the source code for [`Cronarchy::setup()`] to learn how to set each of these instances up.

```php
$cronarchy = Cronarchy::setup('example', plugin_dir_url(__FILE__) . 'my-daemon.php');
```

The first argument is the instance ID. Each Cronarchy instance is uniquely identified and managed separately using this ID, so much sure that it is indicative of your plugin or theme, similar to the i18n text domain or function prefixes. In the above snippet, we've used `example` as the ID. The second argument is the **absolute** URL to the script that you created in the previous step. Do **not** use the URL to the daemon script provided by Cronarchy!

Remember to make sure that your Composer `autoload.php` file, or all the files in Cronarchy's `src/` directory, have been loaded before calling `Cronarchy::setup()`!

The return value of [`Cronarchy::setup()`] will be your plugin or theme's own `Cronarchy` instance. To finish setting up the client, simply call the `init()` method on the returned instance during the `init` action:

```php
add_action('init', function () {
    $cronarchy = Cronarchy::setup(/* ... */);
    $cronarchy->init();
});
```

# 4. Accessing the instance

You will most likely want to store this instance, so that functions or class methods found elsewhere in your code will be able to access it.

If you are using a [DI container][psr-11], this is very simple to achieve. Simply create a service that calls [`Cronarchy::setup()`] and returns the created instance.

```php
[
    'example/cronarchy' => function(ContainerInterface $c) {
        return Cronarchy::setup(/* ... */);
    }
]

// ...

add_action('init', function () {
    $container->get('example/cronarchy')->init();
});
```

If you prefer or require a function-oriented style of code, a [static variable in a function][static-var] may be used to create the instance only once and cache it.

```php
function example_cronarchy()
{
    static $instance = null;

    if ($instance === null) {
        $instance = Cronarchy::setup(/* ... */);
    }

    return $instance;
}

add_action('init', function () {
    example_cronarchy()->init();
});
```

[static-var]: https://stackoverflow.com/questions/6188994/static-keyword-inside-function
[Composer]: https://getcomposer.org/
[Releases]: https://github.com/RebelCode/cronarchy/releases
[psr-11]: https://www.php-fig.org/psr/psr-11/
[docs]: https://github.com/RebelCode/cronarchy/wiki
[`Cronarchy::setup()`]: https://github.com/RebelCode/cronarchy/blob/develop/src/Cronarchy.php#L96