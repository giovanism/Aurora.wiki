# Initial findings

https://travis-ci.org/GnarledHarpy06/Aurora/jobs/185051472

Status: Red

## File types

Which file extensions did you enable linting, and which bears were used?

| Ext.  | Bears used
| ----- | -----------
| .*	| InvalidLinkBear, coalaBear, FilenameBear
| .cs	| CSharpLintBear, SpaceConsistencyBear, CPDBear
| .cpp	| CPPCleanBear, CPPCheckBear, CPDBear, GNUIndentBear, ClangComplexityBear
| .c	| CSecurityBear, GNUIndentBear, ClangComplexityBear
| .py	| PycodestyleBear
| .json	| LineLengthBear, SpaceConsistencyBear, KeywordBear, JSONFormatBear
| .yml	| LineLengthBear, SpaceConsistencyBear, KeywordBear, YAMLLintBear
| .xml	| XMLBear, LineLengthBear, SpaceConsistencyBear, KeywordBear
| .md	| KeywordBear, LineLengthBear, SpaceConsistencyBear, MarkdownBear
	
Which file types are not supported? none

Which file types had errors? Every file types as mentioned above

## Errors

### FilenameBear
```
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
|----|    | a/Project-Aurora/Pointers/RocketLeague.json
|    |++++| b/Project-Aurora/Pointers/rocket_league.json
[INFO][03:44:46] Applied 'ShowPatchAction' on 'Project-Aurora/Pointers/RocketLeague.json' from 'FilenameBear'.
```
Other Filename that does not follow snake naming-convention.
```
| a/Project-Aurora/Settings/KeyboardLayoutManager.cs
| a/Project-Aurora/Profiles/XCOM/Control_XCOM.xaml.cs
| a/Project-Aurora/Profiles/CSGO/CSGOProfileManager.cs
| a/Project-Aurora/Profiles/Payday 2/GSI/Nodes/WeaponsNode.cs
| a/Project-Aurora/Devices/Corsair/CorsairDevice.cs
| a/Project-Aurora/EffectsEngine/Functions/EffectPoint.cs
| a/Project-Aurora/Profiles/Magic_Duels_2012/MagicDuels2012ProfileManager.cs
```

and many more ...

### InvalidLinkBear
```
Project-Aurora/Themes/MetroDark/Theme.Colors.xaml
|   1| <ResourceDictionary•xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"•xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"•xmlns:d="http://schemas.microsoft.com/expression/blend/2008"•xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"•xmlns:vsm•="clr-namespace:System.Windows;assembly=PresentationFramework"•mc:Ignorable="d">
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to http://schemas.microsoft.com/winfx/2006/xaml/presentation (HTTP Error: 404)
[WARNING][03:44:47] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.
```
```
Other broken link :
| http://schemas.microsoft.com/winfx/2006/xaml
| http://schemas.openxmlformats.org/markup-compatibility/2006
| http://schemas.microsoft.com/expression/blend/2008
| http://schemas.xceed.com/wpf/xaml/toolkit
| http://schemas.ncore.com/wpf/xaml/colorbox
| http://schemas.codeplex.com/elysium/params
| http://www.hardcodet.net/taskbar
| https://www.microsoft.com/en-us/download/details.aspx?id=48145
```

### CPPCleanBear and GNUIndentBear
```
Aurora-LeagueLogiLEDWrapper/stdafx.h
|   8| #include•"targetver.h"
|    | [NORMAL] CPPCleanBear:
|    | 'targetver.h' does not need to be #included
|    | [NORMAL] GNUIndentBear:
|    | Indentation can be improved.
|----|    | /app/Aurora-LogiLEDWrapper/Aurora-LogiLEDWrapper.cpp
|    |++++| /app/Aurora-LogiLEDWrapper/Aurora-LogiLEDWrapper.cpp
|   2|   2| //
|   3|   3| 
|   4|   4| #include "stdafx.h"
|   5|    |-
|   6|    |-
[INFO][03:45:02] Applied 'ShowPatchAction' on 'Aurora-LogiLEDWrapper/Aurora-LogiLEDWrapper.cpp' from 'GNUIndentBear'.
```

