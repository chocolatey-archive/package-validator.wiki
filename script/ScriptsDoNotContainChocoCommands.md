# Stub

**NOTE**: This page is a stub that has not yet been filled out. If you have questions about this issue, please ask in the review or reach out on [Gitter](https://gitter.im/chocolatey/chocolatey.org)

## Issue

In automation scripts (`.ps1`/`.psm1`), the package has used a chocolatey command that should not be used. Rather a dependency should be taken on a package.

 * cinst
 * choco install
 * choco upgrade

**Note**: The search can also hit a false positive if it finds any of the above words in the package's automation scripts.

## Recommended Solution

Please add dependencies to the nuspec. 

## Reasoning
Calling Chocolatey commands when running Chocolatey is considered an anti-pattern, and it hides dependency required for other packages, which should be expressed.