当你配置正确并使用unity成功构造了abdata文件，那么你就可以进行最后的收尾工作了。
这部分需要SB3UG的使用基础，如果你不明白我说的是什么或者看不太明白我做的是什么操作，那么你需要学习[Sb3UGS如何使用](https://github.com/enimaroah-cubic/Sb3UGS/wiki)

## 1. 将你构造好的文件拖入SB3UG内

![1](https://github.com/user-attachments/assets/4a148f90-e806-49b4-9056-a0937391c130)

## 2. 删除你文件中的shader，并从官方文件中复制对应的shader到你的文件里

![2](https://github.com/user-attachments/assets/69b67bb8-0d75-4869-9770-c9b983967587)

当然你也可以直接删除shader和material然后复制官方的一个材质把原有的材质直接替换，复制材质时会自动将它调用的shader和贴图一同复制过来。

![3](https://github.com/user-attachments/assets/03583c7d-a257-4f15-bca1-b049616e73f5)

## 3. 打开你制作mod的animator并将材质其中调用的shader修改正确。

![4](https://github.com/user-attachments/assets/f75e1b9b-89a2-47cc-b3b1-7e596c3c4b98)

## 4. 将你制作的贴图导入到你的mod中并在材质里进行调用（游戏中不同贴图的定义请参考[这里](https://github.com/Asiwi/SVSModdingTools_Lite/wiki/SVS%E4%B8%AD%E5%90%84%E4%B8%AA%E8%B4%B4%E5%9B%BE%E7%9A%84%E5%AE%9A%E4%B9%89)

## 5. 删除多余的骨骼（必要操作）

![5](https://github.com/user-attachments/assets/d23966c5-38e4-43ec-846a-f2642c5bfcf3)

注意！如果你的animator中有多个网格，那么每个独立的网格都必须要进行一次此操作。

***

到这一步实际上你就完成了mod的数据制作，但是我个人建议你在最终完成mod后清理一下mod文件中不用的冗余文件，你可以将你容器中已经完全做好的Animator全部复制到一个空的Unity3d文件中，这样没有被引用的文件就都清理掉了。

![6](https://github.com/user-attachments/assets/2f551d47-425d-4e36-9b2f-b66f05df6d96)

保存你的文件到游戏目录中abdata内的某个地方（通常为了保证文件目录的整洁，我建议你放在abdata/char/MOD/内）

配置好调用mod所需的list文件。

这样你的mod就完工了，可以将必要的文件进行打包并准备发布了。

***

# Replace the Material and other fix in SB3UG and complete the mod build

Once you have configured correctly and successfully constructed the abdata file by using AssestBundleBrowser, you can then proceed to the final step in SB3UG.
This part requires basic knowledge of SB3UG. If you don't understand what I'm saying or what I'm doing, you need to read [How to use Sb3UGS](https://github.com/enimaroah-cubic/Sb3UGS/wiki)

## 1. Drag your constructed MOD file into SB3UG

![1](https://github.com/user-attachments/assets/4a148f90-e806-49b4-9056-a0937391c130)

## 2. Delete the shader in your MOD file and copy the corresponding shader from the official file to your file

![2](https://github.com/user-attachments/assets/69b67bb8-0d75-4869-9770-c9b983967587)

Of course, you can also directly delete the shader and material and copy an official material to replace the original material directly. When copying the material, the shader and texture will be automatically copied together.

![3](https://github.com/user-attachments/assets/03583c7d-a257-4f15-bca1-b049616e73f5)

## 3. Open the animator of your mod and modify the shader called in the material correctly.

![4](https://github.com/user-attachments/assets/f75e1b9b-89a2-47cc-b3b1-7e596c3c4b98)

## 4. Import the model texture you made into your mod and config it in material tag (for the definition of different textures in the game, please refer to [here](https://github.com/Asiwi/SVSModdingTools_Lite/wiki/SVS%E4%B8%AD%E5%90%84%E4%B8%AA%E8%B4%B4%E5%9B%BE%E7%9A%84%E5%AE%9A%E4%B9%89)

## 5. Remove unused bones (Key operations that cannot be ignored!)

![5](https://github.com/user-attachments/assets/d23966c5-38e4-43ec-846a-f2642c5bfcf3)

Note! If you have multiple meshes in your animator, you must do this operation for each individual mesh.

***

Now you have actually completed built mod data at this point, but I personally recommend that you clean up the redundant files in the mod file after you have completed the mod. You can copy all the Animators that have been completely completed in your container to an empty Unity3d file, so that all the unreferenced files will be cleaned up.

![6](https://github.com/user-attachments/assets/2f551d47-425d-4e36-9b2f-b66f05df6d96)

Save your file to a location in abdata in the game directory (usually to ensure the cleanliness of the file directory, I recommend that you put it in abdata/char/MOD/)

Configure the list file required to call the mod. 

Now your mod is complete and you can package the necessary files and prepare to publish them.