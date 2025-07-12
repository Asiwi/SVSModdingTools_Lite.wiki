After you export fbx using blender, you can start packaging it using unity.

1. Drag the fbx file into the asset folder of unity

![1](https://github.com/user-attachments/assets/2eff803c-f35d-48c6-b0ba-09140bfa5e80)

2. Create a prefab , then open it, drag the fbx file into it and completely unpack it

![2](https://github.com/user-attachments/assets/8e59388a-6c63-4797-ba4b-bd3ccbf02823)

3. Adjust the project in fbx according to the official file structure

<img alt="3" src="https://github.com/user-attachments/assets/de9840b1-31fe-44ad-b70a-009455675ae0" />

4. Change the layer of all elements in the prefab to layer 10. If there is no layer in the menu, you need to create a new one. You can fill in A in the remarks

![4](https://github.com/user-attachments/assets/1a8d0398-92bd-4b7c-acb3-cc6aad2e759a)

5. Check whether the root bone of the mesh is setting correct

<img alt="5" src="https://github.com/user-attachments/assets/429dfb88-b1a0-40e8-9e65-6d45d95f7865" />

6. Add the corresponding [script](https://github.com/Asiwi/SVSModdingTools_Lite/tree/master/Scripts) to the top-level element in the prefab

<img alt="6" src="https://github.com/user-attachments/assets/732b183b-06cf-4ec4-b438-310374a28f10" />

7. Fill in the necessary items correctly. If you are not sure about the function of the script items, you can refer to [the description of the properties of scripts in unity](https://github.com/Asiwi/SVSModdingTools_Lite/wiki/%E5%85%B3%E4%BA%8Eunity%E4%B8%AD%E7%9A%84%E4%B8%89%E4%B8%AA%E8%84%9A%E6%9C%AC%E5%90%84%E4%B8%AA%E5%B1%9E%E6%80%A7%E7%9A%84%E8%AF%B4%E6%98%8E)

<img alt="7" src="https://github.com/user-attachments/assets/212a13cd-d765-4fff-84c8-b4da1c036b51" />

8. Add necessary physical effects. For details on how to use MagicaCloth, please refer to [Configuration of MagicaCloth Physics in Unity](https://github.com/Asiwi/SVSModdingTools_Lite/wiki/MagicaCloth%E7%89%A9%E7%90%86%E5%9C%A8Unity%E4%B8%AD%E7%9A%84%E9%85%8D%E7%BD%AE)

9. Open AssetBundleBrowser, drag prefab in, then click Build to generate unity3d files

![8](https://github.com/user-attachments/assets/75604420-00c0-4132-9f09-618a29f5d66f)

10. This will generate the mod file in the directory you set. If you did not change the output path, it will be in this location in the project folder

<img src="https://github.com/user-attachments/assets/61586723-27a8-4886-bc21-3209c87773de" />

To there, you have completed the construction of the mod file.