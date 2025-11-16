# Compiler Object Interaction

The `Valvoid\Maze\Compiler\Compiler` object provides methods to manage 
and inspect the compiled router state.

Typical usage:

```php
use Valvoid\Box\Box;
use Valvoid\Maze\Compiler\Compiler;

$box = new Box;
$compiler = $box->get(Compiler::class);
```

## Cache Method

Builds and stores the optimized route and configuration files in the 
cache directory.

```php
$compiler->cache();
```

## Clear Method

Removes all compiled cache files.

```php
$compiler->clear();
```

## Routes Method

Returns compiled routes.

```php
$compiler->getRoutes()
```

## Config Method

Returns compiled config.

```php
$compiler->getConfig();
```