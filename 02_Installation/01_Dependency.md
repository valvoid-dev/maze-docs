# Dependency Installation

## Required Environment

Maze requires at least PHP `8.2.0` to run and the [Fusion](https://valvoid.com/registry/packages/1/fusion-php-package-manager) PHP package manager to be built as a dependency package into your project.

## Production Metadata Structure

Add the dependency source to your structure in `fusion.json` as follows:

```json
{
    "structure": {
        "/dependencies": "valvoid.com/valvoid/maze/1.1.0"
    }
}
```