在Unity中配置MagicaCloth的物理非常容易，通常你只需要遵循如下步骤即可。

## 发型 (BO part)

a.在头发的prefab中找到要添加物理效果的骨骼链，并选取首端第一根骨骼

b.然后添加MagicaBoneCloth的Component

![1](https://github.com/user-attachments/assets/c9071efb-d07d-4d29-9da3-540750d78029)

c.在Root List中添加首端第一根骨骼，并在Cull Renderer List中添加头发的网格

d.在Preset中选择你需要的预设（通常预设已经足够满足你的使用），点击Create即可完成物理的创建

![2](https://github.com/user-attachments/assets/cd2aaf98-b9d0-4493-ac9c-48815f4863e6)

## 衣服 (CO part)

对于SVS和HC来说，如果你没有使用额外的第三方插件（目前也没有），一般衣服使用的是官方预定义骨骼，创建方式与发型类似但稍有不同。

a.选中衣服prefab中最顶端的对象

b.添加MagicaBoneCloth的Component

c.在Root List中添加首端第一根骨骼，但是不需要配置Cull Renderer List

d.选择需要的Preset后，点击Create即可完成物理的创建

![3](https://github.com/user-attachments/assets/a08c0c82-f136-4793-b035-8a6ef20c0b66)

### 关于衣服物理的一些备注

如果你制作的是裙子，你需要为8条裙子骨骼的第一个骨骼都添加进MBC的配置文件，Preset通常选择DynamicBoneStyle_NormalSkirt即可。

对于衣服还有哪些骨骼可以定义的物理效果，在官方的body中我们可以大概看个究竟。

除了常见的的cf\_j\_sk\_[]\_[]外，我们还可以定义：

胸前配饰cf\_j\_spinesk\_[]的链

<img alt="4" src="https://github.com/user-attachments/assets/e52cf08f-d0ba-4dfe-9e7d-2b3a63f37c00" />

后肩披风cj\_j\_backsk\_[LCR]\_[]的链

<img alt="5" src="https://github.com/user-attachments/assets/cedbfbcd-ad20-4e78-878c-0313ab5338b4" />

振袖cf\_j\_armsk\_L\_[]\_[]的链，**这里官方骨骼名称错误右侧对应的骨骼名称为（cf\_j\_armsk\_L\_[]\_[] 1）**

<img alt="6" src="https://github.com/user-attachments/assets/8e31f054-cd03-497f-aec6-f5fd4fb60235" />

另外还有手部的cf\_j\_handsk\_[LR]\_[]和胸前的cf\_s\_shoulder\_sk\_f\_[LR]，**✳原则上尾缀带sk的骨骼，都是可以试着上物理的骨骼**

<img alt="7" src="https://github.com/user-attachments/assets/8e163817-738d-4cc8-990f-01ebfab7c989" />

## 饰品 (AO part)

饰品的物理配置方式与头发完全相同，并且HC和SVS已验证过完全支持饰品使用MBC物理，官方之所以使用DynamicBone是因为官方没有写MagicaCloth的禁用代码，当你配置MagicaCloth的物理后，你配置的FKBone功能将失效！如果你需要FKBone的功能，请配置DynamicBone物理而不是MagicaCloth的物理。