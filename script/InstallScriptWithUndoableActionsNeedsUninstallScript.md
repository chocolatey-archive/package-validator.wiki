# Stub

**NOTE**: This page is a stub that has not yet been filled out. If you have questions about this issue, please ask in the review or reach out on [Gitter](https://gitter.im/chocolatey/chocolatey.org)

## Issue

In an automation scripts (`.ps1`/`.psm1`), the package has used one of the following:
 * Install-ChocolateyPath
 * Install-ChocolateyEnvironmentVariable
 * Install-ChocolateyExplorerMenuItem
 * Install-ChocolateyShortcut
 * Install-ChocolateyFileAssociation
 * Install-BinFile / Generate-BinFile / Add-BinFile

**Note**: The search can also hit a false positive if it finds any of the above words in the package's automation scripts.

## Recommended Solution

Please update _ so that _

## Reasoning
