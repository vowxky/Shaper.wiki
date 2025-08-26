# ShaperAPI – Minimal Guide (get & putFromJson)

**ShaperAPI** lets you load custom voxel shapes (hitboxes) from simple JSON files and retrieve them later in your code.  
This guide covers only the **fundamental methods** you need without the Blockbench plugin.

---

## JSON Format (manual)
A shape is a list of boxes, each with 6 numbers in block coordinates (`0.0` to `1.0`):

```json
[
  [0.00, 0.00, 0.00, 1.00, 0.25, 1.00],
  [0.25, 0.25, 0.25, 0.75, 1.00, 0.75]
]
```

- Boxes with inverted ranges (e.g., `x1 > x2`) are ignored.
- If nothing valid is found, the resulting shape is empty.

---

## Methods

### `putFromJson(String name, JsonElement json)`
**Purpose:** Build a `VoxelShape` from a JSON array of boxes and store it in the internal cache.  
**Key points:**
- Stores under the id `shaper:<name>`.
- Unions all valid boxes into a single `VoxelShape`.
- Silently ignores invalid entries (non-arrays or arrays not of size 6).

**Example:**
```java
import com.google.gson.JsonElement;
import com.google.gson.JsonParser;

String jsonText = "[[0,0,0,1,0.25,1],[0.25,0.25,0.25,0.75,1,0.75]]";
JsonElement root = JsonParser.parseString(jsonText);

ShaperAPI.putFromJson("my_block", root); // caches at shaper:my_block
```

---

### `get(String name)`
**Purpose:** Retrieve a previously stored `VoxelShape` from the cache.  
**Key points:**
- Looks up `shaper:<name>`.
- Returns `Shapes.empty()` if not found.

**Example (usage in a block):**
```java
VoxelShape shape = ShaperAPI.get("my_block");
// Use 'shape' for outline/collision; fallback if empty:
if (shape.isEmpty()) {
    // handle default behavior
}
```