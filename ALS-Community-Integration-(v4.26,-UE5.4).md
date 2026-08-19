# Introduction
### Advanced Locomotion System (ALS)
ALS is a comprehensive character locomotion framework for Unreal Engine, offering features like dynamic mantling, a robust layering system for gameplay states, and a data-driven Animation Blueprint. It is designed to facilitate realistic and responsive character movements in games. ​

[Download](https://github.com/ShadowfallStudios/ALS-Community/releases/tag/v4.26)

### Replicated Toss
The "Replicated Toss" plugin enables networked, physics-based throwing mechanics within Unreal Engine projects. It ensures that thrown objects behave consistently across all clients in a multiplayer environment by leveraging Unreal Engine's replication system.

[FAB](https://www.fab.com/listings/049bd877-2eb4-4caf-84cf-d8b4139862bd)

# Setup your project
* Ensure that both ALS and the "Replicated Toss" plugin are compatible with your version of Unreal Engine (**UE5.4 in this case**).​
* **Back up your project** before making significant changes, or create a new Unreal Engine project.​
* Add the "Replicated Toss" plugin to your project by either installing it directly from **Fab** for **Unreal Engine 5.4** or by manually placing it in the 'Plugins' directory. Once installed, enable it through the **Plugins Manager** in Unreal Engine.
* Since we are using the **community version** of ALS, it must also be placed inside the **'Plugins'** folder of your project. Ensure that the ALS plugin is correctly recognized in the **Plugins Manager** before proceeding with the integration.

![image](https://github.com/user-attachments/assets/b77fcfd7-804b-4300-a89d-fb9eeba0b52a)

![image](https://github.com/user-attachments/assets/9444244a-f053-4ec8-a2e1-a2fc0786b7de)
![image](https://github.com/user-attachments/assets/6b0aed8b-70d4-49af-98f6-965ea70ce29b)

# In editor

## Creating the First Throwable Object

To create a throwable object using **Replicated Toss**, you can use **any actor class** as long as its **root component supports physics simulation**. This ensures that the object behaves correctly when thrown and interacts properly with the game world.

1. **Create a New Blueprint Class:**
   - Open the **Content Browser** in Unreal Engine.
   - Click **Add New > Blueprint Class**.
   - Select **Actor** as the parent class.
   - Name the new Blueprint (e.g., `BP_ThrowableObject`).

2. **Set Up the Root Component:**
   - Open `BP_ThrowableObject` and add a **Static Mesh**, **Skeletal Mesh**, or **Collision Primitive** (e.g., a Sphere or Box).
   - Ensure that this component is set as the **Root Component**.

3. **Physics Simulation:**
   - The Replicated Toss system will automatically enable physics simulation when the object is thrown.
   - Optionally, adjust **Mass**, **Damping**, or other physics properties to fine-tune how the object behaves when thrown.

4. **Enable Replication:**
   - In the **Class Defaults** (click on the root actor in the blueprint editor):
     - Check **Replicates** under the **Replication** section.
     - Check **Replicate Movement** to ensure consistent physics behavior across the network.

5. **Add Collision Settings (Optional):**
   - Adjust the **Collision Preset** to `Physics Actor` or create a custom collision profile.
   - Ensure the object interacts properly with other physics-based objects and characters.

6. **Save & Compile:**
   - Click **Compile** and **Save** before exiting the Blueprint editor.

At this point, the object is ready to be used with **Replicated Toss** for throwing mechanics. The next step involves implementing the **throwing logic** in the ALS character blueprint.

![image](https://github.com/user-attachments/assets/df8e3206-1c3f-4210-bd22-dd116a604906)

## ALS Character

### **Adding the Replicated Toss Component to the ALS Character**

To integrate **Replicated Toss** into the **ALS character**, we need to modify the existing ALS character blueprint by adding the **Replicated Toss Component**. This component handles the throwing logic and ensures proper replication in a multiplayer environment.

1. **Open the ALS Character Blueprint:**
   - Navigate to the **ALS plugin folder** inside the **Plugins** directory.
   - Locate the character blueprint (usually named `ALS_CharacterBP` or similar).
   - Open the blueprint for editing.

2. **Add the Replicated Toss Component:**
   - In the **Components** panel (top left of the Blueprint Editor), click **Add Component**.
   - Search for `ReplicatedTossComponent` and add it to the character.
   - Rename it if necessary (e.g., `TossComponent`).

![image](https://github.com/user-attachments/assets/2edb7612-d629-46ff-8dbb-3813c6af0111)

### **Choosing the Toss Origin Component**

The Toss Origin can be any component inside the ALS character, not just the skeletal mesh. While using the left hand socket (hand_l) is a common choice, it may not always be the best option because animations can shift the socket position during runtime, leading to inconsistencies in throw trajectories.

1. **Set the Toss Origin:**
   - The **Toss Origin** determines from where the object will be thrown.
   - In this case, we will use the **left hand** of the character model as the origin.
   - To do this:
     - Find the Event BeginPlay node (or create one if it doesn't exist).
     - Add the "Set Toss Origin" function for the Replicated Toss Component.
     - Specify the Origin Component.
     - Set the Origin Socket Name (`hand_l` in this case).

![image](https://github.com/user-attachments/assets/7971711d-a8f6-41b8-a254-e19b04fc3968)

For more precision, you might want to use a static Scene Component as the Toss Origin instead of directly referencing the skeletal mesh. This avoids animation-driven variations and ensures a stable throw point.

## **Using the Replicated Toss Component for Throw Prediction**

The **Replicated Toss Component** provides a powerful function for **predicting the trajectory of a throw**, helping players aim more effectively before launching an object. This is particularly useful for multiplayer games, where predicting the correct landing position can improve gameplay precision.

By combining **a simple line trace to find the target point** and the **Trace Prevision Trajectory** function, we can dynamically **calculate and store the necessary throw force**. This results in a **smooth and accurate throwing system** where the player always knows where the object will land before throwing.

---

### **1. Finding the Target Point Using a Line Trace**
To determine **where the player is aiming**, we perform a **line trace** from the camera's perspective. This is done as follows:

1. **Get the Player’s Camera Location and Rotation:**
   - Use `Get Player Camera Manager` to retrieve the **camera position and direction**.
   - Extract **Camera Location** and **Camera Rotation**.

2. **Perform a Line Trace for Objects:**
   - Use `Line Trace For Objects` to cast a ray from the **camera position** in the **camera’s forward direction**.
   - Set up the **trace distance** to ensure it extends far enough to detect surfaces in the environment.
   - Specify the **object types** that should be detected (e.g., world static, physics objects).
   - If the trace **hits** an object, retrieve the **Impact Location**.

![image](https://github.com/user-attachments/assets/87af6e0a-0c26-4191-b6a7-4de16bd2ad2a)

### **2. Using the "Trace Prevision Trajectory" Function**
Once we have the **target location** from the line trace, we use the **Trace Prevision Trajectory** function of the **Replicated Toss Component** to calculate the best possible throw.

1. **Call the `Trace Prevision Trajectory` Function:**
   - Set the **Target** to the **Replicated Toss Component**.
   - Check the **"Use Goal Location"** option.
   - Use the **Impact Location** from the line trace as the **Goal Location**.
   - Adjust the **Force Multiplier** as needed to fine-tune the throwing power.

2. **What This Function Does:**
   - It calculates the necessary force needed to launch an object toward the **goal location**.
   - The last **computed force** will be stored inside the **Replicated Toss Component** for later use when actually throwing the object.
   - It helps visualize where the object will land **before throwing**, which is ideal for precision-based gameplay.

![image](https://github.com/user-attachments/assets/38244cf7-e939-4c7d-8e93-eab4b85faf45)

### **3. Implementing in the Character’s Tick Event**
Since the **player’s aim and surroundings constantly change**, this logic should be executed on every frame:

- Add the **Trace and Prediction logic inside the Event Tick** of the **player character**.
- This ensures **real-time updates** as the player moves the camera and changes their target.

## **Activating and Using the Replicated Toss System with a Button Press**

The **Replicated Toss System** is activated and controlled using a button press (in this case, the **"G" key**). The system works in two main phases:

1. **Holding the Button ("G" Key Pressed)**
   - Activates the **Replicated Toss Component**.
   - Enables the **trajectory prediction system**, making the projected throw path visible to the player.
   - Triggers the **"On Replicated Toss Active"** delegate with `IsActive = true`.

2. **Releasing the Button ("G" Key Released)**
   - Deactivates the **Replicated Toss Component**.
   - Stops the trajectory preview.
   - Triggers the **"On Replicated Toss Active"** delegate with `IsActive = false`.
   - **Spawns and throws** the object using the previously computed force.

---

### **Step-by-Step Breakdown of the System**

**1. Pressing the "G" Key (Starting the Toss Prediction)**
- The event **"G Pressed"** calls the `Activate` function on the **Replicated Toss Component**.
- This enables the system and **reveals the trajectory prediction** using the previously set parameters.
- The component also **fires the delegate event `OnReplicatedTossActive` with `IsActive = true`**, which informs the system that toss previewing has started.

**2. Holding "G" (Active Toss Prediction)**
- While the player keeps **"G" pressed**, the component **continuously updates the predicted trajectory**.
- The **force calculation updates dynamically**, ensuring the object will land exactly where expected.

**3. Releasing the "G" Key (Throwing the Object)**
- When the player **releases "G"**, the `Deactivate` function is called, turning off the trajectory preview.
- The **"On Replicated Toss Active"** delegate is triggered again, but this time with `IsActive = false`.
- A **Branch** checks whether the toss system was active.
  - If `false`, it retrieves the **last valid predicted force** using the `Get Last Valid Prevision Force` function.
  - The system then calls `Spawn and Toss Actor`, spawning the throwable object (`BP_ThrowableObject`) and applying the **computed throw force**.

---

**Final Outcome**
- The player **presses "G"** → sees the trajectory preview.
- The player **releases "G"** → the object is spawned and thrown using the calculated force.

This setup ensures a **smooth and intuitive throwing mechanic**, where players get **real-time visual feedback** before committing to a throw.

![image](https://github.com/user-attachments/assets/9ee78898-843f-400c-85b7-2dbd51cbee7a)
![image](https://github.com/user-attachments/assets/bf63beec-f217-4d1e-bc7a-3d782abc87bf)

## **Modifying the Animation Blueprint for Throwing Mechanics**

To properly animate the **left hand throwing motion** when using the **Replicated Toss System**, we need to modify the **Animation Blueprint (AnimBP)** of the character. This ensures that the character transitions smoothly from the **idle stance** to the **throw preparation** and finally to the **throwing action**.

---

### **Step 1: Creating a New State Machine for Throwing**
The throwing animation should be **controlled separately** to avoid interfering with ALS's existing locomotion system. To achieve this, we will create a **new State Machine** inside the **Animation Blueprint**.

1. **Open the Character's Animation Blueprint** (`ALS_AnimBP` or equivalent).
2. **In the AnimGraph**, add a new **State Machine** (e.g., name it `"Tossing"`).
3. **Inside the State Machine**, define the **necessary states** for the throwing action:
   - **EnterToss** → The initial transition state when the player starts aiming.
   - **HoldToss** → The state where the character holds the object and aims the throw.

**Why a Separate State Machine?**
- The throwing motion needs to be **independent of movement animations**, allowing the player to aim freely.
- It ensures **smooth transitions** between different phases of the throw.
- The logic remains **modular**, making it easier to integrate with ALS.

The transition between EnterToss and HoldToss ensures that the character smoothly moves from the initial throwing stance to a stable holding position before the throw is executed.

![image](https://github.com/user-attachments/assets/1b2b38b3-7df7-4595-9ba9-75d1a7b034c7)

**Transition Logic**
* The transition occurs automatically once the EnterToss animation is almost finished.
* This is controlled using the remaining animation time of the EnterToss state.
* If the remaining time is less than 0.1 seconds, the system allows the transition to HoldToss.

![image](https://github.com/user-attachments/assets/850e2aff-ece4-404a-87db-3c366d9fde5d)

Now that the State Machine for the throwing mechanic is set up, we need to assign the correct animation sequences for each state to ensure smooth and realistic character movement.

![image](https://github.com/user-attachments/assets/31aacf70-f07b-42e9-a132-7c2c72e9b8b7)

The Replicated Toss plugin is designed for Unreal Engine 5, meaning that the animations included in the plugin may use a different skeleton than the one used in your project. Since ALS (Advanced Locomotion System) and many projects **still use the UE4 Mannequin skeleton**, it is necessary to convert the animations to match the correct skeletal system.

![image](https://github.com/user-attachments/assets/02709f6b-1fa2-40f4-9f87-1cbe0833f446)
![image](https://github.com/user-attachments/assets/3709980e-1eb1-46f2-843e-3c7a095c639a)

### **Step 2: Blending the Tossing Animations with ALS** 

Once the **State Machine** for the throwing animation is complete, the next step is to properly integrate it with the **ALS base animation system**. Since ALS handles locomotion and movement dynamically, we need to **blend** our tossing animations in a way that **isolates only the upper body**, ensuring that the lower body and other movement mechanics remain intact.

**1. Creating an Animation Cache for Blending**  
Before using blending nodes, we must **cache** the original ALS animations. This allows us to **re-use the base animation** while applying modifications for the throwing mechanic.  

- **Add a "Use Cached Pose" node**, storing the **ALS base pose** (in this case, labeled `MasterCached`).  
- This cached pose will be used as the **base layer** for blending.  

**2. Using "Layered Blend Per Bone" to Isolate the Left Arm Movement**  
To ensure that the tossing animation **only affects the left arm**, we use the **Layered Blend Per Bone** node.  

- The **Base Pose** is set to the **cached ALS animation (`MasterCached`)**.  
- The **Blend Poses 0** input connects to the **Tossing State Machine**, which contains the throwing animations.  
- The **Blend Weight** is set to **1.0**, meaning the tossing animation fully affects the specified area.  
- We need to define a **Bone Filter** so that **only the left arm movement is replaced**:  
  - The target bone for filtering is **`clavicle_l`** (the left clavicle).  
  - This ensures that the **left arm plays the tossing animation while the rest of the body follows ALS movements**.  

![image](https://github.com/user-attachments/assets/93c86f8b-a40f-4d99-b0c3-191cacf6b7cb)

**3. Using "Blend Poses by Bool" to Activate Tossing Animations**  
The throwing animations should only play **when the player is actually throwing**. To control this, we use the **Blend Poses by Bool** node.  

- **True Pose**: Connects to the **output of the Layered Blend Per Bone**, ensuring that tossing animations are active when needed.  
- **False Pose**: Connects to the **default cached ALS animation (`MasterCached`)**, keeping standard locomotion when not throwing.  
- **Active Value**: Controlled by a **Boolean variable** (`Is Tossing`), which determines if the throw animation should play.  

> **Important:**  
> - A new **Boolean variable (`Is Tossing`)** must be created in the **Animation Blueprint**.  
> - This variable will be **set and updated by gameplay logic**, which will be explained in detail in a later section of this guide.  

![image](https://github.com/user-attachments/assets/ddd13dca-f5ba-4538-b94e-dfc2ebcc1936)

**Final Outcome**  
- When `Is Tossing = false`, the character moves normally with ALS locomotion.  
- When `Is Tossing = true`, the left arm transitions into the throwing animation, while the rest of the body **remains fully controlled by ALS**.  
- The **throwing animation is smoothly blended**, ensuring that movement and interactions feel natural.  

This setup ensures that the **throwing system integrates seamlessly** with ALS, allowing for dynamic movement while preserving accurate and responsive throwing mechanics.

---

To properly synchronize the throwing animations with the character’s actions, we need to establish a connection between the ALS Character Blueprint (ALS_CharacterBP) and the Animation Blueprint (ALS_AnimBP). This ensures that when the player starts aiming a throw, the animation system is updated accordingly.

* Retrieve the Skeletal Mesh Component of the character by using the "Mesh" variable.
* Use the "Get Anim Instance" node to obtain the currently active Animation Blueprint.
* Cast it to ALS_AnimBP (or the custom Animation Blueprint used for your ALS character).
* This allows us to access and modify the animation variables.
* Once the cast is successful, set the "Is Tossing" variable in the Animation Blueprint.
* Assign the value of "Is Active" from the event.

![image](https://github.com/user-attachments/assets/b834b2a6-0a60-48e7-a718-6391c6088483)

## Creating an Animation Montage for the Toss Animation
To utilize the "Toss" animation in your project, you need to create an Animation Montage within Unreal Engine. An Animation Montage allows you to combine and control animations for your character in a flexible way.

**Locate Your Animation Sequence**
In the Content Browser, navigate to the folder where your animation sequence is stored. In this case, the animation sequence is named `Anim_ReplicatedToss_TossGrenade_Release_Low_01`, as shown in the image below.

**Create the Animation Montage ** 
* Right-click on the animation sequence (`Anim_ReplicatedToss_TossGrenade_Release_Low_01`).  
* From the context menu, hover over the Create option to expand it.  
* Select Create AnimMontage from the submenu, as highlighted in the image.

You can now use this Animation Montage in your character's Animation Blueprint to trigger the "Toss" animation during gameplay.

![image](https://github.com/user-attachments/assets/057d6ecb-8e6c-43f2-b937-721c8f05fcfc)

**Creating a New Animation Slot in the Animation Montage**
To customize the Animation Montage for the "Toss" animation, you need to create a new animation slot. Follow these steps to add a new slot, as shown in the attached image:

**1. Open the Animation Montage Editor**

Ensure the Animation Montage (AnimMontage_ReplicatedToss_Tossorande_Release_Low_01_ALS) is open in the Animation Montage Editor.

**2. Create a New Animation Slot**

* In the Details panel on the right, locate the Anim Slot Manager section.  
* Click the + button next to Add Slot to create a new slot.  
* Name the new slot TossLayer, as highlighted in the image.
* Assign the newly created "TossLayer" to the AnimMontage.

![image](https://github.com/user-attachments/assets/dbd4f54c-feeb-4872-a7cb-5c93216bd1c6)

![image](https://github.com/user-attachments/assets/59c83b22-3ec5-43e4-9eef-40fbff1dad9d)

**3. Steps to Add the Animation Layer**
* Navigate to the Anim Graph inside ALS_AnimBP (or the custom Animation BP used in the project).
* The add a "Slot" node.
* Set the Slot Name to "TossLayer".

> This allows ALS and the throwing system to work without conflicts.

The "Slot" node (highlighted in the image) is set to "TossLayer" inside "DefaultGroup". This slot ensures that throwing animations can be played dynamically through animation montages.

### Isolating the Left Arm for the Throw Animation Using "Layered Blend Per Bone"

When adding the throwing animation layer via an **Animation Montage**, it is crucial to prevent it from affecting the rest of the body body, especially when the character is running or moving. If not handled correctly, the animation montage could override the entire body movement, causing unnatural transitions.

To solve this, we use the "**Layered Blend Per Bone**" node to isolate the left arm.

![image](https://github.com/user-attachments/assets/8ea5a7ef-b842-4b7a-a627-2eeba6c9bdcd)

### Further Refining the Throw Animation Using an Additional "Layered Blend Per Bone"

To make the throwing animation cleaner and more natural, especially when using a two-handed weapon system, we can add an extra Layered Blend Per Bone node to isolate the right arm. This ensures that the character's right arm (which often holds the primary weapon) is not affected by the throwing animation.

**Why Isolating the Right Arm is Important?**

Many games use a primary weapon in the right hand, so we don’t want the throw animation to interfere with its positioning.
Without filtering the right arm, the throw animation may cause the weapon to move incorrectly, leading to unnatural movements.
By isolating the right arm, the left hand performs the throw while the right arm maintains its original pose, ensuring a smoother transition.

![image](https://github.com/user-attachments/assets/a1b0009d-b38b-433e-84d8-18f1d0e0aad0)

![image](https://github.com/user-attachments/assets/32abf070-2d58-4c6e-9cb4-3d2e973ebb14)

## **Replicating the Throwing Animation Across All Clients**  

To ensure that the **throwing animation** is played on **all clients in a multiplayer environment**, it is necessary to execute the animation montage using a **custom event set to "Executes On All"**. This guarantees that the animation remains synchronized across all players.

---

### **Why Do We Need a Custom Event for Animation?**  
- **OnReplicatedTossActive** is a regular multicast delegate. Authority broadcasts it locally; remote machines receive it via `OnRep` when `ReplicatedTossEnabled` changes. It is **not** server-only.
- Binding Play Montage on that event on each machine is enough if every instance runs the same Event Graph.
- The example still uses a custom event (`PlayTossMontageAll`) set to `"Executes On All"` so the release montage is explicit on every client even if the bind path differs. That pattern remains valid.

---

**Executing the Animation on All Clients**
- A **Branch node** checks if the animation should be played.
- If `false` (released), the custom event **PlayTossMontageAll** is called.
- This event is marked as `"Executes On All"`, meaning **every client will receive the signal** to play the animation locally.
- Inside this event, the `Play Montage` node executes the actual animation.

**Adding a Delay for Animation Accuracy**
- A **small delay (0.2s)** is introduced after the animation starts.
- This improves credibility by ensuring the animation plays before the throwable object is spawned.

**Spawning and Tossing the Object (Server-Side)**
- The function **SpawnAndTossActor** is executed **on all clients**, but **only the server actually spawns the object**.
- The **Replicated Toss Component** internally ensures that only the **server** creates the object and replicates its movement to all clients.

---

**Why This Setup Works for Multiplayer**

✅ **Ensures Animation is Played on All Clients** – The custom event **PlayTossMontageAll** makes sure every player sees the animation, even if the action was triggered on the server.  
✅ **Ensures Only the Server Spawns the Throwable Object** – The **Replicated Toss Component** internally prevents duplication, ensuring that only the server controls the throwable object’s replication.  
✅ **Minimizes Network Load** – Instead of sending animation data over the network, each client **plays the animation locally**, reducing latency issues.  

This setup guarantees that the throwing animation and object spawning **are properly synchronized in a multiplayer environment**.

![image](https://github.com/user-attachments/assets/bf21b694-4970-462e-838a-8616c825a244)

> To prevent the throwing animation from playing when the toss prediction is invalid, the system includes a boolean check before executing the animation. This ensures that the throw trajectory has been successfully calculated before the animation is triggered.