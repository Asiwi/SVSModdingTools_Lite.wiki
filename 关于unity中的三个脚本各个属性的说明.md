首先辛苦asdjj写了这三个脚本给大家使用，他们分别是头发ChaCustomHairComponent，饰品ChaAccessoryComponent，和服装ChaClothesComponent的脚本。

每个脚本的属性都不尽相同，此页面针对各个属性是什么含义的进行讲解。

✳如果有相同的项目将只说明一个

## 饰品 AO ChaAccessoryComponent

<img width="634" height="1035" alt="image" src="https://github.com/user-attachments/assets/b1fbb7a2-d882-47ed-a1fc-35f9daa937c5" />

Rend Normal —— 放入要进行渲染的网格对象

Use Color 0x —— 是否在游戏中启用此颜色控制

Def Color 0x —— 定义这个颜色的默认值

Pattern 0x —— 自定义图案的设定

> ID —— 0为启用这个图案，但是默认不加载任何图案，填入其他ID则对应在list中默认加载的图案
>
> Color —— 加载图案的默认颜色
>
> Tilling —— 加载图案的默认缩放值
>
> Offset —— 加载图案的默认位移值
>
> Rotate —— 加载图案的默认旋转值

Rend Alpha —— 通常，饰品中有一个颜色4是带透明度调节的（前三个颜色的色板不带），如果你需要使用这个带透明度调节的颜色槽，需要将使用着色器为lif_main_acs_alpha材质的网格定义在这里

Def Color 04 —— 定义颜色4的默认值

Rend Hair —— 不知道，没有范例，回头试试再补充

FKBone —— 当游戏中开启FK项目后，将可以操作在这个列表里定义的骨骼。游戏中饰品的不晃动选项只能停止DynamicBone的机能，无法停止MagicaCloth的物理机能，如果你需要这个功能并且同时希望有物理模拟，那么请不要配置MagicaCloth的物理。

FKsize —— FK操作轴的大小

## 头发 BO ChaCustomHairComponent

<img width="643" height="1178" alt="image" src="https://github.com/user-attachments/assets/3fe55cbd-dc75-4cb8-828a-d6a94738e731" />

Rend Hair —— 放入要进行渲染的头发网格对象

Rend Accessory —— 放入要进行渲染的头饰网格对象

Acs Def Color —— 定义头饰的默认颜色

Bone Info —— 设定在游戏中对发缕进行微调的对象

> Trf Corrent —— 设定要调整的发缕的目标骨骼（在MagicaBoneCloth设定的RootList骨骼的上一级尾缀为s的骨骼）
>
> Magica Bones —— 设定成要调整的发缕使用的MBC脚本
>
> Base Pos —— 发缕的初始位置
>
> Base Rot —— 发缕的初始旋转角度
>
> Pos Min/Max —— 发缕位置能设定的最小值/最大值
>
> Rot Min/Max —— 发缕旋转能设定的最小值/最大值
>
> Move/Rot Rate —— 发缕的空间移动和旋转数值改变时的倍率

Hair Options —— 无样例，不知道，以后试试再完善

Rend Lines —— 设定头发边缘线所使用的网格

## 衣服 CO ChaClothesComponent

衣服中存在大量未使用的变量或者没有样例的变量，这里仅仅对已经明确作用的变量进行说明，其他的变量请保持默认值即可。

Rend Normal 0x —— 放入要进行渲染的衣服网格

此处01对应List文件中MainTexAB、MainTex、ColorMaskAB、ColormaskTex所定义的贴图所属材质，而02对应MainTex02AB、MainTex02、ColorMask02AB、Colormask02Tex所定义的贴图所属材质，03对应MainTex03AB、MainTex03、ColorMask03AB、Colormask03Tex所定义的贴图所属材质，所以当你有多个网格调用不同材质时，需要依次把他们放到对应rend Normal中进行渲染。

