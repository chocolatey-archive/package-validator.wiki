# PackageSourceUrl Is Missing
## Issue

In the nuspec, a `<packageSourceUrl />` was not found to exist. This is the url to the chocolatey package repository, not the software (unless they are the same).

## Recommended Solution

Please add `packageSourceUrl`, pointing to the url where the Chocolatey package source resides.

## Reasoning

`packageSourceUrl` allows potential collaborators to easily find your package source so they can provide fixes.