# **Explanation of "Prevision Parameters" in Replicated Toss**

The **Prevision Parameters** in the **Replicated Toss Component** define how the system predicts the trajectory of a throwable object before it is launched. These parameters help control the force, physics interactions, and visualization of the predicted path.

---

![image](https://github.com/user-attachments/assets/f9f60a81-a968-4f4a-ba9a-419047d1ca30)

## **Parameter Breakdown**

### **1. Max Arch Force**
- Defines the **maximum force** the system will apply in **parabolic throws**.
- Useful for calculating curved projectile paths when gravity significantly affects the trajectory.

### **2. Max Linear Force**
- Sets the **maximum force** that can be applied for **straight-line throws**.
- Typically used when throwing with direct force, such as shooting or launching objects.

### **3. Toss Aim Trail**
- Specifies the **visual effect** used to display the predicted **trajectory**.
- Helps players **see the expected path** of the thrown object before release.

### **4. Trace With Collision**
- Determines whether the **trajectory prediction** should account for **collisions**.
- If enabled, the system **stops prediction** when the object is expected to **hit an obstacle**.

### **5. Trace Complex**
- If enabled, the **collision prediction** will use **complex collision meshes**.
- Useful when more **detailed accuracy** is needed, but may increase computational cost.

### **6. Projectile Radius**
- Defines the **radius of the sphere** used for **collision testing** during trajectory prediction.
- A larger radius makes the system detect **obstacles earlier**, preventing unrealistic throw paths.

### **7. Override Gravity Z**
- If set to a **value other than 0**, the trajectory calculation will **use this custom gravity** instead of the default game gravity.
- Useful for **modifying gravity behavior** in different game environments (e.g., low-gravity areas).

### **8. Object Types**
- Specifies the **types of objects** to check for **collisions** during the trajectory prediction.
- In the example image, the system checks for:
  - `WorldStatic` (e.g., walls, ground)
  - `WorldDynamic` (e.g., moving objects)
  - `Pawn` (e.g., players, NPCs)
  - `PhysicsBody` (e.g., physics-enabled objects)

### **9. Trace With Channel**
- Instead of using predefined **collision object types**, this option allows prediction to work with a specific **trace channel**.
- If enabled, the **collision system will ignore Object Types** and use the selected **Trace Channel**.

### **10. Trace Channel**
- Specifies which **collision channel** should be used when **"Trace With Channel"** is enabled.
- In the example, `Visibility` is selected, meaning the system will predict collisions based on **visibility settings**.

### **11. Max Sim Time**
- Defines the **maximum duration** for trajectory simulation.
- If the thrown object would take **too long to reach its target** due to low force or high resistance, the system **limits the prediction range** based on this value.

### **12. Sim Frequency**
- Controls how many **simulation steps per second** `PredictProjectilePath` uses (how dense the predicted point list is).
- It does **not** control how often prediction runs — that is your Blueprint Tick calling `TracePrevisionTrajectory`.
- Higher values make the arc smoother / more accurate but cost more per tick.

### **13. Draw Debug**
- Enables a **debug visualization** of the **predicted trajectory**.
- Useful for development and **tuning throwing mechanics**.

---

## **Summary**
These parameters allow for fine-tuning the **trajectory prediction system**, ensuring that throwable objects **behave realistically** and that players receive **visual feedback** before committing to a throw.