# ⚠️ THIS PAGE HAS MOVED

# Package Validation

Here you will find a collection of more information and resources for when things fail validation. A comprehensive set of how items are reviewed is found at https://github.com/chocolatey/choco/wiki/Moderation#requirements

**NOTE**: If you find you are getting flagged for many of these items, you should consider using `choco new` to generate and adapt updated templates that have all of the latest recommendations.

### What is the validator?
The validator is a service that checks the quality of a package based on requirements, guidelines and suggestions for creating packages for Chocolatey’s community feed. We like to think of the validator as unit testing. It is validating that everything is as it should be and meets the minimum requirements for a package on the community feed.

## Requirements
Requirements represent the minimum quality of a package that is acceptable. When a package version has failed requirements, the package version requires fixing and/or response by the maintainer. Provided a Requirement has flagged correctly, it ***must*** be fixed before the package version can be approved. The exact same version should be uploaded during moderation review.

* [[CPMR0001 - Copyright Character Count Below 4 (nuspec)|CopyrightCharacterCountMinimum]]
* [[CPMR0002 - Description Missing (nuspec)|DescriptionNotEmpty]]
* [[CPMR0003 - Install Script Named Incorrectly (package)|InstallScriptNamedCorrectly]]
* [[CPMR0004 - Do Not Package Internal Files (package)|PackageInternalFilesIncluded]]
* [[CPMR0005 - LICENSE.txt file missing when binaries included (package)| LicenseFileMissing]]
* [[CPMR0006 - VERIFICATION.txt file missing when binaries included (package)| VerificationFileMissing]]
* [[CPMR0007 - License Url Missing / License Acceptance is True (nuspec)|LicenseUrlMissingWhenLicenseAcceptanceTrue]]
* [[CPMR0008 - Portable Package Uses Program Files (script)|PortablePackageScriptsDoNotUseProgramFiles]]
* [[CPMR0009 - ProjectUrl Missing (nuspec)|ProjectUrl]]
* [[CPMR0010 - Script Contains Choco Commands (script)|ScriptsDoNotContainChocoCommands]]
* [[CPMR0011 - Script Imports Chocolatey Module (script)|ScriptsDoNotContainImportOfChocolateyModule]]
* [[CPMR0012 - Script Uses Internal Variables (script)|ScriptsDoNotContainInternalVariables]]
* [[CPMR0013 - Source Control Files Are Packaged (package)|SourceControlInternalFilesIncluded]]
* [[CPMR0014 - Tags Have Commas (nuspec)|TagsAreSpaceSeparated]]
* [[CPMR0015 - Uninstall Script Named Incorrectly (script)|UninstallAutomationScriptNamedCorrectly]]
* [[CPMR0016 - Script Contains Usage of Installation Arguments (script)|ScriptContainsUsageOfInstallationArguments]]
* [[CPMR0017 - Deprecated Packages Must Have A Dependency (nuspec)|DeprecatedPackagesMustHaveADependency]]
* [[CPMR0018 - Install Script Shouldn't Call Uninstall Script (script)|InstallScriptShouldntCallUninstallScript]]
* [[CPMR0019 - Nupsec Contains Templated Values (nuspec)|NuspecDoesNotContainTemplatedValues]]
* [[CPMR0020 - Nuspec Contains Email (nuspec)|NuspecDoesNotContainEmail]]
* [[CPMR0021 - Operating System Index Files are packaged (package) |OperatingSystemIndexFilesIncluded]]
* [[CPMR0022 - Comments Are Not Cleaned Up (script)|CommentsAreNotCleanedUp]]
* [[CPMR0023 - Tags Missing (nuspec)|TagsNotEmpty]]
* [[CPMR0024 - Prerelease information shouldn't be included as part of Package Id (nuspec) | PrereleaseVersionAsPartOfPackageId]]
* [[CPMR0025 - Source Control Ignore Files Are Packaged (package) | SourceControlIgnoreFilesIncluded]]
* [[CPMR0026 - Description Character Count Above 4000 (nuspec)|DescriptionCharacterCountMaximum]]
* [[CPMR0027 - Checksum Should Be Used (script) | ChecksumShouldBeUsed]]
* [[CPMR0028 - Scripts Do Not Download Software From FossHub (script)| ScriptsDoNotDownloadFromFossHub]]
* [[CPMR0029 - Package Id Does Not End With .config (nuspec)| PackageIdDoesNotEndWithConfig]]
* [[CPMR0030 - Description Contains Invalid Markdown Heading (nuspec)| DescriptionValidMarkdownHeading]]
* [[CPMR0031 - Invalid URL (nuspec) | InvalidUrlProvidedRequirement]]

## Guidelines

Guidelines are strong suggestions that improve the quality of a package version. These are considered something to fix for next time to increase the quality of the package. Over time Guidelines can become Requirements. A package version can be approved without addressing Guideline comments but will reduce the quality of the package.

* [[CPMR0032 - Description Character Count Below 30 (nuspec)|DescriptionCharacterCountMinimum]]
* [[CPMR0033 - IconUrl Missing (nuspec)|IconUrlMissing]]
* [[CPMR0034 - Use of SourceForge (script)|UseOfSourceForge]]
* [[CPMR0035 - Use of Get-BinRoot (script)|UseOfGetBinRoot]]
* [[CPMR0036 - Install-BinFile With No Remove-BinFile (script)|InstallScriptWithInstallBinFileNeedsRemove]]
* [[CPMR0037 - Custom Action In Install With No Uninstall (script)|InstallScriptWithUndoableActionsNeedsUninstallScript]]
* [[CPMR0038 - LicenseUrl Matches ProjectUrl (script)|LicenseUrlShouldNotMatchProjectUrl]]
* [[CPMR0039 - LicenseUrl Missing (nuspec)|LicenseUrlMissing]]
* [[CPMR0040 - PackageSourceUrl Missing (nuspec)|PackageSourceUrlMissing]]
* [[CPMR0041 - ProjectSourceUrl Matches ProjectUrl (nuspec)|ProjectSourceUrlDoesNotMatchProjectUrl]]
* [[CPMR0042 - ReleaseNotes Missing (nuspec)|ReleaseNotesNotEmpty]]
* [[CPMR0043 - Script Is Too Long (script)|ScriptsContainTooManyLines]]
* [[CPMR0044 - Script Contains Install-ChocolateyDesktopLink (script)|ScriptsDoNotContainDeprecatedInstallChocolateyDesktopLink]]
* [[CPMR0045 - Script Contains Write-Chocolatey* Method (script)|ScriptsDoNotContainDeprecatedWriteChocolateyMethods]]
* [[CPMR0046 - Script Contains Start-Process (script)|ScriptsDoNotContainStartProcess]]
* [[CPMR0047 - Summary Missing (nuspec)|SummaryNotEmpty]]
* [[CPMR0048 - Tags Contain Chocolatey (nuspec)|TagsDoNotContainChocolatey]]
* [[CPMR0049 - Title Missing (nuspec)|TitleNotEmpty]]
* [[CPMR0050 - Title Matches Id (nuspec)|TitleNotSameAsPackageId]]
* [[CPMR0051 - More Than 3 Installation Scripts (script)|MoreThanMaximumAutomationScripts]]
* [[CPMR0052 - Dependency With No Version (nuspec)|DependencyWithNoVersion]]
* [[CPMR0053 - Deprecated Package Title Should Start With [Deprecated] (nuspec)|DeprecatedPackageTitleShouldStartWithDeprecated]]
* [[CPMR0054 - Nuspec File Should Be UTF-8 (nuspec)|NuspecFileShouldBeUtf8]]
* [[CPMR0055 - Script Uses Custom Downloaders (script)|ScriptsDoNotUseDownloaders]]
* [[CPMR0056 - Invalid URL (nuspec) | InvalidUrlProvidedGuideline]]

## Suggestions
Suggestions are either newly introduced items that will later become Guidelines or items that are don't carry enough weight to become a Guideline. Either way they should be considered. A package version can be approved without addressing Suggestion comments.

* [[CPMR0057 - Nuspec Enhancements Missing (nuspec)|NuspecEnhancementsMissing]]
* [[CPMR0058 - Use PNG or SVG for package icons (nuspec) | UsePngOrSvgForPackageIcons]]
* [[CPMR0059 - Don't Use Get-WmiObject For Finding Installed Packages (script)|DontUseGetWmiObjectForFindingInstalledPackages]]

## Notes
Notes typically flag things for both you and the reviewer to go over. Sometimes this is the use of things that may or may not be necessary given the constraints of what you are trying to do and/or are harder for automation to flag for other reasons. Items found in Notes might be Requirements depending on the context. A package version can be approved without addressing Note comments.

* [[CPMR0060 - Binaries Included (package)|BinariesIncluded]]
* [[CPMR0061 - Id Contains "." (nuspec)|PackageIdUsesDots]]
* [[CPMR0062 - Chocolatey Dependency (nuspec)|ChocolateyDependency]]
* [[CPMR0063 - Usage of WScript (script)|UsageOfWScript]]
* [[CPMR0064 - Usage of .CreateShortcut (script)|UsageOfCreateShortcut]]
* [[CPMR0065 - Usage of Rundll32 (script)|UsageOfRundll32]]
* [[CPMR0066 - Usage of msiexec (script)|UsageOfMsiexec]]
* [[CPMR0067 - notSilent tag is being used (nuspec)|notSilentTagIsBeingUsed]]
* [[CPMR0068 - Author Does Not Match Maintainer (nuspec)|AuthorDoesNotMatchMaintainer]]
* [[CPMR0069 - Package Id is too long, and doesn't contain dashes (nuspec)|PackageIdTooLongWithNoDashes]]
* [[CPMR0070 - Package Id uses underscores (nuspec)|PackageIdUsesUnderscores]]