Use Color N0x —— 是否启用游戏中对应数字的颜色调整，不同颜色区域划分请参考[MC贴图定义](https://github.com/cacan180/SVS_Docs/wiki/SVS%E4%B8%AD%E5%90%84%E4%B8%AA%E8%B4%B4%E5%9B%BE%E7%9A%84%E5%AE%9A%E4%B9%89#ao%E4%B8%8Eco%E9%83%A8%E5%88%86)

Def Main Color 0x —— 设定对应数字颜色的初始值

Obj Opt 0x —— 将某个网格设定为游戏中可以控制是否显示的对象（游戏中显示为[选项1]）

Pattern 0x —— 自定义图案的设定

> ID —— 0为启用这个图案，但是默认不加载任何图案，填入其他ID则对应在list中默认加载的图案
>
> Color —— 加载图案的默认颜色
>
> Tilling —— 加载图案的默认缩放值
>
> Offset —— 加载图案的默认位移值
>
> Rotate —— 加载图案的默认旋转值

Paint 0x —— 自定义彩绘的设定

> ID —— 0为启用这个彩绘，但是默认不加载任何彩绘，填入其他ID则对应在list中默认加载的彩绘
>
> Color —— 加载彩绘的默认颜色
>
> InitLayout —— 加载彩绘的初始值 x对应UV1中的U值（0，1）>（0.5，-0.5），y对应UV1中的V值（0，1）>（0.5，-0.5），z对应旋转值（-0.5，0.5）逆时针旋转，w代表缩放值（0为不缩放）
>
> Center —— 加载彩绘的默认点（UV1中的相对坐标）x对应UV中的U值（0，1）>（0.5，-0.5），y对应UV中的V值（0，1）>（0.5，-0.5），z代表缩放值（0为不缩放）
>
> Move —— 加载彩绘的移动与缩放边界值，边界值是上下限的增量值，x，y，z分别对应着作用给Center参数的增量值。

Paint 0x 参数示意图

![Paint0x](https://github.com/user-attachments/assets/96297351-5e80-434c-881a-01cdc07aa4d1)

***

# Description of the properties of the component scripts in Unity

First of all, just want to thank asdjj for writing these three scripts for everyone to use. They are the scripts for hair ChaCustomHairComponent, accessories ChaAccessoryComponent, and clothing ChaClothesComponent.

The properties of each script are different. This page explains what each property means.

✳If there are identical items, only one will be described

## Accessories AO ChaAccessoryComponent

<img width="634" height="1035" alt="image" src="https://github.com/user-attachments/assets/b1fbb7a2-d882-47ed-a1fc-35f9daa937c5" />

Rend Normal —— Put in the mesh object to be rendered

Use Color 0x —— Whether to enable this color control in the game

Def Color 0x —— Define the default value of this color

Pattern 0x —— Custom pattern settings

> ID —— 0 is to enable this pattern, but no pattern is loaded by default. Fill in other IDs to correspond to the default pattern loaded in the list
>
> Color —— The default color of the loaded pattern
>
> Tilling —— The default scaling value of the loaded pattern
>
> Offset —— The default displacement value of the loaded pattern
>
> Rotate —— Default rotation value of loaded pattern

Rend Alpha —— Usually, there is a color 4 in the accessories with transparency adjustment (the first three color palettes do not). If you need to use this color slot with transparency adjustment, you need to define the mesh with the material lif_main_acs_alpha as the shader here

Def Color 04 —— Define the default value of color 4

Rend Hair —— I don’t know, there is no example, I will try it later and add it

FKBone —— When the FK project is turned on in the game, the bones defined in this list can be operated. The non-shaking option of the accessories in the game can only stop the function of DynamicBone, but cannot stop the physical function of MagicaCloth. If you need this function and want physical simulation at the same time, please do not configure the physics of MagicaCloth.

FKsize —— Size of the FK operation axis

## Hair BO ChaCustomHairComponent

<img width="643" height="1178" alt="image" src="https://github.com/user-attachments/assets/3fe55cbd-dc75-4cb8-828a-d6a94738e731" />

Rend Hair —— Put in the hair mesh object to be rendered

Rend Accessory —— Put in the headwear mesh object to be rendered

Acs Def Color —— Define the default color of the headwear

Bone Info —— Set the object for fine-tuning the hair strands in the game

> Trf Corrent —— Set the target bone of the hair strand to be adjusted (the bone with the suffix s at the previous level of the RootList bone set in MagicaBoneCloth)
>
> Magica Bones —— Set to the MBC script used by the hair strand to be adjusted
>
> Base Pos —— Initial position of the hair strand
>
> Base Rot —— Initial rotation angle of the hair strand
>
> Pos Min/Max —— Minimum/maximum value that can be set for the hair strand position
>
> Rot Min/Max —— Minimum/maximum value that can be set for the hair strand rotation
>
> Move/Rot Rate —— The rate at which the spatial movement and rotation values ​​of the hair strand change

Hair Options —— No examples, I don't know, I will try and improve it later

Rend Lines —— Set the grid used for the hair edge line

## Clothes CO ChaClothesComponent

There are a lot of unused variables or variables without examples in the clothes. Here we only explain the variables that have been clearly defined. Please keep the default values ​​for other variables.

Rend Normal 0x - put the clothes mesh to be rendered

Here 01 corresponds to the material of the texture defined by MainTexAB, MainTex, ColorMaskAB, ColormaskTex in the List file, and 02 corresponds to the material of the texture defined by MainTex02AB, MainTex02, ColorMask02AB, Colormask02Tex, and 03 corresponds to the material of the texture defined by MainTex03AB, MainTex03, ColorMask03AB, Colormask03Tex, so when you have multiple meshes calling different materials, you need to put them in the corresponding rend Normal for rendering.

Use Color N0x —— Whether to enable the color adjustment of the corresponding number in the game. For the division of different color areas, please refer to [MC texture definition](https://github.com/cacan180/SVS_Docs/wiki/SVS%E4%B8%AD%E5%90%84%E4%B8%AA%E8%B4%B4%E5%9B%BE%E7%9A%84%E5%AE%9A%E4%B9%89#ao%E4%B8%8Eco%E9%83%A8%E5%88%86)

Def Main Color 0x —— Set the initial value of the corresponding digital color

Obj Opt 0x —— Set a grid as an object that can be controlled to be displayed in the game (displayed as [Option 1] in the game)

Pattern 0x —— Custom pattern settings

> ID —— 0 is to enable this pattern, but no pattern is loaded by default. Fill in other IDs to correspond to the default loaded pattern in the list
>
> Color —— Load the default color of the pattern
>
> Tilling —— Load the default scaling value of the pattern
>
> Offset —— Load the default displacement value of the pattern
>
> Rotate —— Load the default rotation value of the pattern

Paint 0x —— Custom painting settings

> ID —— 0 is to enable this painting, but no painting is loaded by default. Fill in other IDs to correspond to the default loaded painting in the list
>
> Color —— Load the default color of the painting
>
> InitLayout - Load the initial value of the painting. x corresponds to the U value in UV1 (0, 1) > (0.5, -0.5), y corresponds to the V value in UV1 (0, 1) > (0.5, -0.5), z corresponds to the rotation value (-0.5, 0.5) counterclockwise rotation, w represents the scaling value (0 is not scaling)
>
> Center - Load the default point of the painting (relative coordinates in UV1). x corresponds to the U value in UV (0, 1) > (0.5, -0.5), y corresponds to the V value in UV (0, 1) > (0.5, -0.5), z represents the scaling value (0 is not scaling)
>
> Move - Load the movement and scaling boundary values ​​of the painting. The boundary values ​​are the incremental values ​​of the upper and lower limits. x, y, and z correspond to the incremental values ​​applied to the _Center parameter respectively.

Paint 0x parameter diagram

![Paint0x](https://github.com/user-attachments/assets/96297351-5e80-434c-881a-01cdc07aa4d1)
