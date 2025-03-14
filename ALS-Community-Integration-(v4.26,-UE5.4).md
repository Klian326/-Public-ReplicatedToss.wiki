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

The Toss Origin can be any component inside the ALS character, not just the skeletal mesh. While using the right hand socket (hand_r) is a common choice, it may not always be the best option because animations can shift the socket position during runtime, leading to inconsistencies in throw trajectories.

1. **Set the Toss Origin:**
   - The **Toss Origin** determines from where the object will be thrown.
   - In this case, we will use the **right hand** of the character model as the origin.
   - To do this:
     - Find the Event BeginPlay node (or create one if it doesn't exist).
     - Add the "Set Toss Origin" function for the Replicated Toss Component.
     - Specify the Origin Component.
     - Set the Origin Socket Name (`hand_r` in this case).

![image](https://github.com/user-attachments/assets/fed684be-a36d-471a-a45c-71a90ef49259)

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
