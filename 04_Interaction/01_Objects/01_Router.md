# Router Object Interaction

The `Valvoid\Maze\Maze` object is the runtime entry point of the router.
It resolves the incoming request against the defined routes and provides 
access to the matched route and its data.

Typical usage:

```php
use Valvoid\Box\Box;
use Valvoid\Maze\Maze;

$box = new Box;
$maze = $box->get(Maze::class);
```

## Route Method

The Maze object provides access to the resolved route of the current 
request:

```php
$route = $maze->getRoute();
```

## Route Object Methods

```php
$route->getStatusCode();
```
Returns the status code of the matched route:
- `200` if a route matched
- `404` if no route matched
- `405` if the method is not allowed

```php
$route->getEntry();
```

Returns entry.

```php
$route->getArguments();
```

Returns extracted parameters.

> If the status code is `404` or `405`, both `getEntry()` and 
> `getArguments()` return `null`.