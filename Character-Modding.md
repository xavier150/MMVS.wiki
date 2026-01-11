## In-Game Character Import Tool

The in-game character import tool is not yet ready.  
Check the vote update [Modding Character Tool Update](https://github.com/xavier150/MMVS/wiki/Modding-Character-Tool-Update)


***


## Character Modding (Code Injection Notes)
Since update v0.4.6, the game supports character modding through code. This page provides basic notes for modders familiar with code and asset injection in Unreal Engine.
(If you already know how to inject code and assets into Unreal Engine-based projects.)

To create a custom character mod config, inherit from the following UDataAsset class:
`CharacterConfig/TagCharacterModConfig.h`
```c++
UCLASS(BlueprintType)
class TAGGAME_API UTagCharacterModConfig : public UDataAsset
{
	GENERATED_BODY()
	
public:

	//Info
	UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Character - Info")
	FText CharacterName;

	UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Character - Info")
	FText CharacterDescription;

	UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Character - Info")
	UTexture2D* CharacterPicture;


	//Fullbody (TPV) cosmetic actor
	UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Character - Cosmetic Actor")
	TSubclassOf<AActor> CharacterFullbodyCosmeticActor;

	//Fullbody (FPV) cosmetic actor
	UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Character - Cosmetic Actor")
	TSubclassOf<AActor> CharacterFullbodyCosmeticActorFPV;
};
```

You can assign the config to the player using this code:
```c++
APawn* Pawn = UGameplayStatics::GetPlayerPawn();
UTagCharacterConfigComponent* ConfigComponent = Cast<UTagCharacterConfigComponent>(Pawn->GetComponentByClass(UTagCharacterConfigComponent::StaticClass()));
ConfigComponent->AddCharacterModConfig(CharacterModConfig);
```

![image](https://github.com/user-attachments/assets/2cd58982-8280-4d2c-8b4a-9ac3452a50be)
![image](https://github.com/user-attachments/assets/02bcc6d3-de2b-4f0c-a4a4-5ca440f25654)

I don't know how to do code injection, but you can add details if you want.


# Character Modding (Editor and SDK)

The sdk is currently not ready. The following notes are set for later when the SDK is available.
Check the vote update [Modding Character Tool Update](https://github.com/xavier150/MMVS/wiki/Modding-Character-Tool-Update)

## Blender to Unreal Engine
Before all try to have a clean working file, with correct names and hierarchy. 
No xxx.001 names, in objects, bones, materials, etc.
This will avoid you many problems later.

Download and install the add-on [Blender For Unreal Engine](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Download-And-Installation).

1. Select the Armature you want to export.
2. Open the Tool panel in 3D View (N), enlarge it.
3. Open Unreal Engine Panel > Object > General.
4. Set the export Type property to "Export Recursive"
5. Set the Export Procedure property to "Blender Standard (glTF 2.0)
![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/6355b08b-d362-4f15-894c-3c5322fa6644)  

More details: [Skeletal Meshs ‐ Quick Start](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Skeletal-Meshs-%E2%80%90-Quick-Start)

Now in Object -> Misc -> Material
Check Import Materials, Import Textures.
(I strongly recomand to do that at the first import then uncheck material and textures.)

Note: In most of case you alos need to check Invert Normal Maps.
Blender use OpenGL normal maps while Unreal Engine use DirectX normal maps.
Invert the green channel fix the issue.
(I strongly recomand to always use OpenGL normal maps for all tools)

If your character use different parts (Body, Clothes, Accessories, etc.) you have to use modular skeletal mesh. -> [Modular skeletal mesh](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Modular-skeletal-mesh)

The most simple is to use several collections for each part of the character.
- Body
- Shoes
- Hat

Or use several collections for each character mix 
- Body + Clothes + Accessories
- Body + Accessories
- etc.

<img width="1042" height="893" alt="image" src="(https://github.com/user-attachments/assets/b686e73c-e982-475b-8b7d-f819406b15a4)"/>

Now in the export panel -> Nomenclature
Set the value Unreal Import Module to "MMVS_ModsRoot"
Set the value Unreal Import Location to "Characters/[CharacterName]_Character/Meshes"
(This avoids conflicts with other mods and characters)

When it done please check to potential problems with the Check Potential Issues button.
This will check all common problems and how to fix them.
Then if all is clean you can export the character.

1. In the export panel click on "Export For Unreal Engine" 
2. Copy import script with "Copy import script (Assets)"  
![image](https://user-images.githubusercontent.com/7216958/235933414-a6de54c3-df9a-4528-9020-cee5ccaa0258.png)  

3. In Unreal Engine paste with Ctrl+V in console and press enter.  
![image](https://user-images.githubusercontent.com/7216958/235933825-f562351f-b5a2-49a1-a0c6-0f68b3db8985.png)


## Materials and Textures
Now in MMVS_ModsRoot/Characters/[CharacterName]_Character/Meshes
You can find all the imported assets.

Depending how you setup the materials and textures in Blender it possible the gltf didn't export and import them correctly. You can remove all try to fix in Blender and re-export/import.
Or you can fix that manually by exporting the textures from Blender and recreate the materials in Unreal Engine.

If a material use procedural it may better to bake the texture than fully recreate it in Unreal Engine.
Check the vote update [Modding Character Tool Update](https://github.com/xavier150/MMVS/wiki/Modding-Character-Tool-Update)

<img width="1815" height="444" alt="image" src="https://github.com/user-attachments/assets/aa76c42d-854e-4727-ab15-386525569e96"/>

Useful tuto: [How to bake textures in Blender](https://youtu.be/ikeC0MXZBKE?si=TSn57nVs8jm9mS7f)

When it done move all the materials to MMVS_ModsRoot/Characters/[CharacterName]_Character/Materials
All the textures to MMVS_ModsRoot/Characters/[CharacterName]_Character/Textures

## Character Actor
Create a new "BP" folder for the character blueprint and game logic in MMVS_ModsRoot/Characters/[CharacterName]_Character/BP

## Character Size
Please use a common human size for the character.
If you chracter should be giant or tiny you can scale it in game directly.


## Character Skeleton

### Twist bones and multi bones limb
The IK retargeting in Unreal Engine 5.4 produces weird results when a straight limb segment change the number of bones between the source and target skeletons.  
This is because the FK phases that will try to curve all bone to match the source animation.

We want the limb to stay straight, so it better to use a single bone per limb segment.  
If you use twist bones that not an issue you just have to reparent the bone chain the not include them in the IK Rig chain.

Before:  
<img width="418" height="679" alt="image" src="https://github.com/user-attachments/assets/44e40a33-0f35-4c40-bb27-aa9e34a7303f" />
<img width="480" height="240" alt="image" src="https://github.com/user-attachments/assets/dc8815c7-1407-488c-91e1-789633d5078f" />

After:  
<img width="352" height="603" alt="image" src="https://github.com/user-attachments/assets/efc5864b-f7e8-4b51-98a9-8dd702d34102" />
<img width="436" height="236" alt="image" src="https://github.com/user-attachments/assets/a3be37b0-8586-4b65-b680-e6d4b72b2e1e" />

