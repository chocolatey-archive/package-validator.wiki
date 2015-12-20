# Script Should Not Contain InstallArguments
## Issue

In an automation script (`.ps1`/`.psm1`), the use of `chocolateyInstallArguments` was found. 

## Recommended Solution

The package should instead use package parameters - see [[How to Parse Package Parameters|https://github.com/chocolatey/choco/wiki/How-To-Parse-PackageParameters-Argument]] and an example package to review for how to add information to the description would be the [[Git package|https://chocolatey.org/packages/git]].

## Reasoning
