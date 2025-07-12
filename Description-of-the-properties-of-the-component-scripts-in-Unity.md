First of all, they are the scripts for hair ChaCustomHairComponent, accessories ChaAccessoryComponent, and clothing ChaClothesComponent. You can find them in this repository.

The properties of each script are different. This page explains what each property means.

✳If there are identical items, only one will be described

## Accessories AO ChaAccessoryComponent

<img alt="1" src="https://github.com/user-attachments/assets/1cece949-4959-4a81-83a7-228ec836e65f" />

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

<img alt="2" src="https://github.com/user-attachments/assets/d2a77394-8e7a-456b-af86-eca295ed1d9a" />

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

<img alt="3" src="https://github.com/user-attachments/assets/ac9a2878-8629-4dcd-a00c-104fdf4ec33f" />

There are a lot of unused variables or variables without examples in the clothes. Here we only explain the variables that have been clearly defined. Please keep the default values ​​for other variables.

Rend Normal 0x - put the clothes mesh to be rendered

Here 01 corresponds to the material of the texture defined by MainTexAB, MainTex, ColorMaskAB, ColormaskTex in the List file, and 02 corresponds to the material of the texture defined by MainTex02AB, MainTex02, ColorMask02AB, Colormask02Tex, and 03 corresponds to the material of the texture defined by MainTex03AB, MainTex03, ColorMask03AB, Colormask03Tex, so when you have multiple meshes calling different materials, you need to put them in the corresponding rend Normal for rendering.

Use Color N0x —— Whether to enable the color adjustment of the corresponding number in the game. For the division of different color areas, please refer to [MC texture definition](https://github.com/Asiwi/SVSModdingTools_Lite/wiki/the-specific-functions-of-each-texture-in-svs-and-hc)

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