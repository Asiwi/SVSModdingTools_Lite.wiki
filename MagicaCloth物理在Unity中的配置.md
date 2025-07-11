在Unity中配置MagicaCloth的物理非常容易，通常你只需要遵循如下步骤即可。

## 发型 (BO part)

a.在头发的prefab中找到要添加物理效果的骨骼链，并选取首端第一根骨骼

b.然后添加MagicaBoneCloth的Component

![5](https://github.com/user-attachments/assets/c14ce045-497e-443c-b36f-b2d436f0281d)

c.在Root List中添加首端第一根骨骼，并在Cull Renderer List中添加头发的网格

d.在Preset中选择你需要的预设（通常预设已经足够满足你的使用），点击Create即可完成物理的创建

![6](https://github.com/user-attachments/assets/8489a2c8-b4b4-47ac-8426-fe44a43f6afc)

## 衣服 (CO part)

对于SVS和HC来说，如果你没有使用额外的第三方插件（目前也没有），一般衣服使用的是官方预定义骨骼，创建方式与发型类似但稍有不同。

a.选中衣服prefab中最顶端的对象

b.添加MagicaBoneCloth的Component

c.在Root List中添加首端第一根骨骼，但是不需要配置Cull Renderer List

d.选择需要的Preset后，点击Create即可完成物理的创建

![7](https://github.com/user-attachments/assets/ddf5c3b5-feb1-444f-bc50-88f013492a3a)

### 关于衣服物理的一些备注

如果你制作的是裙子，你需要为8条裙子骨骼的第一个骨骼都添加进MBC的配置文件，Preset通常选择DynamicBoneStyle_NormalSkirt即可。

对于衣服还有哪些骨骼可以定义的物理效果，在官方的body中我们可以大概看个究竟。

除了常见的的cf\_j\_sk\_[]\_[]外，我们还可以定义：

胸前配饰cf\_j\_spinesk\_[]的链

![image](https://github.com/user-attachments/assets/8414f314-507b-495c-a6a7-bde8c976c467)

后肩披风cj\_j\_backsk\_[LCR]\_[]的链

![image](https://github.com/user-attachments/assets/e5a74c27-62f6-413e-b14a-38e45b58c2d7)

振袖cf\_j\_armsk\_L\_[]\_[]的链，**这里官方骨骼名称错误右侧对应的骨骼名称为（cf\_j\_armsk\_L\_[]\_[] 1）**

![image](https://github.com/user-attachments/assets/0be861a4-8f08-4e1a-b2e6-02bdde2d483d)

另外还有手部的cf\_j\_handsk\_[LR]\_[]和胸前的cf\_s\_shoulder\_sk\_f\_[LR]，**✳原则上尾缀带sk的骨骼，都是可以试着上物理的骨骼**

## 饰品 (AO part)

饰品的物理配置方式与头发完全相同，并且HC和SVS已验证过完全支持饰品使用MBC物理，因为官方样例全部使用的是DynamicBone所以可能会给大家造成饰品不支持MBC的错觉。


# MagicaCloth physics system configuration in Unity

It is very easy to configure the MagicaCloth physics in Unity. Generally you only need to follow the steps below.

## Haircut (BO part)

a.Find the bone chain to which you want to add physical effects in your hair mod prefab and select the first bone

b.Then add the MagicaBoneCloth Component

![5](https://github.com/user-attachments/assets/c14ce045-497e-443c-b36f-b2d436f0281d)

c.Add the first bone to the RootList then add the hair mesh to the CullRendererList

d.Select the Preset (usually the diffualt preset is enough to cope with your case), and click Create to complete the creation of physics

![6](https://github.com/user-attachments/assets/8489a2c8-b4b4-47ac-8426-fe44a43f6afc)

## Cloth (CO part)

For SVS and HC, if you are not using additional 3rd party bone add plugins (It does not exist at the time of writing this) , clothes use the official predefined armature, created in a similar way to hair mod but slightly different.

a.Select the toplayer object in the cloth prefab

b.Add MagicaBoneCloth Component

c.Add the first bone to the Root List, but there is no need to configure the Cull Renderer List

d.After selecting the Preset, click Create to complete the physical creation.

![7](https://github.com/user-attachments/assets/ddf5c3b5-feb1-444f-bc50-88f013492a3a)

### Some cloth physics tips

If you are making a skirt, you need to add all 8 head of skirt bones into MBC configration Root List. The Preset usually select DynamicBoneStyle_NormalSkirt.

As for what other bones can define the physical effects of clothes, we can take a general look at the official body bone.

In addition to the common cf\_j\_sk\_[]\_[], we can also define:

Chest accessories cf\_j\_spinesk\_[]

![image](https://github.com/user-attachments/assets/8414f314-507b-495c-a6a7-bde8c976c467)

Back Shoulder Cape cj\_j\_backsk\_[LCR]\_[]

![image](https://github.com/user-attachments/assets/e5a74c27-62f6-413e-b14a-38e45b58c2d7)

The chain of the furisode cf\_j\_armsk\_L\_[]\_[], the official bone name here is wrong. **The corresponding bone name on the right is (cf\_j\_armsk\_L\_[]\_[] 1)**

![image](https://github.com/user-attachments/assets/0be861a4-8f08-4e1a-b2e6-02bdde2d483d)

There are also cf\_j\_handsk\_[LR]\_[] for the hands and cf\_s\_shoulder\_sk\_f\_[LR] for the chest. **✳In principle, all bones with the suffix sk are bones that can try to added physics**

## Accessory (AO part)

The physical configuration of accessory is exactly same as that of hair, and HC and SVS have verified that they fully support using MBC physics for accessory. Because all official samples use DynamicBone, it may give people the impression that accessories do not support MBC.