# CPMR1016 - Summary Missing (nuspec)
## Issue
In the nuspec, there is a `<summary />` element. It was found to be missing or empty in the package. 

## Recommended Solution

Please update the nuspec to include a `<summary />` element that is non-empty. If your nuspec file is missing this field, you should run `choco new testpkg` and look at the output from that (ensure you have the [latest version of Chocolatey](https://chocolatey.org/packages?q=id%3Achocolatey)).

## Reasoning
The summary gives a high level explanation that is a sentence explaining what the software is.