The **Reactor Hatch** is an essential structural component of the Vibranium Nuclear Reactor multi-block structure. It serves as the primary physical access point to feed **Vibranium Dust** into a connected [**Reactor Core**](https://github.com/Leiriad/Vibranium/wiki/Reactor-Core) and retrieve **Depleted Vibranium Ingots** produced during operation.

<img width="200" height="200" alt="2026-09-13_17 14 11" src="https://github.com/user-attachments/assets/0711371b-00ed-4acc-b2a2-3aeb8d10204a" />

---

## Obtaining

### Recipe

<img width="400" height="400" alt="2026-09-13_17 14 36" src="https://github.com/user-attachments/assets/2f8440b6-f032-4bdb-a87f-38ea6db561d4" />

### Breaking
The Reactor Hatch requires a **Diamond Pickaxe** to harvest correctly . If broken while containing items, it drops its inventory contents onto the ground.

---

## States

* **Active Lit State:** The hatch dynamically updates its visual lit state when connected to an active [**Reactor Core**](https://github.com/Leiriad/Vibranium/wiki/Reactor-Core) and loaded with **Vibranium Dust** in its fuel slot.

---

## Multi-block Linking & Core Detection

* **Structure Integration:** Replaces one of the outer [**Reinforced Vibranium Glass**](https://github.com/Leiriad/Vibranium/wiki/Reinforced-Vibranium-Glass-&-Reinforced-Vibranium-Glass-Pane) casing blocks in the 3×3×3 reactor structure.
* **Core Detection Radius:** The hatch automatically scans a **2-block radius** (a 5×5×5 volume around itself) to locate and bind to a [**Reactor Core**](https://github.com/Leiriad/Vibranium/wiki/Reactor-Core).
* **Interaction Check:** Interacting with a hatch that is not linked to an active core will prevent the interface from opening and display an error message.

---

## Inventory & Automation

The hatch contains a 2-slot internal inventory supporting automation via hoppers, conduits, or pipes:

| Slot | Purpose | Automation Rules (`getSlotsForFace`)[cite: 23] | Accepted Item[cite: 23] |
| :---: | :--- | :--- | :--- |
| **0** | **Fuel Input** | Insertion only| Vibranium Dust |
| **1** | **Byproduct Output** | Extraction only | Depleted Vibranium Ingots |

---

## Block Data

| Block | Reactor Hatch |
| :--- | :--- |
| **ID** | `vibranium:reactor_hatch` |
| **Hardness** | 24.0 |
| **Blast Resistance** | 532.0 |
| **Map Color** | Gray|
| **Tool** | Diamond Pickaxe |
