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
```
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
|----|    | a/Project-Aurora/Pointers/RocketLeague.json
|    |++++| b/Project-Aurora/Pointers/rocket_league.json
[INFO][03:44:46] Applied 'ShowPatchAction' on 'Project-Aurora/Pointers/RocketLeague.json' from 'FilenameBear'.
```
```
|----|    | a/Project-Aurora/Settings/KeyboardLayoutManager.cs
|----|    | a/Project-Aurora/Profiles/XCOM/Control_XCOM.xaml.cs
|----|    | a/Project-Aurora/Profiles/CSGO/CSGOProfileManager.cs
|----|    | a/Project-Aurora/Profiles/Payday 2/GSI/Nodes/WeaponsNode.cs
|----|    | a/Project-Aurora/Devices/Corsair/CorsairDevice.cs
|----|    | a/Project-Aurora/EffectsEngine/Functions/EffectPoint.cs
|----|    | a/Project-Aurora/Profiles/Magic_Duels_2012/MagicDuels2012ProfileManager.cs
|----|    | ...
```

```
Project-Aurora/Themes/MetroDark/Theme.Colors.xaml
|   1| <ResourceDictionary•xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"•xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"•xmlns:d="http://schemas.microsoft.com/expression/blend/2008"•xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"•xmlns:vsm•="clr-namespace:System.Windows;assembly=PresentationFramework"•mc:Ignorable="d">
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to http://schemas.microsoft.com/winfx/2006/xaml/presentation (HTTP Error: 404)
[WARNING][03:44:47] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.
```
```
Project-Aurora/Controls/EditorResources/ResizeDecorator.xaml
|   2| ••••••••••••••••••••xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to http://schemas.microsoft.com/winfx/2006/xaml (HTTP Error: 404)
```
```
Other broken link :
| http://schemas.openxmlformats.org/markup-compatibility/2006
| http://schemas.microsoft.com/expression/blend/2008
| http://schemas.xceed.com/wpf/xaml/toolkit
| http://schemas.ncore.com/wpf/xaml/colorbox
| http://schemas.codeplex.com/elysium/params
| http://www.hardcodet.net/taskbar
| https://www.microsoft.com/en-us/download/details.aspx?id=48145
```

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
|    | [NORMAL] GNUIndentBear:
|    | Indentation can be improved.
|----|    | /app/Aurora-LogiLEDWrapper/dllmain.h
|    |++++| /app/Aurora-LogiLEDWrapper/dllmain.h
|   1|    |-#pragma once
|    |   1|+#pragma once
[INFO][03:45:02] Applied 'ShowPatchAction' on 'Aurora-LogiLEDWrapper/dllmain.h' from 'GNUIndentBear'.
[WARNING][03:45:02] Selected default action 'ShowPatchAction' for bear 'CPPCleanBear' is not applicable. Action not applied.
|    | [NORMAL] GNUIndentBear:
|    | Indentation can be improved.
|----|    | /app/Aurora-LightFXWrapper/Aurora-LightFXWrapper.cpp
|    |++++| /app/Aurora-LightFXWrapper/Aurora-LightFXWrapper.cpp
|   4|   4| #include "stdafx.h"
|   5|   5| #include "Aurora-LightFXWrapper.h"
|   6|   6| 
|   7|    |-
|   8|   7| // This is an example of an exported variable
|   9|    |-AURORALIGHTFXWRAPPER_API int nAuroraLightFXWrapper=0;
|    |   8|+AURORALIGHTFXWRAPPER_API int nAuroraLightFXWrapper = 0;
|  10|   9| 
|  11|  10| // This is an example of an exported function.
|  12|  11| AURORALIGHTFXWRAPPER_API int fnAuroraLightFXWrapper(void)
[INFO][03:45:02] Applied 'ShowPatchAction' on 'Aurora-LightFXWrapper/Aurora-LightFXWrapper.cpp' from 'GNUIndentBear'.
|    | [NORMAL] GNUIndentBear:
|    | Indentation can be improved.
|----|    | /app/Aurora-LightFXWrapper/Aurora-LightFXWrapper.cpp
|    |++++| /app/Aurora-LightFXWrapper/Aurora-LightFXWrapper.cpp
|   9|   9| AURORALIGHTFXWRAPPER_API int nAuroraLightFXWrapper=0;
|  10|  10| 
|  11|  11| // This is an example of an exported function.
|  12|    |-AURORALIGHTFXWRAPPER_API int fnAuroraLightFXWrapper(void)
|    |  12|+AURORALIGHTFXWRAPPER_API int
|    |  13|+fnAuroraLightFXWrapper (void)
|  13|  14| {
|  14|  15|     return 42;
|  15|  16| }
[INFO][03:45:02] Applied 'ShowPatchAction' on 'Aurora-LightFXWrapper/Aurora-LightFXWrapper.cpp' from 'GNUIndentBear'.
|    | [NORMAL] GNUIndentBear:
|    | Indentation can be improved.
|----|    | /app/Aurora-LightFXWrapper/Aurora-LightFXWrapper.cpp
|    |++++| /app/Aurora-LightFXWrapper/Aurora-LightFXWrapper.cpp
|  16|  16| 
|  17|  17| // This is the constructor of a class that has been exported.
|  18|  18| // see Aurora-LightFXWrapper.h for the class definition
|  19|    |-CAuroraLightFXWrapper::CAuroraLightFXWrapper()
|    |  19|+CAuroraLightFXWrapper::CAuroraLightFXWrapper ()
|  20|  20| {
|  21|  21|     return;
|  22|  22| }
[INFO][03:45:02] Applied 'ShowPatchAction' on 'Aurora-LightFXWrapper/Aurora-LightFXWrapper.cpp' from 'GNUIndentBear'.
```

```
Script Examples/example_py_script.py
|   6| from•Aurora•import•Global
|    | [NORMAL] PycodestyleBear (E402):
|    | E402 module level import not at top of file'
```
```
Script Examples/example_py_script.py
|   7| from•Aurora.Settings•import•KeySequence
|    | [NORMAL] PycodestyleBear (E402):
|    | E402 module level import not at top of file'
```
```
Script Examples/example_py_script.py
|   8| from•Aurora.Devices•import•DeviceKeys
|    | [NORMAL] PycodestyleBear (E402):
|    | E402 module level import not at top of file'
```
```
Script Examples/example_py_script.py
|   9| from•Aurora.EffectsEngine•import•EffectLayer
|    | [NORMAL] PycodestyleBear (E402):
|    | E402 module level import not at top of file'
```
```
Script Examples/example_py_script.py
|  10| from•System.Drawing•import•Color
|    | [NORMAL] PycodestyleBear (E402):
|    | E402 module level import not at top of file'
```
```
Script Examples/example_py_script.py
|  11| import•System
|    | [NORMAL] PycodestyleBear (E402):
|    | E402 module level import not at top of file'
```
```
Script Examples/example_py_script.py
|  15| class•main():
|    | [NORMAL] PycodestyleBear (E302):
|    | E302 expected 2 blank lines, found 1'
```
```
|...
```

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
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
|   2|   2| ![Aurora Logo](https://dl.dropboxusercontent.com/u/30675690/Aurora/aurora_logo_256x256.png)
|   3|   3| 
|   4|   4| [Link to Aurora's webpage, includes some demos and changelogs](http://aurora.lastbullet.net)
|   5|    |-
|   6|   5| 
|   7|   6| Project Aurora is a utility that unifies RGB lighting devices across different brands and enables them to work alongside each other, all while adding and improving RGB lighting support for various games that previous had none or little RGB lighting support. Aurora is mainly written in C#, but has C++ components to implement native support for other games. Aurora has native support for Dota 2, Counter-Strike: Global Offensive, Grand Theft Auto V, Rocket League, PAYDAY 2, The Division, League of Legends, Hotline Miami, The Talos Principle, Battlefield 3, Blacklight: Retribution, Magic: The Gathering - Duels of the Planeswalkers 2012, Middle-earth: Shadow of Mordor, Serious Sam 3, Robot Roller-Derby Disco Dodgeball, XCOM: Enemy Unknown, Evolve Stage 2, Metro: Last Light, and Guild Wars 2.
|   8|   7| 

[INFO][03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
|   6|   6| 
|   7|   7| Project Aurora is a utility that unifies RGB lighting devices across different brands and enables them to work alongside each other, all while adding and improving RGB lighting support for various games that previous had none or little RGB lighting support. Aurora is mainly written in C#, but has C++ components to implement native support for other games. Aurora has native support for Dota 2, Counter-Strike: Global Offensive, Grand Theft Auto V, Rocket League, PAYDAY 2, The Division, League of Legends, Hotline Miami, The Talos Principle, Battlefield 3, Blacklight: Retribution, Magic: The Gathering - Duels of the Planeswalkers 2012, Middle-earth: Shadow of Mordor, Serious Sam 3, Robot Roller-Derby Disco Dodgeball, XCOM: Enemy Unknown, Evolve Stage 2, Metro: Last Light, and Guild Wars 2.
|   8|   8| 
|   9|    |-#Requirements
|    |   9|+\#Requirements
|  10|  10| Recommended:
|  11|    |-* OS: Windows based operating system
|  12|    |-* Processor: Quad core processor
|  13|    |-* Memory: 255 MB RAM 
|  14|    |-* Keyboard: Any RGB supported keyboard (Logitech, Razer, Corsair)
|  15|    |-* Mouse: Any RGB supported mouse (Logitech, Razer, Corsair)
|  16|    |-* Headset: Any RGB supported headset (Logitech, Razer, Corsair)
|  17|    |-* Sotware : Make sure to have installed [Visual C++ Redistributable Packages for Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145) and [Microsoft .NET Framework 4.5](https://www.microsoft.com/en-us/download/details.aspx?id=30653)
|  18|    |-* Internet Connection: Required for automatic updates
|  19|    |-* Additional Notes: Being able to run games with stable performance
|    |  11|+
|    |  12|+- OS: Windows based operating system
|    |  13|+- Processor: Quad core processor
|    |  14|+- Memory: 255 MB RAM 
|    |  15|+- Keyboard: Any RGB supported keyboard (Logitech, Razer, Corsair)
|    |  16|+- Mouse: Any RGB supported mouse (Logitech, Razer, Corsair)
|    |  17|+- Headset: Any RGB supported headset (Logitech, Razer, Corsair)
|    |  18|+- Sotware : Make sure to have installed [Visual C++ Redistributable Packages for Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145) and [Microsoft .NET Framework 4.5](https://www.microsoft.com/en-us/download/details.aspx?id=30653)
|    |  19|+- Internet Connection: Required for automatic updates
|    |  20|+- Additional Notes: Being able to run games with stable performance
|  20|  21| 
|  21|  22| # How to Install
|    |  23|+
|  22|  24| 1. First of all, make sure that your PC meets the requirements listed above. Also make sure that you have [Visual C++ Redistributable Packages for Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145) and [Microsoft .NET Framework 4.5](https://www.microsoft.com/en-us/download/details.aspx?id=30653) installed.
|  23|  25| 2. Download the latest release from [here](https://github.com/antonpup/Aurora/releases/latest).
[INFO][03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.|  24|  26| 3. Extract the archive anywhere on your computer. Preferably keep it in a location you can easily access.
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
|  25|  25| 4. Run "Aurora.exe", from that point, Aurora should provide you with further instructions and options.
|  26|  26| 
|  27|  27| ## Run this program in the background at windows start
|    |  28|+
|  28|  29| You can set Aurora to run on Windows Startup. Go into Settings and check "Start with Windows".
|  29|  30| ![Aurora Settings](http://puu.sh/pfzCk/cdd27da0bf.png)
|  30|  31| 

[INFO][03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
|  29|  29| ![Aurora Settings](http://puu.sh/pfzCk/cdd27da0bf.png)
|  30|  30| 
|  31|  31| ## Natively Supported Games
|  32|    |-* Dota 2
|  33|    |-* CS:GO
|  34|    |-* Grand Theft Auto V
|  35|    |-* Rocket League
|  36|    |-* Overwatch
|  37|    |-* Payday 2
|  38|    |-* The Division
|  39|    |-* League of Legends
|  40|    |-* Hotline Miami
|  41|    |-* The Talos Principle
|  42|    |-* Battlefield 3
|  43|    |-* Blacklight: Retribution
|  44|    |-* Magic: The Gathering - Duels of the Planeswalkers 2012
|  45|    |-* Middle-earth: Shadow of Mordor
|  46|    |-* Serious Sam 3
|  47|    |-* Robot Roller-Derby Disco Dodgeball
|  48|    |-* XCOM: Enemy Unknown
|  49|    |-* Evolve Stage 2
|  50|    |-* Metro: Last Light
|  51|    |-* Guild Wars 2
|    |  32|+
|    |  33|+- Dota 2
|    |  34|+- CS:GO
|    |  35|+- Grand Theft Auto V
|    |  36|+- Rocket League
|    |  37|+- Overwatch
|    |  38|+- Payday 2
|    |  39|+- The Division
|    |  40|+- League of Legends
|    |  41|+- Hotline Miami
|    |  42|+- The Talos Principle
|    |  43|+- Battlefield 3
|    |  44|+- Blacklight: Retribution
|    |  45|+- Magic: The Gathering - Duels of the Planeswalkers 2012
|    |  46|+- Middle-earth: Shadow of Mordor
|    |  47|+- Serious Sam 3
|    |  48|+- Robot Roller-Derby Disco Dodgeball
|    |  49|+- XCOM: Enemy Unknown
|    |  50|+- Evolve Stage 2
|    |  51|+- Metro: Last Light
|    |  52|+- Guild Wars 2
|  52|  53| 
|  53|  54| ## Planned Features/Support
[INFO][03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.|  54|  55| * SteelSeries devices
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
|  51|  51| * Guild Wars 2
|  52|  52| 
|  53|  53| ## Planned Features/Support
|  54|    |-* SteelSeries devices
|  55|    |-* LightFX devices
|  56|    |-* LightPack
|  57|    |-* Hearthstone
|  58|    |-* Installer
|    |  54|+
|    |  55|+- SteelSeries devices
|    |  56|+- LightFX devices
|    |  57|+- LightPack
|    |  58|+- Hearthstone
|    |  59|+- Installer
|  59|  60| 
|  60|  61| ## Video demonstrations
|    |  62|+
|  61|  63| Dota 2 Demo
|  62|  64| 
|  63|  65| [![Dota 2 Demo](http://img.youtube.com/vi/iqwYU-blkhk/0.jpg)](https://www.youtube.com/watch?v=iqwYU-blkhk)

[INFO][03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
|  74|  74| 
|  75|  75| [![Robot Roller-Derby Disco Dodgeball Demo](http://img.youtube.com/vi/pxx3hqoPFD8/0.jpg)](https://www.youtube.com/watch?v=pxx3hqoPFD8)
|  76|  76| 
|  77|    |-
|  78|  77| ## Screenshots
|    |  78|+
|  79|  79| ![Dota 2 Settings](http://puu.sh/pfBE1/356d4ad345.png)
|  80|  80| ![CSGO Settings](http://puu.sh/pfBI8/856c99b177.png)
[INFO][03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.|  81|  81| ![GTA 5 Settings](http://puu.sh/pfBKD/36e07ccb3d.png)
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
|  83|  83| ![Payday 2 Settings](http://puu.sh/pfBSS/209f30dbde.png)
|  84|  84| 
|  85|  85| ## Indepth features
|    |  86|+
|  86|  87| General
|  87|  88| 
|  88|  89| * Support for per-key Logitech devices

[INFO][03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
|  85|  85| ## Indepth features
|  86|  86| General
|  87|  87| 
|  88|    |-* Support for per-key Logitech devices
|  89|    |-* Support for Razer Chroma devices
|  90|    |-* Support for per-key Corsair devices
|  91|    |-* Support for popular online games: Dota 2, CS:GO, GTA 5, Rocket League, and Overwatch
|  92|    |-* Display volume percentage on the keyboard
|  93|    |-* Display CPU and Memory usage on the keyboard
|  94|    |-* Define custom zones with individual effects
|  95|    |-* Key selection via freeform region
|  96|    |-* Customizable “away from keyboard” effects
|  97|    |-* Set global peripheral brightness on the fly without having to leave your game
|  98|    |-* Completely turn off peripheral lights after a specific time
|  99|    |-* Interactive keyboard effects such as: Key Fade, Key Wave
| 100|    |-* Preview lighting effects without having to launch the game
| 101|    |-* Simultaneous support for different brands of RGB peripheral devices
| 102|    |-* Support for a wide range of models from all the top brands of RGB peripherals
| 103|    |-* Support for almost any Logitech LED and Razer Chroma supported games
| 104|    |-* Add other programs to define custom lighting zones for daytime and nighttime themes
| 105|    |-* Display shortcut keys with Shortcuts Assistant
| 106|    |-* Automatic updater
| 107|    |-* Ability to select your preferred keyboard layout and brand.
| 108|    |-* Import/Export for profile settings
| 109|    |-* Customizable gradient selections for color zones
| 110|    |-* Scripting support for custom lighitng effects & custom devices
|    |  88|+- Support for per-key Logitech devices
|    |  89|+- Support for Razer Chroma devices
|    |  90|+- Support for per-key Corsair devices
|    |  91|+- Support for popular online games: Dota 2, CS:GO, GTA 5, Rocket League, and Overwatch
|    |  92|+- Display volume percentage on the keyboard
|    |  93|+- Display CPU and Memory usage on the keyboard
|    |  94|+- Define custom zones with individual effects
|    |  95|+- Key selection via freeform region
|    |  96|+- Customizable “away from keyboard” effects
|    |  97|+- Set global peripheral brightness on the fly without having to leave your game
|    |  98|+- Completely turn off peripheral lights after a specific time
|    |  99|+- Interactive keyboard effects such as: Key Fade, Key Wave
|    | 100|+- Preview lighting effects without having to launch the game
|    | 101|+- Simultaneous support for different brands of RGB peripheral devices
|    | 102|+- Support for a wide range of models from all the top brands of RGB peripherals
|    | 103|+- Support for almost any Logitech LED and Razer Chroma supported games
|    | 104|+- Add other programs to define custom lighting zones for daytime and nighttime themes
|    | 105|+- Display shortcut keys with Shortcuts Assistant
|    | 106|+- Automatic updater
|    | 107|+- Ability to select your preferred keyboard layout and brand.
|    | 108|+- Import/Export for profile settings
|    | 109|+- Customizable gradient selections for color zones
|    | 110|+- Scripting support for custom lighitng effects & custom devices
| 111| 111| 
| 112| 112| Dota 2 features
| 113| 113| 
[INFO][03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 111| 111| 
| 112| 112| Dota 2 features
| 113| 113| 
| 114|    |-* Team-based background lighting
| 115|    |-* Respawn effect
| 116|    |-* Killstreak effect
| 117|    |-* Health and Mana indicators
| 118|    |-* Ability and Item indicators
| 119|    |-* Hero ability effects
| 120|    |-* Custom Lighting Zones
|    | 114|+- Team-based background lighting
|    | 115|+- Respawn effect
|    | 116|+- Killstreak effect
|    | 117|+- Health and Mana indicators
|    | 118|+- Ability and Item indicators
|    | 119|+- Hero ability effects
|    | 120|+- Custom Lighting Zones
| 121| 121| 
| 122| 122| CS:GO features
[INFO][03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.| 123| 123| 
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 121| 121| 
| 122| 122| CS:GO features
| 123| 123| 
| 124|    |-* Team-based background lighting
| 125|    |-* Health and Ammo indicators
| 126|    |-* Bomb effect
| 127|    |-* Kill indicators
| 128|    |-* Burning and Flashbang effects
| 129|    |-* Chat/Console typing keys
| 130|    |-* Custom Lighting Zones
|    | 124|+- Team-based background lighting
|    | 125|+- Health and Ammo indicators
|    | 126|+- Bomb effect
|    | 127|+- Kill indicators
|    | 128|+- Burning and Flashbang effects
|    | 129|+- Chat/Console typing keys
|    | 130|+- Custom Lighting Zones
| 131| 131| 
| 132| 132| Grand Theft Auto V features

[INFO]| 133| 133| 
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 131| 131| 
| 132| 132| Grand Theft Auto V features
| 133| 133| 
| 134|    |-* Dynamic background lighting (based on current character or race position)
| 135|    |-* Custom police siren effects
| 136|    |-* Custom Lighting Zones
|    | 134|+- Dynamic background lighting (based on current character or race position)
|    | 135|+- Custom police siren effects
|    | 136|+- Custom Lighting Zones
| 137| 137| 
| 138| 138| Rocket League features
| 139| 139| 
[03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
[INFO]|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 137| 137| 
| 138| 138| Rocket League features
| 139| 139| 
| 140|    |-* Team-based background lighting
| 141|    |-* Score-split for background effect
| 142|    |-* Boost indicator
| 143|    |-* Custom Lighting Zones
|    | 140|+- Team-based background lighting
|    | 141|+- Score-split for background effect
|    | 142|+- Boost indicator
|    | 143|+- Custom Lighting Zones
| 144| 144| 
| 145| 145| Overwatch features
[03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
[INFO]| 146| 146| 
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 144| 144| 
| 145| 145| Overwatch features
| 146| 146| 
| 147|    |-* Overwatch effects are controlled by the game itself
|    | 147|+- Overwatch effects are controlled by the game itself
| 148| 148| 
| 149| 149| Payday 2 features
[03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
[INFO]| 150| 150| 
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 148| 148| 
| 149| 149| Payday 2 features
| 150| 150| 
| 151|    |-* Assault-based background lighting effects
| 152|    |-* Suspicion background effect
| 153|    |-* Player health and ammo indicators
| 154|    |-* Custom Lighting Zones
|    | 151|+- Assault-based background lighting effects
|    | 152|+- Suspicion background effect
|    | 153|+- Player health and ammo indicators
|    | 154|+- Custom Lighting Zones
| 155| 155| 
| 156| 156| The Division features
[03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
[INFO]| 157| 157| 
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 155| 155| 
| 156| 156| The Division features
| 157| 157| 
| 158|    |-* The Division effects are controlled by the game itself
|    | 158|+- The Division effects are controlled by the game itself
| 159| 159| 
| 160| 160| League of Legends features
[03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
[INFO]| 161| 161| 
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 159| 159| 
| 160| 160| League of Legends features
| 161| 161| 
| 162|    |-* League of Legends reacts to player HP, when damaged, healed, or killed.
| 163|    |-* Custom Lighting Zones
|    | 162|+- League of Legends reacts to player HP, when damaged, healed, or killed.
|    | 163|+- Custom Lighting Zones
| 164| 164| 
| 165| 165| Hotline Miami features
[03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
[INFO]| 166| 166| 
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 164| 164| 
| 165| 165| Hotline Miami features
| 166| 166| 
| 167|    |-* Hotline Miami has a slowly alternating color effect.
| 168|    |-* Custom Lighting Zones
|    | 167|+- Hotline Miami has a slowly alternating color effect.
|    | 168|+- Custom Lighting Zones
| 169| 169| 
| 170| 170| The Talos Principle features
[03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
[INFO][03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
| 171| 171| 
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 169| 169| 
| 170| 170| The Talos Principle features
| 171| 171| 
| 172|    |-* The Talos Principle changes color based on the puzzle color you are in.
| 173|    |-* Custom Lighting Zones
| 174|    |-
| 175|    |-
|    | 172|+- The Talos Principle changes color based on the puzzle color you are in.
|    | 173|+- Custom Lighting Zones
| 176| 174| 
| 177| 175| # F.A.Q.
| 178| 176| * Q: Can this give me a ban in a video game?
[INFO][03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 175| 175| 
| 176| 176| 
| 177| 177| # F.A.Q.
| 178|    |-* Q: Can this give me a ban in a video game?
|    | 178|+
|    | 179|+- Q: Can this give me a ban in a video game?
| 179| 180| 
| 180| 181|    A: Support for all included games is tested to be sure not to trigger any anti-cheats or produce any suspicious behavior. With that said, the software is to be used at your own risk. We cannot prevent game developers from adding anti-cheats or blocking ways Aurora retrieves information from the game.
| 181| 182| 

[INFO]|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 179| 179| 
| 180| 180|    A: Support for all included games is tested to be sure not to trigger any anti-cheats or produce any suspicious behavior. With that said, the software is to be used at your own risk. We cannot prevent game developers from adding anti-cheats or blocking ways Aurora retrieves information from the game.
| 181| 181| 
| 182|    |-* Q: Are you going to support more devices?
|    | 182|+- Q: Are you going to support more devices?
| 183| 183| 
| 184| 184|    A: Yes, we are going to support anything that has an SDK.
[03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
[INFO]| 185| 185| 
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 183| 183| 
| 184| 184|    A: Yes, we are going to support anything that has an SDK.
| 185| 185| 
| 186|    |-* Q: Are you going to support more games?
|    | 186|+- Q: Are you going to support more games?
| 187| 187| 
| 188| 188|    A: Yes, we will be looking into requested games. You can suggest/request game support  [here](https://github.com/antonpup/Aurora/issues).
[03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
[INFO]| 189| 189| 
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 187| 187| 
| 188| 188|    A: Yes, we will be looking into requested games. You can suggest/request game support  [here](https://github.com/antonpup/Aurora/issues).
| 189| 189| 
| 190|    |-* Q: Are you open to doing collaborations with other RGB projects or game companies?
|    | 190|+- Q: Are you open to doing collaborations with other RGB projects or game companies?
| 191| 191| 
| 192| 192|    A: Definitely! If you have a project that you think can fit Aurora, feel free to send me an e-mail, iamnotaspy[at]lastbullet.net.
[03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
[INFO]| 193| 193| 
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 191| 191| 
| 192| 192|    A: Definitely! If you have a project that you think can fit Aurora, feel free to send me an e-mail, iamnotaspy[at]lastbullet.net.
| 193| 193| 
| 194|    |-* Q: I would like to request support for a game, how do I do that?
|    | 194|+- Q: I would like to request support for a game, how do I do that?
| 195| 195| 
| 196| 196|    A: You can make suggestions by posting an issue [here](https://github.com/antonpup/Aurora/issues), outlining what you would like to request, and I will look over it.
[03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
[INFO]| 197| 197|    
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 195| 195| 
| 196| 196|    A: You can make suggestions by posting an issue [here](https://github.com/antonpup/Aurora/issues), outlining what you would like to request, and I will look over it.
| 197| 197|    
| 198|    |-* Q: Some keys in the program state that they are not supported. What does this mean?
|    | 198|+
|    | 199|+- Q: Some keys in the program state that they are not supported. What does this mean?
| 199| 200| 
| 200| 201|    A: It means that changes to those keys are not currently possible. This is present on Logitech keyboards with G-keys and logo. We do keep up contact with Logitech SDK guys to help us.
| 201| 202|    
[03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
[INFO][03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 199| 199| 
| 200| 200|    A: It means that changes to those keys are not currently possible. This is present on Logitech keyboards with G-keys and logo. We do keep up contact with Logitech SDK guys to help us.
| 201| 201|    
| 202|    |-* Q: Aurora is constantly crashing! Help!
|    | 202|+
|    | 203|+- Q: Aurora is constantly crashing! Help!
| 203| 204| 
| 204| 205|    A: You can report crashes and other issues on [Github](https://github.com/antonpup/Aurora/issues). Please include a brief explanation of how to reproduce the crash and include the most recent log file. Log files can be located in the "*Aurora Location*/logs" directory.
[INFO][03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.| 205| 206|    
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 203| 203| 
| 204| 204|    A: You can report crashes and other issues on [Github](https://github.com/antonpup/Aurora/issues). Please include a brief explanation of how to reproduce the crash and include the most recent log file. Log files can be located in the "*Aurora Location*/logs" directory.
| 205| 205|    
| 206|    |-* Q: I have found a bug. How do I report it?
|    | 206|+
|    | 207|+- Q: I have found a bug. How do I report it?
| 207| 208| 
| 208| 209|    A: You can report bugs here, by creating a new Issue [here](https://github.com/antonpup/Aurora/issues).
| 209| 210| 

[INFO][03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 207| 207| 
| 208| 208|    A: You can report bugs here, by creating a new Issue [here](https://github.com/antonpup/Aurora/issues).
| 209| 209| 
| 210|    |-* Q: I wish to expand this, fix bugs, and add my own features.
|    | 210|+- Q: I wish to expand this, fix bugs, and add my own features.
| 211| 211| 
| 212| 212|    A: Feel free to fork this repo and make pull requests with your own code. I am open for suggestions for both features and optimization. :)
| 213| 213| 
[INFO][03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 211| 211| 
| 212| 212|    A: Feel free to fork this repo and make pull requests with your own code. I am open for suggestions for both features and optimization. :)
| 213| 213| 
| 214|    |-* Q: What is the purpose of this utility?
|    | 214|+- Q: What is the purpose of this utility?
| 215| 215| 
| 216| 216|    A: The main goal of Aurora is to allow RGB peripheral devices to work alongside other RGB peripheral devices from other brands. Meaning, if you own a combination of Logitech, Razer, or Corsair peripheral devices, they should be able to work together.

[INFO]| 217| 217| 
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 217| 217| 
| 218| 218|    Secondary goal of Aurora is to integrate RGB lighting into popular games. RGB lighting is a nifty feature that is often underused, and as a result gamers with RGB gear are unable to utilize the lighting effects that they paid for.
| 219| 219|    
|    | 220|+
| 220| 221| # Donations
|    | 222|+
| 221| 223| If you want to help this project rapidly grow, you can donate via PayPal to help me further develop Aurora. While being a university student, Aurora does not take my monetary priority. Games and RGB hardware are not cheap, and as a result, support for not owned products will take more time to develop. The donations will be used to purchase hardware and videogames with intent to add support for them with Aurora. Alternatively you can gift games directly to me via Steam.
| 222| 224| 
| 223| 225| I do not have any intent in charging money for Aurora, it will always be a free and open source project. 
[03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
[INFO][03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 222| 222| 
| 223| 223| I do not have any intent in charging money for Aurora, it will always be a free and open source project. 
| 224| 224| 
| 225|    |-| PayPal | Steam |
| 226|    |-| ------ | ----- |
| 227|    |-| [![](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=pupant%40gmail%2ecom&lc=US&item_name=Aurora%20Development&currency_code=USD&bn=PP%2dDonationsBF%3abtn_donateCC_LG%2egif%3aNonHosted) | [![](http://steamsignature.com/status/english/76561198025451421.png)](http://steamcommunity.com/id/pupant/) |
| 228|    |-
|    | 225|+| PayPal                                                                                                                                                                                                                                                            | Steam                                                                                                       |
|    | 226|+| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
|    | 227|+| [![](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=pupant%40gmail%2ecom&lc=US&item_name=Aurora%20Development¤cy_code=USD&bn=PP%2dDonationsBF%3abtn_donateCC_LG%2egif%3aNonHosted) | [![](http://steamsignature.com/status/english/76561198025451421.png)](http://steamcommunity.com/id/pupant/) |
| 229| 228| 
| 230| 229| # Credit
[INFO][03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.| 231| 230| * [Newtonsoft.Json](https://github.com/JamesNK/Newtonsoft.Json) - Used for JSON parsing
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 228| 228| 
| 229| 229| 
| 230| 230| # Credit
| 231|    |-* [Newtonsoft.Json](https://github.com/JamesNK/Newtonsoft.Json) - Used for JSON parsing
| 232|    |-* [Colore](https://github.com/CoraleStudios/Colore) - Used for Razer suppport
| 233|    |-* [CUE.NET](https://github.com/DarthAffe/CUE.NET) - Used for Corsair support
| 234|    |-* [Xceed.Wpf.Toolkit](http://wpftoolkit.codeplex.com/) - Used for Color Picker and Integer Up Down controls
| 235|    |-* [MouseKeyHook](https://github.com/gmamaladze/globalmousekeyhook) - Used or interactive effects
| 236|    |-* [NAudio](https://github.com/naudio/NAudio) - Used for Volume Control
| 237|    |-* [Hardcodet.NotifyIcon.Wpf](http://www.hardcodet.net/wpf-notifyicon) - Used for tray icon and windows notificaitons
| 238|    |-* [Infragistics.Themes.MetroDark.Wpf](http://www.infragistics.com/community/blogs/blagunas/archive/2013/05/25/free-metro-light-and-dark-themes-for-wpf-and-silverlight-microsoft-controls.aspx) - Used as a base theme
| 239|    |-* [Elysium](https://elysium.codeplex.com/) - Used parts of this theme
| 240|    |-* [LogiLed2Corsair](https://github.com/VRocker/LogiLed2Corsair) - Used as a resource for Wrappers
| 241|    |-* [GSI for Payday 2](https://github.com/Last-Bullet-Development/PD2GSI) - A GSI mod for Payday 2
| 242|    |-* [LightFX Extender](https://github.com/Archomeda/lightfx-extender) - A LightFX wrapped by a friend of mine, used as a resource for LightFX Wrapper.
| 243|    |-* [ColorBox](http://colorbox.codeplex.com/) - Used for gradient editor/picker. This repo contains a modified version of ColorBox, to suit Aurora's needs a bit more.
| 244|    |-
|    | 231|+
|    | 232|+- [Newtonsoft.Json](https://github.com/JamesNK/Newtonsoft.Json) - Used for JSON parsing
|    | 233|+- [Colore](https://github.com/CoraleStudios/Colore) - Used for Razer suppport
|    | 234|+- [CUE.NET](https://github.com/DarthAffe/CUE.NET) - Used for Corsair support
|    | 235|+- [Xceed.Wpf.Toolkit](http://wpftoolkit.codeplex.com/) - Used for Color Picker and Integer Up Down controls
|    | 236|+- [MouseKeyHook](https://github.com/gmamaladze/globalmousekeyhook) - Used or interactive effects
|    | 237|+- [NAudio](https://github.com/naudio/NAudio) - Used for Volume Control
|    | 238|+- [Hardcodet.NotifyIcon.Wpf](http://www.hardcodet.net/wpf-notifyicon) - Used for tray icon and windows notificaitons
|    | 239|+- [Infragistics.Themes.MetroDark.Wpf](http://www.infragistics.com/community/blogs/blagunas/archive/2013/05/25/free-metro-light-and-dark-themes-for-wpf-and-silverlight-microsoft-controls.aspx) - Used as a base theme
|    | 240|+- [Elysium](https://elysium.codeplex.com/) - Used parts of this theme
|    | 241|+- [LogiLed2Corsair](https://github.com/VRocker/LogiLed2Corsair) - Used as a resource for Wrappers
|    | 242|+- [GSI for Payday 2](https://github.com/Last-Bullet-Development/PD2GSI) - A GSI mod for Payday 2
|    | 243|+- [LightFX Extender](https://github.com/Archomeda/lightfx-extender) - A LightFX wrapped by a friend of mine, used as a resource for LightFX Wrapper.
|    | 244|+- [ColorBox](http://colorbox.codeplex.com/) - Used for gradient editor/picker. This repo contains a modified version of ColorBox, to suit Aurora's needs a bit more.
| 245| 245| 
| 246| 246| # Special thanks to the testing team:

[INFO]| 247| 247| * Casper
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
| 244| 244| 
| 245| 245| 
| 246| 246| # Special thanks to the testing team:
| 247|    |-* Casper
| 248|    |-* dirty_thomas
| 249|    |-* Dustmuffins
| 250|    |-* eMJay
| 251|    |-* FarmeZZ
| 252|    |-* Firewall
| 253|    |-* LASTBULLET_ZEROALIAS
| 254|    |-* KensonN
| 255|    |-* Melantrix
| 256|    |-* Mice
| 257|    |-* NurisH
| 258|    |-* Podgy
| 259|    |-* Raushen
| 260|    |-* Steven-O-kun
| 261|    |-* System Overlord
| 262|    |-* Tatsuto
| 263|    |-* ThirdEyeOpen
| 264|    |-* Trickster79
| 265|    |-* twitch.tv/fearsc | Faceit.com
| 266|    |-* Warblade
|    | 247|+
|    | 248|+- Casper
|    | 249|+- dirty_thomas
|    | 250|+- Dustmuffins
|    | 251|+- eMJay
|    | 252|+- FarmeZZ
|    | 253|+- Firewall
|    | 254|+- LASTBULLET_ZEROALIAS
|    | 255|+- KensonN
|    | 256|+- Melantrix
|    | 257|+- Mice
|    | 258|+- NurisH
|    | 259|+- Podgy
|    | 260|+- Raushen
|    | 261|+- Steven-O-kun
|    | 262|+- System Overlord
|    | 263|+- Tatsuto
|    | 264|+- ThirdEyeOpen
|    | 265|+- Trickster79
|    | 266|+- twitch.tv/fearsc | Faceit.com
[03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
[INFO]|    | 267|+- Warblade
```

