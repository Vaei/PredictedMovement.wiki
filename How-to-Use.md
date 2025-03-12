# <img align="right" width=128, height=128 src="https://github.com/Vaei/PredictedMovement/blob/main/Resources/Icon128.png">


# Installation

> [!IMPORTANT]
> The plugin needs to be added to your project, and not the engine

> [!WARNING]
> Do not download as a zip, or you will not receive content

> [!CAUTION]
> Your project will need to be compiled, so it needs to be a code project

Create a Plugins folder in your project directory if it does not already exist.

Use `git clone -b specific_branch https://github.com/Vaei/PredictedMovement.git` and clone it into this `Plugins` folder.

Right click your .uproject (not the .uplugin) and `Generate Visual Studio project files`.

If you attempt to open your project it will ask "The following modules are missing or built with a different engine version".

Click "Yes".

If you get the error "ProjectName could not be compiled. Try rebuilding from source manually.", then open your project in your IDE. This typically means double-clicking the .sln if using Visual Studio. Now compile the project from your IDE. If you get a compiler error then you can find out the reason why it could not compile.

Feel free to `@vaei` on [Unreal Source Discord](https://discord.com/invite/unrealsource) in the `#ue5-general` channel for help.

# How to Use

> [!IMPORTANT]
> There are multiple ways to make use of the Predicted Movement repo

> [!TIP]
> Every movement ability is a combination of `ACharacter` and `UCharacterMovementComponent`

# Usage Methods

## Blueprint and C++

### Single-CMC Branch

> [!CAUTION]
> This branch does not exist yet, coming for 2.0.0

> [!NOTE]
> The purpose of this branch is to make PredictedMovement available to new users who are not familiar with C++

There is a `single-cmc` branch provided for you. This branch contains:
* Gait Modes: Sprint, Run, Walk, Stroll
* Stamina
* Aim Down Sights
* Prone
* Local Predicted Modifiers: Slow Fall, Slow, Boost, Haste (Boost applied only for Sprinting)
* Server Initiated Modifiers: Snare
* Limited Client Authority (Intended for server initiated modifiers, but can be granted for any reason)

If further modifiers or movement abilities are required, then C++ methods below must be used.

Use `git clone -b single-cmc https://github.com/Vaei/PredictedMovement.git` to get the `single-cmc` branch. If you have already cloned PredictedMovement you can use `git checkout single-cmc` to switch.

### Single Movement Ability

You can clone the `main` branch and make use of a single `ACharacter` and `UCharacterMovementComponent` combination without any C++ modification required.

## C++ Only

### Merged Fork

> [!NOTE]
> Difficulty: Advanced
> <br>_This is the recommended method_

_This method will leave you with the PredictedMovement plugin that contains a single derived `ACharacter` and `UCharacterMovementComponent` you can then inherit from in your actual project._

**Advantages:** Maintains git history to some extent, keeps the PredictedMovement features contained in a clean space for them, and keeps the movement component you extend into your own project clear so it doesn't 'pollute' these features.

**Disadvantages:** Difficult to diff and merge updates. Manual work required. Possibly required maintaining a separate `main` branch in a different location to diff any updates coming in, and manually merge them if desired.

**How To:** Fork PredictedMovement. Rename one of the combinations of `ACharacter` and `UCharacterMovementComponent` to a suitable name, and copy/merge all of the functions and types from each of the movement abilities you want for your project.

**The Result:** A single monolithic contained `ACharacter` and `UCharacterMovementComponent` with all of your predicted abilities.

### Linked Fork

> [!NOTE]
> Difficulty: Intermediate

_This method will leave you with multiple `ACharacter` and `UCharacterMovementComponent`, each inheriting each other._

**Advantages:** Easy to diff and merge

**Disadvantages:** Over-use of inheritance, often having many `ACharacter` and `UCharacterMovementComponent` to step through, becomes tedious in the long run.

**How To:** Fork PredictedMovement. Inherit each `ACharacter` and `UCharacterMovementComponent` from one another to create a chain for any desired movement abilities. Inherit your project's `ACharacter` and `UCharacterMovementComponent` from the last one.

### Merged to Project

> [!NOTE]
> Difficulty: Project Dependent
> _This method is not recommended_

_This method merges all movement abilities into your project's `ACharacter` and `UCharacterMovementComponent`_

**Advantages:** Does not require inheritance, everything is in one place.

**Disadvantages:** Everything is in one place. No git history.

**How To:** Same as the Merged Fork method, but merged into your project's `ACharacter` and `UCharacterMovementComponent`.