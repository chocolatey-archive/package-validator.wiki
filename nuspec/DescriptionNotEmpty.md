# CPMR0002 - Description Missing (nuspec)
## Issue
In the nuspec, there is a `<description />` element. It was found to be missing or empty in the package. 

## Recommended Solution

Please update the nuspec to include a `<description />` element that is non-empty. If your nuspec file is missing this field, you should run `choco new testpkg` and look at the output from that (ensure you have the [latest version of Chocolatey](https://chocolatey.org/packages?q=id%3Achocolatey)).

## Reasoning
The description explains the underlying software. Without any information, folks may not know what they are installing.