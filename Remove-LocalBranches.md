---
external help file: RemoveLocalBranches-help.xml
Module Name: WhatsNew
schema: 2.0.0
---

# Remove-LocalBranches

## SYNOPSIS
Deletes all local git branches - except for master - from the current respository.

## SYNTAX

```
Remove-LocalBranches [-Force]
```

## DESCRIPTION
Removes all merged, non-master branches from your local git repository. Use `-Force` to remove all non-master branches, regardless of merge status.

## EXAMPLES

### Example 1
```powershell
PS C:\> Remove-LocalBranches -F
```

All branches are removed, leaving only master.

## PARAMETERS

### -Force
Deletes all braches regardless of merge status.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS

[https://github.com/refactorsaurusrex/whats-new/wiki/Cmdlet-and-Function-Overview#remove-localbranches](https://github.com/refactorsaurusrex/whats-new/wiki/Cmdlet-and-Function-Overview#remove-localbranches)

