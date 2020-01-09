# Package Validation

Here you will find a collection of more information and resources for when things fail validation. A comprehensive set of how items are reviewed is found at https://github.com/chocolatey/choco/wiki/Moderation#requirements

**NOTE**: If you find you are getting flagged for many of these items, you should consider using `choco new` to generate and adapt updated templates that have all of the latest recommendations.

### What is the validator?
The validator is a service that checks the quality of a package based on requirements, guidelines and suggestions for creating packages for Chocolatey’s community feed. We like to think of the validator as unit testing. It is validating that everything is as it should be and meets the minimum requirements for a package on the community feed.

## Requirements
Requirements represent the minimum quality of a package that is acceptable. When a package version has failed requirements, the package version requires fixing and/or response by the maintainer. Provided a Requirement has flagged correctly, it ***must*** be fixed before the package version can be approved. The exact same version should be uploaded during moderation review.

* [[Copyright Character Count Below 4 (nuspec)|CopyrightCharacterCountMinimum]]
* [[Description Missing (nuspec)|DescriptionNotEmpty]]
* [[Install Script Named Incorrectly (package)|InstallScriptNamedCorrectly]]
* [[Do Not Package Internal Files (package)|PackageInternalFilesIncluded]]
* [[LICENSE.txt file missing when binaries included (package)| LicenseFileMissing]]
* [[VERIFICATION.txt file missing when binaries included (package)| VerificationFileMissing]]
* [[License Url Missing / License Acceptance is True (nuspec)|LicenseUrlMissingWhenLicenseAcceptanceTrue]]
* [[Portable Package Uses Program Files (script)|PortablePackageScriptsDoNotUseProgramFiles]]
* [[ProjectUrl Missing (nuspec)|ProjectUrl]]
* [[Script Contains Choco Commands (script)|ScriptsDoNotContainChocoCommands]]
* [[Script Imports Chocolatey Module (script)|ScriptsDoNotContainImportOfChocolateyModule]]
* [[Script Uses Internal Variables (script)|ScriptsDoNotContainInternalVariables]]
* [[Source Control Files Are Packaged (package)|SourceControlInternalFilesIncluded]]
* [[Tags Have Commas (nuspec)|TagsAreSpaceSeparated]]
* [[Uninstall Script Named Incorrectly (script)|UninstallAutomationScriptNamedCorrectly]]
* [[Script Contains Usage of Installation Arguments (script)|ScriptContainsUsageOfInstallationArguments]]
* [[Deprecated Packages Must Have A Dependency (nuspec)|DeprecatedPackagesMustHaveADependency]]
* [[Install Script Shouldn't Call Uninstall Script (script)|InstallScriptShouldntCallUninstallScript]]
* [[Nupsec Contains Templated Values (nuspec)|NuspecDoesNotContainTemplatedValues]]
* [[Nuspec Contains Email (nuspec)|NuspecDoesNotContainEmail]]
* [[Operating System Index Files are packaged (package) |OperatingSystemIndexFilesIncluded]]
* [[Comments Are Not Cleaned Up (script)|CommentsAreNotCleanedUp]]
* [[Tags Missing (nuspec)|TagsNotEmpty]]
* [[Prerelease information shouldn't be included as part of Package Id (nuspec) | PrereleaseVersionAsPartOfPackageId]]
* [[Source Control Ignore Files Are Packaged (package) | SourceControlIgnoreFilesIncluded]]
* [[Description Character Count Above 4000 (nuspec)|DescriptionCharacterCountMaximum]]
* [[Checksum Should Be Used (script) | ChecksumShouldBeUsed]]
* [[Scripts Do Not Download Software From FossHub (script)| ScriptsDoNotDownloadFromFossHub]]
* [[Package Id Does Not End With .config (nuspec)| PackageIdDoesNotEndWithConfig]]
* [[Description Invalid Markdown Heading (nuspec)| DescriptionValidMarkdownHeading]]
* [[Invalid URL (nuspec) | InvalidUrlProvided]]

## Guidelines

Guidelines are strong suggestions that improve the quality of a package version. These are considered something to fix for next time to increase the quality of the package. Over time Guidelines can become Requirements. A package version can be approved without addressing Guideline comments but will reduce the quality of the package.

* [[Description Character Count Below 30 (nuspec)|DescriptionCharacterCountMinimum]]
* [[IconUrl Missing (nuspec)|IconUrlMissing]]
* [[Use of SourceForge (script)|UseOfSourceForge]]
* [[Use of Get-BinRoot (script)|UseOfGetBinRoot]]
* [[Install-BinFile With No Remove-BinFile (script)|InstallScriptWithInstallBinFileNeedsRemove]]
* [[Custom Action In Install With No Uninstall (script)|InstallScriptWithUndoableActionsNeedsUninstallScript]]
* [[LicenseUrl Matches ProjectUrl (script)|LicenseUrlShouldNotMatchProjectUrl]]
* [[LicenseUrl Missing (nuspec)|LicenseUrlMissing]]
* [[PackageSourceUrl Missing (nuspec)|PackageSourceUrlMissing]]
* [[ProjectSourceUrl Matches ProjectUrl (nuspec)|ProjectSourceUrlDoesNotMatchProjectUrl]]
* [[ReleaseNotes Missing (nuspec)|ReleaseNotesNotEmpty]]
* [[Script Is Too Long (script)|ScriptsContainTooManyLines]]
* [[Script Contains Install-ChocolateyDesktopLink (script)|ScriptsDoNotContainDeprecatedInstallChocolateyDesktopLink]]
* [[Script Contains Write-Chocolatey* Method (script)|ScriptsDoNotContainDeprecatedWriteChocolateyMethods]]
* [[Script Contains Start-Process (script)|ScriptsDoNotContainStartProcess]]
* [[Summary Missing (nuspec)|SummaryNotEmpty]]
* [[Tags Contain Chocolatey (nuspec)|TagsDoNotContainChocolatey]]
* [[Title Missing (nuspec)|TitleNotEmpty]]
* [[Title Matches Id (nuspec)|TitleNotSameAsPackageId]]
* [[More Than 3 Installation Scripts (script)|MoreThanMaximumAutomationScripts]]
* [[Dependency With No Version (nuspec)|DependencyWithNoVersion]]
* [[Deprecated Package Title Should Start With [Deprecated] (nuspec)|DeprecatedPackageTitleShouldStartWithDeprecated]]
* [[Nuspec File Should Be UTF-8 (nuspec)|NuspecFileShouldBeUtf8]]
* [[Script Uses Custom Downloaders (script)|ScriptsDoNotUseDownloaders]]
* [[Invalid URL (nuspec) | InvalidUrlProvided]]

## Suggestions
Suggestions are either newly introduced items that will later become Guidelines or items that are don't carry enough weight to become a Guideline. Either way they should be considered. A package version can be approved without addressing Suggestion comments.

* [[Nuspec Enhancements Missing (nuspec)|NuspecEnhancementsMissing]]
* [[Use PNG or SVG for package icons (nuspec) | UsePngOrSvgForPackageIcons]]
* [[Don't Use Get-WmiObject For Finding Installed Packages (script)|DontUseGetWmiObjectForFindingInstalledPackages]]

## Notes
Notes typically flag things for both you and the reviewer to go over. Sometimes this is the use of things that may or may not be necessary given the constraints of what you are trying to do and/or are harder for automation to flag for other reasons. Items found in Notes might be Requirements depending on the context. A package version can be approved without addressing Note comments.

* [[Binaries Included (package)|BinariesIncluded]]
* [[Id Contains "." (nuspec)|PackageIdUsesDots]]
* [[Chocolatey Dependency (nuspec)|ChocolateyDependency]]
* [[Usage of WScript (script)|UsageOfWScript]]
* [[Usage of .CreateShortcut (script)|UsageOfCreateShortcut]]
* [[Usage of Rundll32 (script)|UsageOfRundll32]]
* [[Usage of msiexec (script)|UsageOfMsiexec]]
* [[notSilent tag is being used (nuspec)|notSilentTagIsBeingUsed]]
* [[Author Does Not Match Maintainer (nuspec)|AuthorDoesNotMatchMaintainer]]
* [[Package Id is too long, and doesn't contain dashes (nuspec)|PackageIdTooLongWithNoDashes]]
