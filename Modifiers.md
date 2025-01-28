# <img align="right" width=128, height=128 src="https://github.com/Vaei/PredictedMovement/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> **MODIFIERS DO NOT EXIST YET AND ARE NOT READY**
> <br>*This guide is not ready either, its just notes!*

<br><br><br><br><br><br><br><br><br>

# Activating Modifiers

Simply call `Boost()` / `RemoveBoost()`, `SlowFall()` / `RemoveSlowFall()`, `Snare()` / `RemoveSnare()` on `AModifierCharacter` and supply the desired level.

# Local Predicted vs Server Initiated

If we apply a modifier to ourselves via input or from walking into a trigger volume that exists in the world, then we can active the modifier as local predicted. This means we won't experience any unexpected de-sync.

If someone else applies a modifier to ourselves, or it's from a non-predicted event, then it must be applied by the server and is sent as a correction to the client it was applied to, in other words.

Generally Boost and SlowFall are Local Predicted and Snare is Server Initiated, as Snare stems from a damage event that would be calculated on the server only and not predicted.

However, there are exceptions to this, for example casting SlowFall spell on another player or an AoE Boost spell, in that case Server Initiated implementations would be required. These are not included for you; they would be a duplicate of Snare, and you would want to override the get level functions to factor in both types. This is extremely advanced C++ implementation only.

# Enum Level vs FGameplayTag Level

> [!IMPORTANT]
> Advanced C++ users only. This is not covered in detail, but it should be enough to get you started and get the general idea.

Using gameplay tags requires looking up gameplay tags from a `TArray<FGameplayTag>`, whereas an enum doesn't require any lookup. It is unlikely this has any meaningful performance impact, however it is currently unmeasured.

Using gameplay tags allows designers to add or remove levels themselves, whereas using an enum requires it to be declared in C++.

> [!TIP]
> In a large production project we opted for enum levels to ensure cohesiveness and require a discussion around changing levels. It helped keep things clean. In a smaller or solo project being able to rapidly add/remove tags has a lot of potential also.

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

# TODO Client Authority

TODO Explain why it exists and how its implemented

TODO Explain that you will see de-syncs because we de-sync to send snare, however our position itself does not snap/de-sync