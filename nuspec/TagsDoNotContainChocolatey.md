# Tags Contain Chocolatey

## Issue
In the nuspec, there is a `<tag />` element that contains "chocolatey" as one of the tags.

## Recommended Solution

Please update the nuspect to remove the `chocolatey` tag from the list of tags you have in the nuspec.

## Reasoning
The `chocolatey` tag is specifically for things that are about Chocolatey and its framework, not about packages that can be installed with Chocolatey. If the purpose was for packages that are Chocolatey compatible, every package on https://chocolatey.org/packages would contain `chocolatey` for a tag and thus reduce the usefulness of the tag.