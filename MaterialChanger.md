# License
このスクリプトはMITライセンスで提供致します。  
This script is provided under the MIT license.
***
# Usage
SelectModeを選択し、Skinned Mesh RendererコンポーネントまたはアバターのRootオブジェクトとTargetFolderを指定してApplyボタンを押すと指定された全てのSkinned Mesh RendererコンポーネントのマテリアルをTargetFolder直下にあるマテリアルに差し替えます。  
Select "Select Mode", specify the Root object and Target Folder of Skinned Mesh Renderer component or avatar, and click the Apply button to replace the material of all specified Skinned Mesh Renderer components with the material directly under Target Folder.

## Select Mode
* Skinned Mesh Renderer
  手動でSkinned Mesh Rendererを指定します。複数指定が可能です。  
  Manually specify the Skinned Mesh Renderer. Allows multiple specifications are.
* Avatar Root
  Specifies the avatar's Root object. The skinned mesh renderer materials for all objects under the avatar's Root object have been changed.