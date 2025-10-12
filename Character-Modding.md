## Character Modding Tools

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

# Character Skeleton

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

