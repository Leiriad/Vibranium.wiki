The **Vibranium** mod features a custom generation system that places Vibranium meteorites across the **Overworld** and **The End**. Placement density, spacing, structure weights, and generation mechanics are completely configurable via Cloth Config or directly in JSON configuration files.

---

## ☄️ Meteorite Generation

The configuration file allows customizing structure distribution and density independently for each dimension using a `minecraft:random_spread` placement type.

### Locate

Metorites are Stuctures, you can find them with the `locate structure command`. The `locate biome` one is available because meteorites use an internal biome, but doesn't work when looking for meteorites. 
Because placement requires specific parameters, sometimes generation fails, but the coordinates remains. If you can't find any mateorite on your location, try looking for another one or changing your generation parameters.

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