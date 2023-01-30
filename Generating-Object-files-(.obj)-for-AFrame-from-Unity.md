Softwares used:  
Unity: https://unity.com/download  
Blender: https://www.blender.org/thanks/  

Started with creating a template project: 
Sample -> 3D Sample Scene  
<img width="767" alt="Screenshot 2023-01-22 143620" src="https://user-images.githubusercontent.com/10234268/213936412-950f9739-890b-4163-87dc-9b0ccf38f0ec.png">

# Export unity asset to FBX file
## Setting up install
To export Unity Assets to FBX file, make sure to install the FBX Exporter First
Windows -> Package Manager. Click Packages: Unity Registery and then search FBX:  
https://www.youtube.com/watch?v=-voE4FrU0Ms

<img width="1920" alt="Screenshot 2023-01-22 150221" src="https://user-images.githubusercontent.com/10234268/213937642-e3b42ede-0490-47a9-8c7d-860f69a44d2c.png">

## Exporting an object
Right click on the asset and click FBX export  

<img width="404" alt="image" src="https://user-images.githubusercontent.com/10234268/213938023-1fe4f408-3a18-4fb9-a198-53130474ce31.png">

Make sure to select binary export format since Blender will fail to import ASCII FBX format  
<img width="318" alt="image" src="https://user-images.githubusercontent.com/10234268/213938089-52442d3e-11c0-4a0c-8a03-55ad8d15b081.png">


# Importing FBX to Blender
File -> import -> import fbx  
<img width="472" alt="image" src="https://user-images.githubusercontent.com/10234268/213938152-e3810d57-20ed-4e4d-b159-c3a880a893ba.png">

Select the FBX file and click import  
<img width="798" alt="image" src="https://user-images.githubusercontent.com/10234268/213938190-1dd08e37-281e-4342-a224-06fb9ad165e3.png">

# Exporting the FBX file to OBJ file
## Note: These instructions seem to export non-color
Click export -> Wavefont obj file  
<img width="1922" alt="image" src="https://user-images.githubusercontent.com/10234268/213938293-323d1a64-3159-4cfc-91d3-b7cb2aa0c669.png">

Save to the appropriate place and click exportfront obj  
<img width="798" alt="image" src="https://user-images.githubusercontent.com/10234268/213938327-7e4a7a1d-7eb8-46dd-abb6-1155ba23e6dc.png">

# Attempts to export obj file with color
Click export -> Wavefront obj file
Select the colors and triangulated mesh on the side
<img width="531" alt="image" src="https://user-images.githubusercontent.com/10234268/215002817-aa162d91-c5d3-44f5-a919-8ee2cd8f5fd1.png">

# Exporting as glb or gltf
Click exprot glb
<img width="797" alt="image" src="https://user-images.githubusercontent.com/10234268/215371203-3ec98844-07de-4519-b28c-9acc6511b4d6.png">


