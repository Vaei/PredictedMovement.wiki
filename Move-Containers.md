# <img align="right" width=128, height=128 src="https://github.com/Vaei/PredictedMovement/blob/main/Resources/Icon128.png">

## What are Move Containers?

Move Containers allow sending complex and varied data through the prediction system.

## Move Containers vs. Compressed Flags

Compressed Flags pack various booleans into a single `uint8` which makes them very cheap.

For a sprint ability that has an on/off state, compressed flags is the correct use-case.

But what about a sprint ability with multiple levels of sprinting? At the very least, we would want to replicate an enum or FGameplayTag that represents the level. This is where move containers become very useful.

## How to use Move Containers

> [!TIP]
> For a 1:1 replacement of Compressed Flags with Move Containers check the [`sprint_containers` branch found here](https://github.com/Vaei/PredictedMovement/tree/sprint_containers)

Where we use `GetCompressedFlags()`, we now use `FCharacterNetworkMoveData::ClientFillNetworkMoveData()`
This is where the _client_ packs the inputs (e.g. `bWantsToSprint`) for sending to the _server_, and there is a matching required `Serialize()` function as well.

Where we use `UpdateFromCompressedFlags()`, we now use `UCharacterMovementComponent::ServerMove_PerformMovement()`
This is where the _server_ unpacks the inputs that was sent from the _client_

> [!IMPORTANT]
> `Super::ServerMove_PerformMovement()` must occur _after_ your code, otherwise it will complete the movement without your unpacked changes

> [!NOTE]
> So long as you replace these two functions, the remainder of the predicted movement code can be identical to using compressed flags!

## What else can Move Containers do?

A lot!

Such as having the _server_ send the _client_ data by using `FCharacterMoveResponseDataContainer::ServerFillResponseData()` and implementing the matching `Serialize()`, and the client receives this in `UCharacterMovementComponent::ClientHandleMoveResponse()`

You can further use `UCharacterMovementComponent::ServerCheckClientError()` to compare the difference between _server_ and _client_ and force a net correction by returning true if it differs -- I do this for Snares which can be applied externally! Then you can handle the correction on the client in `UCharacterMovementComponent::ServerMoveHandleClientError()`

> [!NOTE]
> In the future the modifier branch will demonstrate the use of Snares and other modifiers :)