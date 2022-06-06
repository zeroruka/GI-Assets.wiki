# Setting up SpecialK

1. Download SpecialK Global Injector (SKIF) [here](https://wiki.special-k.info/SpecialK/Global)
2. Run SpecialK as admin (***Important***)
3. Add Genshin to Game Library
4. Start Genshin from SpecialK launcher *(note: it might take a few tries to successfully inject SpecialK)*
5. Press ctrl + shift + backspace to open SpecialK menu
6. Change sRGB bypass from Passthrough to Strip *(note: see [Known Issues](https://github.com/zeroruka/GI_Assets/wiki/Using-Special-K#known-issues) if this has no effects)*
>![enter image description here](https://i.imgur.com/gkqZibH_d.webp?maxwidth=760&fidelity=grand)
7. Now you can make skins or use skins provided in this repository

   **See [Making Skins](https://github.com/zeroruka/GI_Assets/wiki/Creating-Skins)**

# Injecting skins

1. Go to `This PC\Documents\My Mods\SpecialK\Profiles\GenshinImpact.exe\SK_Res\inject\textures\` folder. Create the folder if it doesn't exist
2. Place all skins into the folder above as shown below **(skins should be in .dds format, and name should not be changed)**

>![](https://i.imgur.com/420ECId.png)

3. Start Genshin through SKIF and your skins should be automatically injected into the game

# Important Notes
*  SpecialK can be loaded simultaneously with Melon. There should be no conflicts.
*  SpecialK automatically replaces textures, therefore teleporting to a waypoint does not affect modded textures.

# Known Issues
* Newer versions of SK are known to cause a white screen even after changing to 'Strip'

Fix: Go to `This PC\Documents\My Mods\SpecialK\Profiles\GenshinImpact.exe\` and find SpecialK.ini. After that, change UseFlipDiscard to false
