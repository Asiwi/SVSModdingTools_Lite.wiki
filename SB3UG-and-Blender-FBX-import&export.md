## Introduction

No matter what, you have to use the official bones and meshes as weight references, so here we use a relatively simple method to perform import and export operations.

This page mainly introduces:

1. Export the official model using SB3UG

2. Import the FBX file into Blender and correctly set the parent-child relationship between the mesh and the bone

3. Use Blender to export FBX for direct use in SB3UG or Unity

**If you are modeling by yourself or just using the official model for weight transfer, and do not plan to use the official mesh to remodel and then backfill it in the game, you just need read [step 3](https://github.com/Asiwi/SVSModdingTools_Lite/wiki/SB3UG%E4%B8%8EBlender%E7%9A%84%E5%AF%BC%E5%85%A5%E4%B8%8E%E5%AF%BC%E5%87%BA#3-using-blender-to-export-fbx) to know how to export.**

## How to do

### 1. Using SB3UG to export FBX

Select the Mesh you want to export (select SkinnedMeshRenderer or MeshRenderer), then click Export. If you want to export multiple meshes under the same Animator, hold Ctrl and select multiple Mesh and then click Export.

<img alt="c1p1" src="https://github.com/user-attachments/assets/8d190426-17f6-4405-b16d-cabf2757841e" />

### 2. Using Blender to import FBX

FBX import settings (mainly scale by 100, other settings should not be changed)

<img alt="c1p2" src="https://github.com/user-attachments/assets/addbaa97-95e8-49b4-940e-c2f58080b8d1" />

There are two things we need to do after importing:

a. Set the parent of the mesh to the bone you want to specify under [xx]\_o\_[xx] layer

b. Correct the origin of the bound mesh globally back to the imported position

#### Set the mesh as a child of the bone you specified under [xx]\_o\_[xx]

<img alt="c1p3" src="https://github.com/user-attachments/assets/d17bd30c-f939-4224-8211-298a27e7e0a3" />

When you make special state meshes (half-clothing in MOD), you need to put the meshes under the bone with the specified name according to the official style to ensure loading correctly in game. If you are currently practicing or have no plans to make special state meshes, you can specify the location at anywhere, **as long as it is under [xx]\_o\_[xx]** layer.

#### How to correctly set parent relationships in Blender

a. Select the mesh and set the bone in the Data tab.

<img alt="c1p4" src="https://github.com/user-attachments/assets/43a16a05-3d1c-4893-8451-83d653ce7a32" />

b. Correct the offset after set parent relationships.

This offset is causing by when Blender binds bones, it binds the child to bone's tail instead of the bone's head.

<img alt="c1p5" src="https://github.com/user-attachments/assets/3ba9492e-5bb6-497b-806a-349a594b57ec" />

So we have to subtract the length of your binding bone (**usually is 0.01 but there will be other values**) from the y-axis in the [Transform] of the [Object] tab. This situation usually happened on SVS and HC official models, and you must check and reset it every time. Otherwise, the mod you export will be offset, causing model penetration or other problems.

<img alt="c1p6" src="https://github.com/user-attachments/assets/7e9df3b2-7f9a-4d8e-8759-a8fb4647b245" />

In this way, we have handled the relationship between the mesh and the bones.

### 3. Using Blender to export FBX

Although Unity can seamlessly support .blend files, but I still recommended you to use FBX files for data transfer, because FBX files exported according to this specification can also import to game mod file by using SB3UG. When you find model weight bugs or penetration and fixed them after packaging, using new FBX to directly replace the old mesh file through SB3UG is more efficient than let unity pack the abdata again.

You just need to select the mesh and its armature, and then export it according to the following configuration.

<img alt="c1p7" src="https://github.com/user-attachments/assets/7eb41a96-1543-4905-af44-06294f05ba0e" />