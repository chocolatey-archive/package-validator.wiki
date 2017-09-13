# Verification File Is Missing
## Issue
In the package, you have included binaries but have not given moderators and the community a way to verify the files are legitimate.

## Recommended Solution
Please add the a file named VERIFICATION.txt. You can see the format for that file if you call `choco new test` (upgrade to the latest version of Chocolatey first) and look at the generated file in `test\tools\VERFICATION.txt`

This check also looks for `VERIFICATION` and `VERIFICATION.md`. Casing doesn't matter for validation.

## Reasoning
If you include binaries in the package, even if you are the software vendor, you need to include a VERIFICATION.txt file. This allows moderators and the community build trust in using the package. A verification file tells folks how to verify the files are legitimate, whether specific instructions on verification with the official location, or with a notice that you are the software vendor.
