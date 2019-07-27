# Add-MajorVersionTag
Finds the most recent git tag in the current repository in the form of `v0.0.0`, increments the major version number according to [semantic versioning rules](https://semver.org/), and adds a new annotated git tag with the updated version number.

# Add-MinorVersionTag
Finds the most recent git tag in the current repository in the form of `v0.0.0`, increments the minor version number according to [semantic versioning rules](https://semver.org/), and adds a new annotated git tag with the updated version number.

# Add-PatchVersionTag
Finds the most recent git tag in the current repository in the form of `v0.0.0`, increments the patch version number according to [semantic versioning rules](https://semver.org/), and adds a new annotated git tag with the updated version number.

# New-VersionTag
Add a new annotated git tag with the specified version number.

# Open-Solution
Finds the first `.sln` file in the current working directory and opens in using the default editor. Searches recursively. 

# Remove-LocalBranches
Removes all merged, non-master branches from your local git repository. Use `-Force` to remove all non-master branches, regardless of merge status.

# Remove-ModuleManifestComments
Removes all comments from PowerShell module manifests. The end result is a file that's less cluttered and easier to read. Examine the [build.ps1](https://github.com/refactorsaurusrex/whats-new/blob/master/build.ps1) file in this repository for example usage.  

# Export-BinaryCmdletAliases
Returns a simple list of all cmdlet aliases contained in a binary PowerShell cmdlet. Examine the [build.ps1](https://github.com/refactorsaurusrex/whats-new/blob/master/build.ps1) file in this repository for example usage.

# Export-BinaryCmdletNames
Returns a simple list of all cmdlet names contained in a binary PowerShell cmdlet. Examine the [build.ps1](https://github.com/refactorsaurusrex/whats-new/blob/master/build.ps1) file in this repository for example usage.

# Export-PSScriptAliases
Returns a simple list of all aliases contained in a particular PowerShell script. Examine the [build.ps1](https://github.com/refactorsaurusrex/whats-new/blob/master/build.ps1) file in this repository for example usage.

# Export-PSScriptFunctionNames
Returns a simple list of all function names contained in a particular PowerShell script. Examine the [build.ps1](https://github.com/refactorsaurusrex/whats-new/blob/master/build.ps1) file in this repository for example usage.