# Requirements
* **PHP** >= 5.4.0
* **WordPress** >= 4.7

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

You will need to set up the entry point for the daemon yourself. This will be the PHP file that Cronarchy will ping directly through an HTTP(S) request.

This script should set up a [`Daemon`] instance and run it. The below is the bare minimum requirement:

```php
use RebelCode\Cronarchy\Daemon;

require __DIR__ . '/../vendor/autoload.php';

$daemon = new Daemon('example', __DIR__);
$daemon->run();
```

The arguments passed to the [`Daemon`] class are:
1. the ID of the Cronarchy instance to use
2. the path to the directory of the entry point script

The second argument should almost always be `__DIR__`, unless you know what you're doing!

# 3. Set up the client

The term "the client" in this section refers to the code in your plugin or theme that is being run normally within WordPress. The client must do three things:

* create a `Cronarchy` instance
* hook into the Cronarchy instance filter and return this instance for the correct ID
* call the daemon runner, which in turn _might_ run the daemon

The easiest way to achieve all three is by using  the [`Cronarchy::setup()`] static method:

```php
$cronarchy = Cronarchy::setup('example', plugin_dir_url(__FILE__) . 'my-daemon.php');
```

> If you wish to construct the `Cronarchy` instance manually (for instance if you wish to have an overridable DI service for it and its dependencies) and hook it in yourself, then we recommend taking a look at the source code for [`Cronarchy::setup()`] to learn how everything should be set up.

The arguments passed to [`Cronarchy::setup()`] are:
1. A unique ID for this instance, which should match the ID given in step 2
2. The **absolute** URL to the daemon script created in step 2

The return value of [`Cronarchy::setup()`] will be your plugin or theme's own `Cronarchy` instance. To finish setting up the client, simply call the `init()` method on the returned instance during the `init` action:

```php
add_action('init', function () {
    $cronarchy = Cronarchy::setup(/* ... */);
    $cronarchy->init();
});
```

[static-var]: https://stackoverflow.com/questions/6188994/static-keyword-inside-function
[Composer]: https://getcomposer.org/
[Releases]: https://github.com/RebelCode/cronarchy/releases
[psr-11]: https://www.php-fig.org/psr/psr-11/
[docs]: https://github.com/RebelCode/cronarchy/wiki
[`Daemon`]: https://github.com/RebelCode/cronarchy/blob/develop/src/Daemon.php
[`Cronarchy::setup()`]: https://github.com/RebelCode/cronarchy/blob/develop/src/Cronarchy.php#L96