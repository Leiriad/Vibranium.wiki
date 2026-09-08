# Configuration & Meteorite Generation

The **Vibranium** mod features a custom generation system that places Vibranium meteorites across the **Overworld** and **The End**. Placement density, spacing, structure weights, and generation mechanics are completely configurable via Cloth Config or directly in JSON configuration files.

---

## ☄️ Meteorite Generation & Anchoring Algorithm

When a meteorite structure attempts to generate within a chunk, it executes a two-stage terrain height evaluation and solid anchoring check:

### 1. Height & Surface Detection
* **Surface Target**: The structure compares the land surface height (`MOTION_BLOCKING_NO_LEAVES`) and the ocean floor height (`OCEAN_FLOOR_WG`).
* **Underwater Safety**: If underwater (depth difference $> 4$ blocks), the meteorite generates **2 blocks above the ocean floor** to prevent sand submersion.
* **Surface vs Underground**: Meteorites generate partially buried into the terrain surface or embedded deep underground above a bedrock safety buffer (`MinY + 12 + radius`).

### 2. Terrain Anchoring Check
To prevent meteorites from spawning floating in large air pockets (such as Lush Caves or massive ravines), the structure checks solid block contact:
* **Vertical Check**: Verifies if the top or bottom shell touches a solid block.
* **Horizontal Check**: Verifies cardinal wall contact along the structure perimeter ($X$ and $Z$ directions at $80\%$ radius).
* **Validation**: If no solid terrain contact is found, structure generation is safely cancelled for that chunk.

---

## ⚙️ Configuration File Structure

The configuration file allows customizing structure distribution and density independently for each dimension using a `minecraft:random_spread` placement type.

### Placement Parameters

* **Spacing**: The average distance in chunks between two generation attempts.
* **Separation**: The minimum distance in chunks that must separate two meteorites. *(Note: `Separation` must always be smaller than `Spacing`).*

---

## 🌍 Overworld Default Settings

* **Placement Type**: `minecraft:random_spread`
* **Default Spacing**: `100` chunks
* **Default Separation**: `60` chunks
* **Structure Weights**:

| Meteorite Size | Structure Identifier | Default Weight | Relative Probability |
| :--- | :--- | :---: | :---: |
| **Small** | `vibranium:meteorite_small` | `5` | 45.5% |
| **Medium** | `vibranium:meteorite_medium` | `3` | 27.3% |
| **Big** | `vibranium:meteorite_big` | `2` | 18.2% |
| **Huge** | `vibranium:meteorite_huge` | `1` | 9.1% |

---

## 🌌 The End Default Settings

Meteorites spawn significantly more frequently in The End dimension to encourage late-game resource harvesting:

* **Placement Type**: `minecraft:random_spread`
* **Default Spacing**: `20` chunks
* **Default Separation**: `16` chunks
* **Structure Weights**:

| Meteorite Size | Structure Identifier | Default Weight | Relative Probability |
| :--- | :--- | :---: | :---: |
| **Small** | `vibranium:meteorite_small` | `2` | 9.1% |
| **Medium** | `vibranium:meteorite_medium` | `20` | 90.9% |

---

## 🖥 In-Game Config Screen (Cloth Config)

If [Cloth Config API](https://modrinth.com/mod/cloth-config) is installed, you can modify these values directly in-game via the Mod Menu interface:

1. Open **Mods** $\rightarrow$ Select **Vibranium** $\rightarrow$ Click **Configure**.
2. Navigate between the **Overworld** and **The End** tabs.
3. Adjust **Spacing**, **Separation**, or individual **Structure Weights**.
4. Click **Save and Exit** to apply changes.