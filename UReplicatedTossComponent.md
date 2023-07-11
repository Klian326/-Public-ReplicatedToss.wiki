Parent: [UActorComponent](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/Components/UActorComponent/)

***

![image](https://github.com/Klian326/-Public-ReplicatedToss/assets/48155922/3031b6ae-0c1e-4bc6-93e4-bc31e1155bd1)

This component contains all the logics needed. It's fully replicated and optimized, mostly using replicated properties and server calls to update those properties from clients to the server. Then the unreal networking system will provide correct synchronization between server and all the other clients.

***
## Toss Origin

In order to correctly work, this variable MUST be set, preferably during BeginPlay event.

![image](https://github.com/Klian326/-Public-ReplicatedToss/assets/48155922/391eb04d-eae4-41ba-8b25-d082d5cdda6d)

Any [USceneComponent](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/Components/USceneComponent/) can be a TossOrigin. You can even set a socket to further specify where your origin must be.

### Toss Origin Pure Functions

![image](https://github.com/Klian326/-Public-ReplicatedToss/assets/48155922/9e4ec382-dfd8-4b8a-a319-5ab3406de4f5)

* GetTossOrigin = 

* GetTossOriginSocket = 

***

* GetTossOriginTransform = 
* GetTossOriginLocation = 
* GetTossOriginRotation = 
* GetTossOriginQuat = 

*** 

* GetTossOriginRelativeTransform = 
* GetTossOriginRelativeLocation = 
* GetTossOriginRelativeRotation = 
* GetTossOriginRelativeQuat = 

*** 

* GetTossOriginForwardVector = 
* GetTossOriginRightVector = 
* GetTossOriginUpVector = 

## Properties

![image](https://github.com/Klian326/-Public-ReplicatedToss/assets/48155922/4db80d2b-7aa0-49f9-9107-dd4de27d60ff)

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bAlwaysEnablePhysics = This component should enable physics to the target actor, if it's not simulating when tossed?

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bReplicatesPrevision = Should replicate prevision arch visibility to everybody in the current session?;

## Functions

### Pure functions