```
README.md
|   2| ![Aurora•Logo](https://dl.dropboxusercontent.com/u/30675690/Aurora/aurora_logo_256x256.png)
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (91 > 79)
```
```
README.md
|   4| [Link•to•Aurora's•webpage,•includes•some•demos•and•changelogs](http://aurora.lastbullet.net)
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (92 > 79)
```
```
README.md
|   7| Project•Aurora•is•a•utility•that•unifies•RGB•lighting•devices•across•different•brands•and•enables•them•to•work•alongside•each•other,•all•while•adding•and•improving•RGB•lighting•support•for•various•games•that•previous[03:46:41] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
•had•none•or•little•RGB•lighting•support.•Aurora•is•mainly•written•in•C#,•but•has•C++•components•to•implement•native•support•for•other•games.•Aurora•has•native•support•for•Dota•2,•Counter-Strike:•Global•Offensive,•Grand•Theft•Auto•V,•Rocket•League,•PAYDAY•2,•The•Division,•League•of•Legends,•Hotline•Miami,•The•Talos•Principle,•Battlefield•3,•Blacklight:•Retribution,•Magic:•The•Gathering•-•Duels•of•the•Planeswalkers•2012,•Middle-earth:•Shadow•of•Mordor,•Serious•Sam•3,•Robot•Roller-Derby•Disco•Dodgeball,•XCOM:•Enemy•Unknown,•Evolve•Stage•2,•Metro:•Last•Light,•and•Guild•Wars•2.
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (796 > 79)
```
```
README.md
|  17| *•Sotware•:•Make•sure•to•have•installed•[Visual•C++•Redistributable•Packages•for•Visual•Studio•2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145)•and•[Microsoft•.NET•Framework•4.5](https://www.microsoft.com/en-us/download/details.aspx?id=30653)
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (263 > 79)
```
```
README.md
|  22| 1.•First•of•all,•make•sure•that•your•PC•meets•the•requirements•listed•above.•Also•make•sure•that•you•have•[Visual•C++•Redistributable•Packages•for•Visual•Studio•2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145)•and•[Microsoft•.NET•Framework•4.5](https://www.microsoft.com/en-us/download/details.aspx?id=30653)•installed.
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (340 > 79)
```
```
README.md
|  23| 2.•Download•the•latest•release•from•[here](https://github.com/antonpup/Aurora/releases/latest).
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (95 > 79)
```
README.md
|  24| 3.•Extract•the•archive•anywhere•on•your•computer.•Preferably•keep•it•in•a•location•you•can•easily•access.
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (105 > 79)
```
```
|...
```