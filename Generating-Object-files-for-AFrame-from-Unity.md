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

8ee2cd8f5fd1.png">

# Exporting as glb or gltf
Click exprot glb
<img width="797" alt="image" src="https://user-images.githubusercontent.com/10234268/215371203-3ec98844-07de-4519-b28c-9acc6511b4d6.png">

# Adding assets from the Unity Store
## Go to the unity store website
https://assetstore.unity.com/

## Search for the desired object such as couch
<img width="600" alt="image" src="https://user-images.githubusercontent.com/10234268/218615189-6fe0b76b-9299-45b9-81ef-2d14030acb50.png">
Note: I clicked the free checkmark since free is nice for proof of concept

## Then you click on what you want and then click on the add to my asset button
<img width="600" alt="image" src="https://user-images.githubusercontent.com/10234268/218615274-9dd13b0d-1a45-49e9-991c-7d7b3bcb4a05.png">

## Open Unity click Window -> Package Manager
<img width="603" alt="image" src="https://user-images.githubusercontent.com/10234268/218615809-26332225-161e-472a-8c46-704915b498aa.png">

## Click My Assets and look for the asset that you added above:
Note: I added Low Poly Simple Furniture FREE instead of the one shown above

## Click Download and then Import to project
Note: I already downloaded it so it says re-Download, but it should be in the same spot
<img width="603" alt="image" src="https://user-images.githubusercontent.com/10234268/218615821-260d2011-977e-40d4-b08c-328c4085e82f.png">

## Add the assets to the project
The assets should show up in the bottom in the Project Menu. In my case, I downloaded the Low Poly Furniture which is available as one of the directories
<img width="792" alt="image" src="https://user-images.githubusercontent.com/10234268/218615926-eed8de4d-9b86-4e8e-9eba-d27f8b5fa9a3.png">


## Add the assets to the scren
You can now open up the directories and look for the prebuilt models, you can then drag them into the scene as shown in the image
<img width="1922" alt="image" src="https://user-images.githubusercontent.com/10234268/218616080-8004f398-cd59-4567-8eea-e34d1a6d1c0b.png">

# Exporting the FBX file to OBJ file
## Note: Note OBJ Files are no longer used, follow the directions for GLB files above
Click export -> Wavefont obj file  
<img width="1922" alt="image" src="https://user-images.githubusercontent.com/10234268/213938293-323d1a64-3159-4cfc-91d3-b7cb2aa0c669.png">

Save to the appropriate place and click exportfront obj  
<img width="798" alt="image" src="https://user-images.githubusercontent.com/10234268/213938327-7e4a7a1d-7eb8-46dd-abb6-1155ba23e6dc.png">

# Attempts to export obj file with color
Click export -> Wavefront obj file
Select the colors and triangulated mesh on the side
<img width="531" alt="image" src="https://user-images.githubusercontent.com/10234268/215002817-aa162d91-c5d3-44f5-a919-

