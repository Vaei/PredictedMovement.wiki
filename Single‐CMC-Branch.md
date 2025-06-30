# <img align="right" width=128, height=128 src="https://github.com/Vaei/PredictedMovement/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> `single-cmc` offers `APredictedCharacter` and `UPredictedCharacterMovement`
> <br>This branch is suitable for both C++ and BP users

> [!NOTE]
> This branch combines all of the movement abilities found in the `main` branch into a single CMC/Character combo and includes demo content in the plugin's content folder.

> [!TIP]
> The plugin's content folder has Demo content available for you
> <br>Open PredictedDemoMap and Play-In-Editor

# Included Features

Most of the Character's relevant functions, nodes, events can be previewed in the image:

There are others if you search for them. The `UPredictedCharacterMovement` has parameters and more functions.

![UnrealEditor-Win64-DebugGame_2025-06-29_17-22-31](https://github.com/user-attachments/assets/c1e38db4-64bd-4395-98ca-692bdd94c3d3)

## Gait

`SetGaitMode()` and passing `Walk` performs the equivalent of calling `UnStroll()` `UnSprint()` `Walk()`

Note: Running is the absence of stroll, walk, or sprint. It is the default gait mode.

`SetGaitMode()` `GetGaitMode()` `GetGaitSpeed()`

### Stroll

Stroll is a very slow walking speed suitable for NPCs who are not completely stationary, but also have nothing important to do.

`Stroll()` `UnStroll()` `IsStrolling()` `OnStartStroll()` `OnEndStroll()`

### Walk

Reduce movement speed to a walking gait.

`Walk()` `UnWalk()` `IsWalking()` `IsWalkingAtSpeed()` `OnStartWalk()` `OnEndWalk()`

### Run

Run is the default movement gait. We are running if we are not strolling, walking, or sprinting. As such, it's implementation is minimal compared to the others.

`Run()` `IsRunning()` `IsRunningAtSpeed()`

### Sprint

Sprint is a fast movement gait with special considerations for our angle.

`Sprint()` `UnSprint()` `IsSprinting()` `IsSprintingAtSpeed()` `IsSprintWithinAllowableInputAngle()` `IsSprintingInEffect()` `OnStartSprint()` `OnEndSprint()`

# Movement Abilities

## AimDownSights

This won't affect the camera, but it does provide events you can use to modify the camera or other settings. Otherwise, it provides movement property scalars that affect the movement speed, etc.

`AimDownSights()` `UnAimDownSights()` `IsAimingDownSights()` `OnStartAimDownSights()` `OnEndAimDownSights()`

## Prone

Prone has a similar implementation to crouching and should be compatible with crouching.

## Stamina

Net predicted Stamina and stamina drained states.

# Modifiers

[Learn about modifiers here](https://github.com/Vaei/PredictedMovement/wiki/Modifiers)

## Boost

Increases movement speed.

## Haste

Increases movement speed, but only while sprinting.

## Slow

Reduces movement speed.

## Snare

Reduces movement speed.

## Slow Fall

Scales Gravity and Air Control.

# Partial Client Location Authority

`GrantClientAuthority()`

[Learn about this system here](https://github.com/Vaei/PredictedMovement/wiki/Client-Authority)