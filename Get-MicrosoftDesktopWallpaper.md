---
external help file: WhatsNew.dll-Help.xml
Module Name: WhatsNew
online version: https://github.com/refactorsaurusrex/whats-new/wiki/Export-PSScriptFunctionNames
schema: 2.0.0
---

# Get-MicrosoftDesktopWallpaper

## SYNOPSIS
Downloads [Microsoft desktop wallpaper images](https://support.microsoft.com/en-us/help/17780) in bulk.

## SYNTAX

```
Get-MicrosoftDesktopWallpaper -OutDirectory <String> -Categories <String[]> [<CommonParameters>]
```

## DESCRIPTION
Bulk downloads [Microsoft desktop wallpaper images](https://support.microsoft.com/en-us/help/17780) into the specified local directory. Images are filtered by one or more required categories. 

## EXAMPLES

### Example 1
```powershell
PS C:\> Get-MicrosoftDesktopWallpaper 
	-OutDirectory 'C:\Users\Me\Images\Wallpaper' 
	-Categories Animals,NaturalWonders,Panoramic,PlacesAndLandscapes
```

Downloads wallpaper images from the `Animals`, `NaturalWonders`, `Panoramic`, and `PlacesAndLandscapes` categories to `C:\Users\Me\Images\Wallpaper`.

## PARAMETERS

### -Categories
One more categories of images.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:
Accepted values: Animals, Automotive, Branded, Community, Featured, Games, HolidaysAndSeasons, IllustrativeArt, NaturalWonders, Panoramic, PlacesAndLandscapes, PlantsAndFlowers, PhotographicArt

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -OutDirectory
The local directory where images should be saved.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None

## OUTPUTS

### System.Object
## NOTES

## RELATED LINKS
