# <img align="right" width=128, height=128 src="https://github.com/Vaei/PredictedMovement/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> **MODIFIERS DO NOT EXIST YET AND ARE NOT READY**
> <br>*This guide is not ready either, its just notes!*

<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>
<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>
# TODO External vs Predicted

# TODO Enum Level vs FGameplayTag Level

## ModifierMovement

Add enum pertaining to each modifier type, e.g.:
```cpp
enum class EBoostLevel : uint8
{
    None,
    Level1,
    Level2,
}
```

Change:
```cpp
const FGameplayTag& GetBoostLevel() const
{
	return Boost.GetModifierLevel();
}
```
To:
```cpp
EBoostLevel GetBoostLevel() const
{
	return Boost.GetModifierLevel<EBoostLevel>();
}
```

Remove:
```cpp
// Init boost levels
Boost.ModifierLevelTags.AddTagFast(FModifierTags::Modifier_Type_Buff_Boost_25);			// 1.25x Speed Boost
Boost.ModifierLevelTags.AddTagFast(FModifierTags::Modifier_Type_Buff_Boost_50); 		// 1.50x Speed Boost
Boost.ModifierLevelTags.AddTagFast(FModifierTags::Modifier_Type_Buff_Boost_75); 		// 1.75x Speed Boost

BoostLevels.Add(FModifierTags::Modifier_Type_Buff_Boost_25, { 1.25f });
BoostLevels.Add(FModifierTags::Modifier_Type_Buff_Boost_50, { 1.50f });
BoostLevels.Add(FModifierTags::Modifier_Type_Buff_Boost_75, { 1.75f });
```
Add:
Properties for your enum levels, e.g.:
```cpp
UPROPERTY(Category="Character Movement: Walking", EditAnywhere, BlueprintReadWrite)
FMovementModifierParams BoostLevel1;
```

![image](https://github.com/user-attachments/assets/c0d57644-79be-4d0d-ad1d-91496e906e3e)


# TODO

TODO!

You can use an enum instead of gameplay tags for levels. This requires some restructuring but is easy to achieve. It is likely to be more performant than doing gameplay tag look-ups, and can prevent designers arbitrarily adding more levels without proper consultation.

The primary benefit of gameplay tags is these can be added and removed in BP, whereas enum options cannot be.

Declare an enum for your levels. Add separate movement attributes for each enum instead of the TMap<FGameplayTag, float>. Feel free to remove the `FGameplayTagContainer` with Levels assigned as well.

Every function in `AModifierCharacter` that takes an `FGameplayTag Level` should be converted to `EMyEnum Level` and then cast to and from uint8 like so:

```cpp
int32 AModifierCharacter::GetNumBoostsByLevel(EBoost BoostLevel) const
{
	return ModifierMovement ? ModifierMovement->Boost.GetNumModifiersByLevel(static_cast<uint8>(BoostLevel)) : 0;
}
```

TODO can use for single activation only without levels but better to use compressed flags set MaxModifiers to 0 TODO

# Client Authority

TODO Explain why it exists and how its implemented

TODO Explain that you will see de-syncs because we de-sync to send snare, however our position itself does not snap/de-sync