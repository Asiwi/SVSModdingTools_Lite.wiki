这三个脚本可以在本仓库中找到，他们分别是头发ChaCustomHairComponent，饰品ChaAccessoryComponent，和服装ChaClothesComponent的脚本。

每个脚本的属性都不尽相同，此页面针对各个属性是什么含义的进行讲解。

✳如果有相同的项目将只说明一个

## 饰品 AO ChaAccessoryComponent

<img alt="1" src="https://github.com/user-attachments/assets/1cece949-4959-4a81-83a7-228ec836e65f" />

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

<img alt="2" src="https://github.com/user-attachments/assets/d2a77394-8e7a-456b-af86-eca295ed1d9a" />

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

<img alt="3" src="https://github.com/user-attachments/assets/ac9a2878-8629-4dcd-a00c-104fdf4ec33f" />

衣服中存在大量未使用的变量或者没有样例的变量，这里仅仅对已经明确作用的变量进行说明，其他的变量请保持默认值即可。

Rend Normal 0x —— 放入要进行渲染的衣服网格

此处01对应List文件中MainTexAB、MainTex、ColorMaskAB、ColormaskTex所定义的贴图所属材质，而02对应MainTex02AB、MainTex02、ColorMask02AB、Colormask02Tex所定义的贴图所属材质，03对应MainTex03AB、MainTex03、ColorMask03AB、Colormask03Tex所定义的贴图所属材质，所以当你有多个网格调用不同材质时，需要依次把他们放到对应rend Normal中进行渲染。

Use Color N0x —— 是否启用游戏中对应数字的颜色调整，不同颜色区域划分请参考[MC贴图定义](https://github.com/Asiwi/SVSModdingTools_Lite/wiki/SVS%E4%B8%AD%E5%90%84%E4%B8%AA%E8%B4%B4%E5%9B%BE%E7%9A%84%E5%AE%9A%E4%B9%89)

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