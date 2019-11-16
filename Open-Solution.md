---
external help file: OpenSolution-help.xml
Module Name: WhatsNew
schema: 2.0.0
---

# Open-Solution

## SYNOPSIS
Finds the first `.sln` file contained in the current directory at any level and opens it in the default editor.

## SYNTAX

```
Open-Solution [[-RootDirectory] <String>] [<CommonParameters>]
```

## DESCRIPTION
Why much around with Windows Explorer, hunting and pecking for the `.sln` file you want to open? With this function, all you have to do is type three little letters `sln` from your PowerShell terminal and you're done. 

## EXAMPLES

### Example 1
```powershell
PS C:\> git clone https://github.com/refactorsaurusrex/whats-new.git
PS C:\> cd .\whats-new; sln

# Boom! WhatsNew is opened in Visual Studio.
```

## PARAMETERS

### -RootDirectory
The directory to recursively search for Visual Studio solution files. Defaults to the current directory.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 0
Default value: $PWD
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS

[Open-Solution](https://github.com/refactorsaurusrex/whats-new/wiki/Open-Solution)

