## Character Modding Tools

The in-game character import tool is not yet ready.  
Check the vote update [Modding Character Tool Update](https://github.com/xavier150/MMVS/wiki/Modding-Character-Tool-Update)


***


## Character Modding (Code Injection Notes)
Since update v0.4.5.1, the game supports character modding through code. This page provides basic notes for modders familiar with code and asset injection in Unreal Engine.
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