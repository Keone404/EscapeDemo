# Week 16

### Labs

Summarize what you accomplished in the lab exercise this week. Include images

---

### Reading & Reflections

fill in with your thoughts

---

### Peer Support

During the game interaction development process, Qingyi completed the modelling and texturing of all relevant items, as well as the design of the required icons and backpack UI.

---

### Project Development
After creating the flow scene and setting up the cameras last week, this week my group and I began dividing up the work to create four different interactive scenes.

Qingyi and me are working on an interactive storage system.We designed multiple inhalation ports in the environment - they serve as active areas where objects can be placed. We also created a Canvas to visualize the backpack system, which allows the player to drag and drop objects from the backpack into the scene, and drag them back into the backpack at any time to adjust the storage style.

![ee1e5d2b452f34b23b02b9246830736](https://git.arts.ac.uk/24013126/Responsive-Environments-Blog-2024/assets/1218/410abab1-423d-42f3-9e92-bff60b057b16)

As shown in the picture, I used a self-made Drop Point grid script to generate some trigger cubes as points for object adsorption.

![Screenshot 2025-06-19 170530](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/3ed7bc06-6033-4c4f-9721-c1e6bdbc6159)

Then, through a series of scripts such as Item Slot and Inventory, this visual backpack system was realised.

![Screenshot 2025-06-19 172427](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/9735fcca-c916-40df-9edd-53bea882766a)

` ItemSlotUI to determine whether the mouse is on the UI backpack slot during drag-and-drop logic.

` InventoryItemData stores the unique identifier (itemID) of the item, used to link the UI with the 3D entity.

` InventoryItemUI controls the drag-and-drop behaviour of item icons in the backpack UI: generates the corresponding prefab3D when dragging; determines whether to hide the UI based on whether the drag is successful; uses ` 

` ItemSlotUI to determine whether the drag is on the backpack.

` InventoryManager is used to restore the UI item icon (when the item is dragged back into the backpack).  

` DraggableFromWorld provides drag response events for 3D objects in the 3D scene.  

` DraggableObject controls the core 3D drag behaviour of the object.  

` InventoryArea marks the component of the ‘backpack area’ collision body.  
