A `task` can use multiple data sources for custom behavior<br>
For example, create a dataset with values from 3 sources

#### YAML Configuration

```yaml
task:
    type: custom/test
```

#### PHP Class

```php
namespace Stratis\Component\Migrator\Task\Custom;

use Stratis\Component\Migrator\Configuration;
use Stratis\Component\Migrator\Task\DefaultTask;

/**
 * Class TestTask
 * @package Stratis\Component\Migrator\Task\Custom
 */
class TestTask extends DefaultTask
{
    /**
     * TestTask constructor.
     * @param Configuration $config
     */
    public function main(Configuration $config)
    {
        parent::__construct($config);
    }
}
```