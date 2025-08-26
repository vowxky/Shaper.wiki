# Shaper Plugin – Blockbench Export Tool

The **Shaper Plugin** is a Blockbench extension that allows modders to define hitboxes directly from their models and export them as JSON files.  
It simplifies the process of creating voxel shapes by turning selected cubes, groups, or the entire model into a clean, flat JSON format.

## Functionality

- **Export as JSON**  
  Converts cubes into arrays like:  
  ```json
  [[x1, y1, z1, x2, y2, z2], ...]
  ```

- **Scope Selection**  
  Choose what to export:
  - Selected cubes  
  - A specific group  
  - The entire model  

- **Blockbench Integration**  
  Adds a new option under **File → Export → Export Shape JSON**.

- **Shaper Mod Support**  
  The exported JSON can be used directly by the Shaper Mod to automatically build voxel shapes in Minecraft.
