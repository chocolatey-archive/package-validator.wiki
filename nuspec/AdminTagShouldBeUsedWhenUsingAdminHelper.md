# Admin Tag Should be Used When Using Administrative Functions in Scripts
## Issue

We detected that the package is using a helper function that requires administrative permissions, but the nuspec is missing the `admin` tag.

**Note**: Starting on February 1, 2016, this will become a requirement for all future package approvals.

**Note**: The search can also hit a false positive if it finds any of the following words in your automation scripts (`ps1`/`psm1`):
* install-chocolateypackage
* start-chocolateyprocessasadmin
* install-chocolateyinstallpackage
* install-chocolateyenvironmentvariable
* install-chocolateyexplorermenuitem
* install-chocolateyfileassociation

## Recommended Solution

Please add the admin tag to the list of tags you have in the nuspec.

### Example

~~~xml
<tags>other tags admin</tags>
~~~

## Reasoning

This is done so that folks can filter out packages that are known to require administrative/elevated permissions in cases where folks wouldn't have admin permissions.
