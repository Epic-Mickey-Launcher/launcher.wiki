# How to create a mod for the EML Mod Index.

EML Mods are automatically installed without user intervention due to all of our mods sharing the same general file structure / metadata, you can generate a mod template with the correct file structure and metadata by using our built-in generator.

**This document won't go into how to actually mod the game, just how to upload a mod to our index. You'll have to look elsewhere for a proper modding tutorial.**

## How to use the built-in mod template generator
*Go to the **'Settings'** tab.*

<img width=40% src="https://github.com/user-attachments/assets/29b45be6-c492-4796-97ff-7c5842d6527f"/>

*Press the **'Create Mod Template'** button*

<img width=10% src="https://github.com/user-attachments/assets/6ad2f008-3603-4da9-b1d3-4d790fa97ea6"/>

*Fill out the necessary prompts and set an icon. The icon **must be a PNG file.***

<img width=20% src="https://github.com/user-attachments/assets/3f38ff99-1b9d-45e8-981b-7b1c4582b37d"/>

*After pressing Generate and selecting an **empty** folder, a File Explorer window will open with the generated mod template.*

<img width=30% src="https://github.com/user-attachments/assets/83443b30-aa1a-4e55-aa65-8189ff47bbe4"/>

## Understanding the File Structure

The file structure is quite easy to understand; Depending on what game/platform you generated the mod for, the generator will automatically create the folders required for that specific combo (ex: (files, textures) for EM1 Wii, (files) for EM2 PC)
```
-- Custom Game Files ("files" folder):
-Wii: <Game Directory>/DATA/files 
-PC (EM2): <Game Directory>/
-PC (EMR): <Game Directory>/recolored/Content

-- Custom Texture Files ("textures" folder)
-Wii Only: <Dolphin Config>/Load/Textures/<Game ID>

-- Custom Scripts Folder ("scripts" folder) 
-NOTE: Upon the game being added, EML will automatically inject UE4SS into EMR to allow custom scripts for modders.
Treat this folder like you would the 'Mods' folder. EML will also automatically add all mods in the folder to the 'mods.txt' list.
-EMR PC Only: <Game Directory>/recolored/Binaries/Win64/Mods
```

## Packaging the Mod
You need to package the mod into an archive format before uploading it, nearly every modern standard of archives are supported by EML, but I recommend you either use .ZIP or .TAR.GZ for simplicity's sake.

<img width=30% src="https://github.com/user-attachments/assets/ac9fb257-a93f-4420-aeaa-ded11e077c7c"/>

*Do **NOT** compress the folder where all the files are, select all the mod structure files and compress them that way, EML will not be able to read your mod if the mod files are not at the root of the archive.*

## Uploading the Mod
This is the last, and easiest step!

<img width=40% src="https://github.com/user-attachments/assets/316ed20c-0599-429c-862a-04bd16c01246"/> 

*Go to the **'Mods'** Tab*

<img width=40% src="https://github.com/user-attachments/assets/cb56831b-d657-408a-bea9-c60d991cea68"/> 

*Press the **Upload** button.*

<img width=20% src="https://github.com/user-attachments/assets/e09d12bc-aaaa-4eda-b5dd-65190945caed"/> 

*Press the bigger **Upload** button.* 
 
After selecting your mod archive, given that everything was verified and went through correctly, you'll see your mod on the mod index shortly after uploading, alongside a message from the system.

![image](https://github.com/user-attachments/assets/af9401c6-297a-4380-955f-7650d8e3b1a5)
![image](https://github.com/user-attachments/assets/43357078-c5ab-456d-be1c-219e70a2d71b)

## Owner Controls

As a mod author, you get two administrative buttons to control your mod:

<img width=30% src="https://github.com/user-attachments/assets/530cb3e6-c3da-460f-b45e-1485c8b13b7b"/> 

The **'Delete'** button will completely remove your mod from the index.

The **'Update'** button will bring you back to the big upload button from earlier, where you can upload your updated mod.

 