# Overview <img align="right" width=128, height=128 src="https://github.com/Vaei/PredictedMovement/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> C++ knowledge is a must
> <br>Predicted Movement cannot be used without C++.

## Notes
Each Character exposes it's Movement component to blueprint. If you are using more than one provided Character class, or if you are exposing a derived movement component, you should remove the parts of the `UPROPERTY` macro that expose it to blueprint to avoid issues in the editor when opening your character blueprint; exposing multiple means the engine displays multiple regardless of inheritance and this spams the detail panel with the same movement component under multiple names and causes serious slow-downs.

Example:
```cpp
// Change this:
UPROPERTY(Category=Character, VisibleAnywhere, BlueprintReadOnly, meta=(AllowPrivateAccess = "true"))
TObjectPtr<UProneMovement> ProneMovement;

// To this:
UPROPERTY()
TObjectPtr<UProneMovement> ProneMovement;
```

## How to Use
Because each ability is a combination of `UCharacterMovementComponent` and `ACharacter` you will need to modify the plugin to inherit the abilities you want for your project. I recommend forking this repository to do that, so you can still pull in any future commits.

It is vitally important that you remember to change the inheritance for `FSavedMove_Character` and `FNetworkPredictionData_Client_Character` also at the bottom of the Movement header files AND change the `using Super = ...` to the new Super class! If you experience extreme desync, its because you forgot to do this.

Alternatively, the 'link' branch includes all abilities, you simply need to derive the top-most ability (stamina for movement and sprint for character). This branch may in some cases fall behind main, however.

Note that Stamina does not have an `ACharacter` because no Character-specific functionality is required.

Once that is complete, you simply need to call the equivalent input function.