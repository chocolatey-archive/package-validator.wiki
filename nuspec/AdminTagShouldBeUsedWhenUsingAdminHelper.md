
## Issue


**Note**: The search can also hit a false positive if it finds any of the following words in your automation scripts (`ps1`/`psm1`):
* install-chocolateypackage
* start-chocolateyprocessasadmin
* install-chocolateyinstallpackage
* install-chocolateyenvironmentvariable
* install-chocolateyexplorermenuitem
* install-chocolateyfileassociation

## Recommended Solution

Please update _ so that _

## Reasoning

This is done so that folks can filter out packages that are known to require administrative/elevated permissions in cases where folks wouldn't have admin permissions.