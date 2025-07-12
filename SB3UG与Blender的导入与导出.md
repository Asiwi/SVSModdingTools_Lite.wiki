## 废话

诚然，再怎么样也是要用官方的骨骼和网格作为权重参考的，所以这里用一种相对简单的办法来进行导入和导出操作。

这个页面主要介绍的是：

1.用SB3UG对官方模型进行导出

2.将导出的网格导入Blender并正确设置网格与骨骼的父子关系

3.使用Blender进行FBX的导出以供SB3UG或Unity直接使用

**如果你是自己进行建模或仅仅使用官方模型进行权重传递，不打算使用官方网格改模后放入游戏加载，直接看[第三步Blender导出](https://github.com/Asiwi/SVSModdingTools_Lite/wiki/SB3UG%E4%B8%8EBlender%E7%9A%84%E5%AF%BC%E5%85%A5%E4%B8%8E%E5%AF%BC%E5%87%BA#3-blender%E5%AF%BC%E5%87%BA%E9%83%A8%E5%88%86)即可。**

## 怎么操作

### 1. SB3UG的导出部分

选中你要导出的Mesh（选中SkinnedMeshRenderer或者MeshRenderer），然后点Export即可。如果要导出同Animator下多个网格按住Ctrl复选Mesh再点击Export即可。

<img alt="c1p1" src="https://github.com/user-attachments/assets/8d190426-17f6-4405-b16d-cabf2757841e" />

### 2. Blender的导入部分

FBX的导入设定（主要就是缩放100，其他的不用动也最好不要动）

<img alt="c1p2" src="https://github.com/user-attachments/assets/addbaa97-95e8-49b4-940e-c2f58080b8d1" />

我们导入后需要做的事有两件：

a.将网格的父级设定为[xx]\_o\_[xx]下你要指定的骨骼

b.将绑定后的网格的原点在全局中修正回导入的位置

#### 导入后将网格设定为[xx]\_o\_[xx]下你要指定的骨骼的子项

<img alt="c1p3" src="https://github.com/user-attachments/assets/d17bd30c-f939-4224-8211-298a27e7e0a3" />

当你制作了特殊状态的网格（不同部位的半脱），你就需要将网格按官方样式放到指定名称的骨骼层级下以保证游戏顺利读取。如果你目前处于练手或没有计划制作特殊状态网格时，你可以随意指定位置，只要保证在[xx]\_o\_[xx]下级即可。

#### 在Blender中正确指定父级骨骼的方法

a.选中网格，并在数据选项卡内设定好骨骼。

<img alt="c1p4" src="https://github.com/user-attachments/assets/43a16a05-3d1c-4893-8451-83d653ce7a32" />

b.修正绑定后的偏移。

这部分偏移是因为Blender在绑定骨骼时，默认将子项绑定在骨骼末端，

<img alt="c1p5" src="https://github.com/user-attachments/assets/3ba9492e-5bb6-497b-806a-349a594b57ec" />


所以我们要在[物体]选项卡中[变换]里的y轴减去你绑定骨骼的长度（通常是0.01,但是不总是0.01，以骨骼长度为准），在导出的SVS和HC模型上一定会有这个偏移，每次**必须**要进行检查归位。不然你导出的mod就会产生偏移导致穿模或其他问题。

<img alt="c1p6" src="https://github.com/user-attachments/assets/7e9df3b2-7f9a-4d8e-8759-a8fb4647b245" />

这样我们就将网格和骨骼的关系处理好了。

### 3. Blender导出部分

虽然Unity可以无缝支持Blend文件，但是仍旧建议使用FBX文件进行传递，因为按照此规范导出的FBX文件也可以直接使用SB3UG进行导入。对于封装后再修正的模型权重bug或穿模，使用FBX在SB3UG中直接替换旧的网格文件比用unity重新封装一遍文件效率更高。

选中要导出的网格和它绑定的骨骼，并按照以下配置导出即可。

<img alt="c1p7" src="https://github.com/user-attachments/assets/7eb41a96-1543-4905-af44-06294f05ba0e" />