### PycodestyleBear
```
Script Examples/example_py_script.py
|   6| from•Aurora•import•Global
|    | [NORMAL] PycodestyleBear (E402):
|    | E402 module level import not at top of file'
```

and many more ...


### MarkdownBear
```
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
|   1|   1| # Aurora - Unified Lighting Effects
|    |   2|+
|   2|   3| ![Aurora Logo](https://dl.dropboxusercontent.com/u/30675690/Aurora/aurora_logo_256x256.png)
|   3|   4| 
[INFO][03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.|   4|   5| [Link to Aurora's webpage, includes some demos and changelogs](http://aurora.lastbullet.net)
```

and many more in /app/README.md

### LineLengthBear
```
README.md
|   2| ![Aurora•Logo](https://dl.dropboxusercontent.com/u/30675690/Aurora/aurora_logo_256x256.png)
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (91 > 79)
```

and many more on README.md

# Manual lint removal results
https://travis-ci.org/GnarledHarpy06/Aurora/builds/186565352

https://clbin.com/GceCu

Status: Green

## File types
Which file types did you succeed to lint (clean)? .h, .cpp, .cs, .py, .md, .json, .XAML, .YML

Which file types still have errors? none

Which bears still report errors? none

## Analysis
It's just weird that there is no option to set this off in `GNUIndentBear`.
```
| 143|    |-	FN_DECLSPEC LFX_RESULT STDCALL LFX_GetNumDevices(unsigned int* const);
|    | 143|+	FN_DECLSPEC LFX_RESULT STDCALL LFX_GetNumDevices (unsigned int *const);
```

Both `CPPCleanBear` and `CSharpLintBear` fail to reference other file in the same project. See [coala/coala-bears#1185](https://github.com/coala/coala-bears/issues/1185)
```
Aurora-LightFXWrapper/dllmain.cpp
|  24| BOOL•APIENTRY•DllMain(HMODULE•hModule,
|    | [NORMAL] CPPCleanBear:
|    | 'DllMain' not found in any directly #included header
```
```
Project-Aurora/Profiles/Generic_Application/GenericApplicationSettings.cs
|   1| usingâ€¢Aurora.Settings;
|    | [MAJOR] CSharpLintBear:
|    | The type or namespace name `Settings' does not exist in the namespace `Aurora'. Are you missing an assembly reference?
```
Here `Pycodestylebear` will show `E128 continuation line under-indented for visual indent'` even if the previous line is a comment. Comment's coherence should be preserved.
```
|  57|  57|      def SendColorToDevice(self, color, forced):
|  58|  58|          # Check if device's current color is the same,
|  59|  59|          # no need to update if they are the same 
|    |  60| +        # NOTE: Do not have any logging during color set for performance 
|    |  61| +        #       reasons. Only use logging for debugging
|  60|  62|          if not self.CompareColors(color, self.device_color) or forced:
|  61|    | -            # NOTE: Do not have any logging during color set for performance
|  62|    | -            #       reasons. Only use logging for debugging
|  63|  63|              Global.logger.LogLine("[PY Script] Sent a color, "
|  64|  64|                  + str(color) + " to the device")
|  65|  65|
```
`JSONFormatBear` also give error message just because the file uses utf-8 BOM. See [coala/coala-bears#1205](https://github.com/coala/coala-bears/issues/1205)
```
Project-Aurora/kb_layouts/Corsair/layout.intl.json
|    | [NORMAL] JSONFormatBear:
|    | This file does not contain parsable JSON. 'Unexpected UTF-8 BOM (decode using utf-8-sig): line 1 column 1 (char 0)'
```
## Error log