### **Objective**

To validate the functionality and correctness of the `CameraComponent` class, ensuring it correctly follows entities and adheres to the specified behavior when attached to multiple entities.

### **Test Coverage**

1. **Camera Follows Entity**

   - **Test Case:** `cameraShouldFollowEntity`
   - **Purpose:** Verify that the camera correctly follows the entity it is attached to, maintaining its position relative to the entity.
   
   **Steps:**
   1. Create an entity with a `CameraComponent`.
   2. Update the entity to ensure the camera position aligns with the entity's center position.
   3. Move the entity and update it again.
   4. Verify that the camera position updates to follow the new entity center position.

   **Verification:**
   - Check that the camera’s position matches the entity's center position before and after the entity's movement.

2. **Camera Follows Only One Entity**

   - **Test Case:** `cameraShouldFollowOnlyOneEntity`
   - **Purpose:** Confirm that a camera attached to multiple entities only follows the most recent entity and not the previous ones.
   
   **Steps:**
   1. Create an entity with a `CameraComponent` and verify the camera follows it.
   2. Create a second entity and reattach the same `CameraComponent` to it.
   3. Move the second entity and update it.
   4. Verify that the camera follows the second entity and does not follow the first entity.

   **Verification:**
   - Ensure the camera correctly follows the latest entity and ignores the previous one.

### **Validation Activities**

- **Informing Design Decisions:**
  - Test results will help refine how `CameraComponent` manages entity attachments and transitions.
  - Feedback on camera behavior can lead to enhancements in entity-camera tracking and management.

- **Future Testing and Evaluation:**
  - Plan additional tests for edge cases, such as camera behavior with rapid entity changes or when multiple entities are assigned simultaneously.
  - Consider user feedback on camera behavior in different game scenarios to improve usability and accuracy.

### **Supporting Methods**

- **`createEntityWithCamera()`**
  - Creates a new `Entity` with an attached `CameraComponent`.
  - Ensures that each test starts with a fresh instance of an entity with a camera.

- **`arePositionsEqual(Vector2 posOne, Vector3 posTwo)`**
  - Compares a 2D position to a 3D camera position.
  - Used to verify that the camera position aligns with the entity’s position.
