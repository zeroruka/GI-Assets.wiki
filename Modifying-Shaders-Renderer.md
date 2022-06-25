## Preparation

Some cool stuff could be done by modifying the shaders using SK, including removing UI, making certain textures transparent, and others.

You need to create a file named "d3d11_shaders.ini" under ` This PC\Documents\My Mods\SpecialK\Profiles\GenshinImpact.exe\ `. Press "Restore FULL Shader State" in SK Render Mod Tools to apply the changes.

Paste the following into d3d11_shaders.ini

```
[DrawState.Pixel]
```

## Removing Skirts
This is not perfect and not all characters' skirts can be removed.

Paste the code below under [DrawState.Pixel] category
```
a0cd9f5e=Disable
dcfdda1b=Disable 
```

## Removing Character Outlines
**Do not use with Removing Skirts**

Paste the code below under [DrawState.Pixel] category
```
a0cd9f5e=Disable
```

## Removing UI
Paste the code below under [DrawState.Pixel] category
```
0d182ab9=Disable
0f585b2c=Disable
121c883b=Disable
157b4c99=Disable
17524a1c=Disable
195e298f=Disable
2634d258=Disable
2799210e=Disable
2fc5ac69=Disable
32e2370f=Disable
3641d2c6=Disable
3aa915cc=Disable
3ed6a1de=Disable
43ff5a86=Disable
4c5a9478=Disable
55a4a9e9=Disable
56f9f7da=Disable
62ab84c9=Disable
659597d9=Disable
678686c3=Disable
6820a65d=Disable
68994da8=Disable
72cb0f58=Disable
79a9c9e5=Disable
79ee5b80=Disable
7e9858d7=Disable
80674d50=Disable
95b8a908=Disable
95de1fc4=Disable
9d661d2d=Disable
a2f7d3f3=Disable
a53fa7d8=Disable
a6e66de7=Disable
a99777df=Disable
aa944c00=Disable
aced1f37=Disable
ada5d9c2=Disable
add936b2=Disable
b5337e25=Disable
b92212d4=Disable
bb991043=Disable
bbe8febc=Disable
c008f689=Disable
c0e9ab1d=Disable
c3ef947a=Disable
c7f479f3=Disable
c818ed9e=Disable
c8492f4f=Disable
c9a70a9a=Disable
cea7106b=Disable
d212e4e2=Disable
d58aa1d5=Disable
d73bea48=Disable
dabbd020=Disable
de4dda90=Disable
e247bf8a=Disable
e320e1db=Disable
e729a673=Disable
e8a28d8f=Disable
edee3510=Disable
ee43b940=Disable
ee485505=Disable
f14a381f=Disable
f16d7c38=Disable
f83a9bfe=Disable
```