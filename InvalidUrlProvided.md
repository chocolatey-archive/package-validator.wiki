# CPMR0031 - Invalid URL Provided

## Issue

In the nuspec, one of the URLs provided is invalid. Usually this means that the URL does not actually go to a website.

Depending on which nuspec element is being validated, failing this rule will either be a Requirement (needs to be fixed) or a Guideline (would be good if it could be fixed).

* bugTrackerUrl - Requirement
* description - Guideline
* docsUrl - Requirement
* iconUrl - Requirement
* licenseUrl - Requirement
* mailingListUrl - Requirement
* packageSourceUrl - Requirement
* projectSourceUrl - Requirement
* projectUrl - Requirement
* releaseNotes - Guideline
* wikiUrl - Requirement

**NOTE:**

Within the Description and ReleaseNotes elements, all URL's contained within them will be validated.

## Recommended Solution

Please update the incorrect field(s) so that it results in a valid URL.

## Reasoning

We expect that the URLs actually go to an existing URL

## Troubleshooting

We have worked through a number of issues where valid URL were actually being flagged as invalid.  If you believe that a valid URL within your nuspec file is being flagged as invalid, please reply on the package moderation page, and a moderator can help investigate.
