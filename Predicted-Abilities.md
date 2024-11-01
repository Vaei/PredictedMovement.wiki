# <img align="right" width=128, height=128 src="https://github.com/Vaei/PredictedMovement/blob/main/Resources/Icon128.png">
# Stamina

> [!IMPORTANT]
> This is largely irrelevant to Blueprint uses on the `flat` branch

Add a void `CalcStamina(float DeltaTime)` function to your `UCharacterMovementComponent` and call it before Super after
overriding `CalcVelocity`.

You will want to implement what happens based on the stamina yourself, eg. override `GetMaxSpeed` to move slowly
when `bStaminaDrained`.

Override `OnStaminaChanged` to call (or not) `SetStaminaDrained` based on the needs of your project. Most games will
want to make use of the drain state to prevent rapid sprint re-entry on tiny amounts of regenerated stamina. However,
unless you require the stamina to completely refill before sprinting again, then you'll want to override
`OnStaminaChanged` and change `FMath::IsNearlyEqual(Stamina, MaxStamina)` to multiply `MaxStamina` by the percentage
that must be regained before re-entry (eg. `MaxStamina0.1f is 10%`).

Nothing is presumed about regenerating or draining stamina, if you want to implement those, do it in `CalcVelocity` or
at least `PerformMovement` - `CalcVelocity` stems from `PerformMovement` but exists within the physics subticks for greater
accuracy.

If used with sprinting, `OnStaminaDrained()` should be overridden to call `USprintMovement::UnSprint()`. If you don't
do this, the greater accuracy of `CalcVelocity` is lost because it cannot stop sprinting between frames.

You will need to handle any changes to `MaxStamina`, it is not predicted here.

GAS can modify the Stamina (by calling `SetStamina()`, nothing special required) and it shouldn't desync, however
if you have any delay between the ability activating and the stamina being consumed it will likely desync; the
solution is to call `GetCharacterMovement()->FlushServerMoves()` from the Character. It is worthwhile to expose 
this to blueprint.
The correction mechanism implemented in `UStaminaMovement::ServerCheckClientError` will trigger a correction if 
the Stamina desyncs in 2 units by default (see `UStaminaMovement::NetworkStaminaCorrectionThreshold`). Note that Stamina corrections won't necessarily correct also our character Transform.

This is not designed to work with blueprint, at all, anything you want exposed to blueprint you will need to do it
Better yet, add accessors from your Character and perhaps a broadcast event for UI to use.

This solution is provided by Cedric 'eXi' Neukirchen and has been repurposed for net predicted Stamina.

# Modifiers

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

# Strafe

Strafe is a shell intended for changing to and from a strafing state, however the actual implementation of
"what strafe does" is highly dependant on a project, so override the functions and define the behaviour yourself.

Generally `AStrafeCharacter::OnStartStrafe` might change `bUseControllerRotationYaw = true` and
`bOrientRotationToMovement = false` then and `AStrafeCharacter::OnEndStrafe` would change them back.

Alternatively you could override any `ACharacter` and `UCharacterMovementComponent` functions that use
`bUseControllerRotationYaw` or `bOrientRotationToMovement` and check `IsStrafing`, but that implementation will be
more advanced and often unnecessary.
