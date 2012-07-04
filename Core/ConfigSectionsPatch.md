[[Category:Core::Deprecated]]

[b]Note:[/b] This patch has been removed in favour of using [[ConfigLoadPatch]]

[h3]Migrating[/h3]

Instead of having different sections for one config file, the identical behaviour can be created by changing:

config/adodb.php:
```php

$config['dsn'] = 'mysql://.....';

```

to:

config/adodb.php:
```php

$config['adodb']['dsn'] = 'mysql://.....';

```

This item is still accessable as an array with $config->item('adodb');