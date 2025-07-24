Once you have configured correctly and successfully constructed the abdata file by using AssestBundleBrowser, you can then proceed to the final step in SB3UG.
This part requires basic knowledge of SB3UG. If you don't understand what I'm saying or what I'm doing, you need to read [How to use Sb3UGS](https://github.com/enimaroah-cubic/Sb3UGS/wiki)

## 1. Drag your constructed MOD file into SB3UG

![1](https://github.com/user-attachments/assets/4a148f90-e806-49b4-9056-a0937391c130)

## 2. Delete the shader in your MOD file and copy the corresponding shader from the official file to your file

![2](https://github.com/user-attachments/assets/03583c7d-a257-4f15-bca1-b049616e73f5)

Of course, you can also directly delete the shader and material and copy an official material to replace the original material directly. When copying the material, the shader and texture will be automatically copied together.

![3](https://github.com/user-attachments/assets/69b67bb8-0d75-4869-9770-c9b983967587)

## 3. Save your file to a location in abdata in the game directory (usually to ensure the cleanliness of the file directory, I recommend that you put it in abdata/char/MOD/)

<img alt="image" src="https://github.com/user-attachments/assets/b56e6ec7-9bdc-4052-96e9-7503bc736114" />

**Please make sure to perform this step to allow sb3 to import texture format data, otherwise you will not be able to import the texture.**

## 4. Open the animator of your mod and modify the shader called in the material correctly.

![4](https://github.com/user-attachments/assets/f75e1b9b-89a2-47cc-b3b1-7e596c3c4b98)

## 5. Import the model texture you made into your mod and config it in material tag (for the definition of different textures in the game, please refer to [here](https://github.com/Asiwi/SVSModdingTools_Lite/wiki/SVS%E4%B8%AD%E5%90%84%E4%B8%AA%E8%B4%B4%E5%9B%BE%E7%9A%84%E5%AE%9A%E4%B9%89)

## 6. Remove unused bones (Key operations that cannot be ignored!)

![5](https://github.com/user-attachments/assets/d23966c5-38e4-43ec-846a-f2642c5bfcf3)

Note! If you have multiple meshes in your animator, you must do this operation for each individual mesh.

***

Now you have actually completed built mod data at this point, but I personally recommend that you clean up the redundant files in the mod file after you have completed the mod. You can copy all the Animators that have been completely completed in your container to an empty Unity3d file, so that all the unreferenced files will be cleaned up.

![6](https://github.com/user-attachments/assets/2f551d47-425d-4e36-9b2f-b66f05df6d96)

Configure the list file required to call the mod. 

Now your mod is complete and you can package the necessary files and good to go.