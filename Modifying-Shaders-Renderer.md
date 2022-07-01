## Preparation

Some cool stuff could be done by modifying the shaders using SK, including removing UI, making certain textures transparent, and others.

To toggle any shaders, just press the keybind you set.

## Removing Skirts
This is not perfect and not all characters' skirts can be removed.

Create a file named "d3d11_shaders_skirt.ini" under ` This PC\Documents\My Mods\SpecialK\Profiles\GenshinImpact.exe\ ` directory and paste the following code into the file.

```
[DrawState.Pixel]
247609d5=Disable
a0cd9f5e=Disable
dcfdda1b=Disable

```

Add `Shift+F4=D3D11.ShaderMods.ToggleConfig d3d11_shaders_skirt.ini` into SpecialK.ini under [Macro.HUDToggle] category like below. You can change the keybind to whatever you like.

![image](https://user-images.githubusercontent.com/89210318/176875785-02d824ea-eb2b-40c1-940b-029be201ddbd.png)

Press Shift F4 in the game to toggle skirts

## Removing Character Outlines

Create a file named "d3d11_shaders_outline.ini" under ` This PC\Documents\My Mods\SpecialK\Profiles\GenshinImpact.exe\ ` directory and paste the following code into the file.

```
a0cd9f5e=Disable
```
Add `Shift+F5=D3D11.ShaderMods.ToggleConfig d3d11_shaders_outline.ini` into SpecialK.ini under [Macro.HUDToggle] category like below. You can change the keybind to whatever you like.

![image](https://user-images.githubusercontent.com/89210318/176875785-02d824ea-eb2b-40c1-940b-029be201ddbd.png)

Press Shift F5 in the game to toggle outlines

## Removing UI

Create a file named "d3d11_shaders_hud.ini" under ` This PC\Documents\My Mods\SpecialK\Profiles\GenshinImpact.exe\ ` directory and paste the following code into the file.
```
[DrawState.Vertex]
a37e6b14=Disable
ab026dd0=Disable
c304d512=Disable
d7bf452e=Disable
e773d74b=Disable
ecdd7207=Disable

[DrawState.Pixel]
0d182ab9=Disable
0f585b2c=Disable
121c883b=Disable
17524a1c=Disable
195e298f=Disable
1f43b75b=Disable
254ed243=Disable
2634d258=Disable
2799210e=Disable
32e2370f=Disable
33c3273c=Disable
3aa915cc=Disable
429d38ca=Disable
43ff5a86=Disable
49b152cf=Disable
62ab84c9=Disable
678686c3=Disable
79a9c9e5=Disable
79ee5b80=Disable
880f519e=Disable
8d957028=Disable
a119b686=Disable
a24e5888=Disable
a2f7d3f3=Disable
a53fa7d8=Disable
a6e66de7=Disable
a83f7098=Disable
a99777df=Disable
aa944c00=Disable
aced1f37=Disable
ada5d9c2=Disable
add936b2=Disable
b49b96a5=Disable
b5337e25=Disable
b92212d4=Disable
bb991043=Disable
c0e9ab1d=Disable
c1bb5c6c=Disable
c7f479f3=Disable
c818ed9e=Disable
c8492f4f=Disable
cea7106b=Disable
d58aa1d5=Disable
d73bea48=Disable
da3a1c4e=Disable
dabbd020=Disable
dace6862=Disable
de4dda90=Disable
e045fd8e=Disable
e320e1db=Disable
e4484f1a=Disable
e690a6f3=Disable
e729a673=Disable
e8a28d8f=Disable
edee3510=Disable
ee43b940=Disable
ee485505=Disable
f14a381f=Disable
f16d7c38=Disable
```

Add `Shift+F3=D3D11.ShaderMods.ToggleConfig d3d11_shaders_hud.ini` into SpecialK.ini under [Macro.HUDToggle] category like below. You can change the keybind to whatever you like.

![image](https://user-images.githubusercontent.com/89210318/176875785-02d824ea-eb2b-40c1-940b-029be201ddbd.png)

Press Shift F3 in the game to toggle UI