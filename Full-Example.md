```
plugins/
├── example/
│   ├── includes/
.   │   ├── cronarchy-config.php
.   │   └── daemon.php
.   ├── vendor/
    │   ├── autoload.php
    │   ...
    └── example.php
```

_example/example.php_
```php
use RebelCode\Cronarchy\Cronarchy;

define('EXAMPLE_DIR', __DIR__);
define('EXAMPLE_URL', plugin_dir_url(__FILE__)

require __DIR__ . '/vendor/autoload.php';
require __DIR__ . '/includes/cronarchy-config.php';

function getExampleCronarchyInstance() {
    static $instance = null;

    if ($instance === null) {
        $instance = Cronarchy::setup(EXAMPLE_CRONARCHY_ID, EXAMPLE_CRONARCHY_DAEMON_URL);
    }

    return $instance;
}

add_action('init', function () {
    return getExampleCronarchyInstance()->init();
});

// ...
getExampleCronarchyInstance()->getManager()->scheduleJob(new Job(/*...*/));
```

_example/includes/cronarchy-config.php_
```php
define('EXAMPLE_CRONARCHY_ID', 'example');
define('EXAMPLE_CRONARCHY_DAEMON_URL', EXAMPLE_URL . 'includes/cronarchy-daemon.php');
```

_example/includes/cronarchy-daemon.php_
```php
use RebelCode\Cronarchy\Daemon;

require __DIR__ . '/../vendor/autoload.php';
require __DIR__ . '/includes/cronarchy-config.php';

$daemon = new Daemon('example', __DIR__);
$daemon->run();
```