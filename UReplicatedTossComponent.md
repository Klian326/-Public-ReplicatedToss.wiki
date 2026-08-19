Parent: [UActorComponent](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/Components/UActorComponent/)

***

![image](https://github.com/Klian326/-Public-ReplicatedToss/assets/48155922/3031b6ae-0c1e-4bc6-93e4-bc31e1155bd1)

This component contains all the logics needed. It's fully replicated and optimized, mostly using replicated properties and server calls to update those properties from clients to the server. Then the unreal networking system will provide correct synchronization between server and all the other clients.

***

## Requirements

* Call **SetTossOrigin** before using prevision or toss (BeginPlay is fine). Any `USceneComponent`, optional socket.
* The owner needs an **Instigator** (usually the owning Pawn). Without it, `TracePrevisionTrajectory` returns false.
* Call **Activate** before ticking prevision. **Deactivate** stops the trail and clears validity.
* Dedicated server does **not** run prevision (no local aim). Listen-server host and clients do.
* Custom Niagara trails must expose a vector array user parameter named **`User.PointArray`** (the shipped `NS_ReplicatedToss_TossArch` already does).
* Tossed actors: root must be a `UPrimitiveComponent`; for multiplayer also **Replicates** + **Replicate Movement**.

`TracePrevisionTrajectory` is meant to be called on Tick while the component is active. It still needs origin + instigator + Activate (it is not a no-check magic node).

***

## Toss Origin

In order to correctly work, this variable MUST be set, preferably during BeginPlay event.

![image](https://github.com/Klian326/-Public-ReplicatedToss/assets/48155922/391eb04d-eae4-41ba-8b25-d082d5cdda6d)

Any [USceneComponent](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/Components/USceneComponent/) can be a TossOrigin. You can even set a socket to further specify where your origin must be.

### Toss Origin Pure Functions

![image](https://github.com/Klian326/-Public-ReplicatedToss/assets/48155922/9e4ec382-dfd8-4b8a-a319-5ab3406de4f5)

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **GetTossOrigin** = Return the origin component if it's been registered
* ![Icon_Name](https://github.com/Klian326/UnrealDocResources/assets/48155922/c593a170-f382-41f7-a32d-b4d02c08bcb8) **GetTossOriginSocket** = Return the component's socket if set

***

* ![Icon_Transform](https://github.com/Klian326/UnrealDocResources/assets/48155922/913d43cb-a500-4f31-8ff2-e166930b038b) **GetTossOriginTransform** = Return component's transform (World)
* ![Icon_Vector](https://github.com/Klian326/UnrealDocResources/assets/48155922/33654158-b193-46c8-bccb-c6c97b127bbc) **GetTossOriginLocation** = Return component's location (World)
* ![Icon_Rotator](https://github.com/Klian326/UnrealDocResources/assets/48155922/06872ff9-dae8-4ff9-b877-734b34d30c7b) **GetTossOriginRotation** = Return component's rotation (World)
* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **GetTossOriginQuat** = Return component's quat (World)

*** 

* ![Icon_Transform](https://github.com/Klian326/UnrealDocResources/assets/48155922/913d43cb-a500-4f31-8ff2-e166930b038b) **GetTossOriginRelativeTransform** = Return component's relative transform (Actor)
* ![Icon_Vector](https://github.com/Klian326/UnrealDocResources/assets/48155922/33654158-b193-46c8-bccb-c6c97b127bbc) **GetTossOriginRelativeLocation** = Return component's relative location (Actor)
* ![Icon_Rotator](https://github.com/Klian326/UnrealDocResources/assets/48155922/06872ff9-dae8-4ff9-b877-734b34d30c7b) **GetTossOriginRelativeRotation** = Return component's relative rotation (Actor)
* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **GetTossOriginRelativeQuat** = Return component's relative quat (Actor)

*** 

* ![Icon_Vector](https://github.com/Klian326/UnrealDocResources/assets/48155922/33654158-b193-46c8-bccb-c6c97b127bbc) **GetTossOriginForwardVector** = Return component's forward vector (World)
* ![Icon_Vector](https://github.com/Klian326/UnrealDocResources/assets/48155922/33654158-b193-46c8-bccb-c6c97b127bbc) **GetTossOriginRightVector** = Return component's right vector (World)
* ![Icon_Vector](https://github.com/Klian326/UnrealDocResources/assets/48155922/33654158-b193-46c8-bccb-c6c97b127bbc) **GetTossOriginUpVector** = Return component's up vector (World)

***

## Properties

![image](https://github.com/Klian326/-Public-ReplicatedToss/assets/48155922/4db80d2b-7aa0-49f9-9107-dd4de27d60ff)

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bAlwaysEnablePhysics** = This component should enable physics to the target actor, if it's not simulating when tossed?

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bReplicatesPrevision** = Should replicate prevision arch visibility to everybody in the current session?;

***

## Functions

### High Arch

![image](https://github.com/Klian326/-Public-ReplicatedToss/assets/48155922/7625ef0e-a008-4afc-9eda-deebdcab6f64)

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **IsUsingHighArch** = Return true if the component is using an arch prevision
* v͟o͟i͟d͟ **UseHighArch** = Set what this system should use as prevision trajectory, linear or arch. **Local only** (not replicated). Each pawn should set it on its own instance.

### Trace Prevision Trajectory

[Tick Function] Used for prevision, should be set on tick without any check since it's already optimized for replication

![image](https://github.com/Klian326/-Public-ReplicatedToss/assets/48155922/93d56ec0-8c33-4ade-8143-1f7d45141e80)

Inputs:
* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **PrevisionParams** = Customizable prevision parameters. This property is exposed to blueprint allowing easier customizations for different classes
* ![Icon_Vector](https://github.com/Klian326/UnrealDocResources/assets/48155922/33654158-b193-46c8-bccb-c6c97b127bbc) **SimpleDirection** = Direction in which the simple prevision should take place. This is ineffective if bUseGoalLocation is enabled
* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bUseGoalLocation** = Should use a specific world location to run the trajectory prevision? (Advanced)
* ![Icon_Vector](https://github.com/Klian326/UnrealDocResources/assets/48155922/33654158-b193-46c8-bccb-c6c97b127bbc) **GoalLocation** = Target World Location
* ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **ForceMulti** = Force Multiplier to use for prevision. Usually this is used as an input by the player to regulate the toss force. Apply it **here**, then pass `TossForceResult` / `GetLastValidPrevisionForce` into Toss/Spawn as-is (those nodes also have a ForceMulti pin; the implementation does not multiply again).

Outputs:
* ![Icon_Vector](https://github.com/Klian326/UnrealDocResources/assets/48155922/33654158-b193-46c8-bccb-c6c97b127bbc) **TossForceResult** = Return how much force should be applied if prevision is valid
* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **ReturnValue** = Prevision is currently valid

### Toss Actor / Spawn and Toss Actor

These two functions are used to toss an existing actor, or spawn and toss a specified actor class of any kind.

![image](https://github.com/Klian326/-Public-ReplicatedToss/assets/48155922/27fd82a3-0871-456b-b78e-202b432bde81)

* Make sure the root component is a [UPrimitiveComponent](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/Components/UPrimitiveComponent/)with collisions.

* [Multiplayer] Make sure the target class to toss has **"bReplicates"** and **"ReplicateMovement"** enabled.

![image](https://github.com/Klian326/-Public-ReplicatedToss/assets/48155922/437637fc-3fd4-4a4f-8bc5-31ce4a7bf645)

### Get Last Valid Prevision Force / Prevision Is Valid Currently

* **GetLastValidPrevisionForce** — last force that a **successful** prevision produced. If the current tick is invalid, this should still be the previous good one (use this on release).
* **PrevisionIsValidCurrently** — latched validity (`True` / not), replicated to other machines. It is **not** “this frame only”.

### Get Aim Trail

Return a pointer to current Aim Trail Niagara System Instance. Shipped system reads **`User.PointArray`**. `ArchOutPoints` is the replicated point list (unreliable client → server when `bReplicatesPrevision` is on).

![image](https://github.com/Klian326/-Public-ReplicatedToss/assets/48155922/3910716d-59b5-4e3d-abcc-6e5af2df906d)

***

## Assignables

![image](https://github.com/Klian326/-Public-ReplicatedToss/assets/48155922/c301c53a-6323-42a9-9527-590507c390e7)

* **OnReplicatedTossActive** [Server & Clients] = Replicated event, both server and clients, when the component's been activated or deactivated
* **OnPrevisionValidityChange** [Server & Clients] = Replicated event, both server and clients, when the current prevision changes its validity
* **OnActorTossed** [Server] = Server event, when and actor has been tossed. Happens on server assuming the tossed actor is set as both "bReplicates" and "bReplicateMovement"

![image](https://github.com/Klian326/-Public-ReplicatedToss/assets/48155922/e738d03f-c2aa-4b49-b912-a08334b7cfac)

![image](https://github.com/Klian326/-Public-ReplicatedToss/assets/48155922/055a426c-8981-45f1-881e-419fee1e1726)

![image](https://github.com/Klian326/-Public-ReplicatedToss/assets/48155922/bd058412-aa98-49be-b83a-b9f2fecf2c37)
