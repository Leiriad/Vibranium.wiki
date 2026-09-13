The **Reactor Control Panel** is an interactive monitoring block designed to remotely access and manage a nearby [**Reactor Core**](https://github.com/Leiriad/Vibranium/wiki/Reactor-Core). It provides a dedicated user interface to track energy levels, core temperature, and reactor status without needing direct interaction with the central core block.

<img width="200" height="200" alt="2026-09-13_16 57 48" src="https://github.com/user-attachments/assets/b5ba079a-eaab-42ef-b586-cba02e984aa7" />

---

## Obtaining

### Recipe
<img width="400" height="400" alt="2026-09-11_19 20 06" src="https://github.com/user-attachments/assets/5a1f9500-af01-4071-af6c-5652dde3082a" />

### Breaking
The Reactor Control Panel requires a **Diamond Pickaxe** to be harvested correctly.

---

## Placement & Orientation

* **Directional Facing:** When placed, the control panel automatically faces the player.

---

## Usage & Core Detection

### Linking to a Reactor Core
When a player interacts with the Reactor Control Panel (right-click):
- **Search Radius:** The panel scans a **5-block radius** in all directions (a 11×11×11 volume centered on the panel) searching for a Reactor Core.
- **Interface Opening:**
   * **Core Found:** Opens the reactor's management menu synchronized directly with the detected core.
   * **No Core Found:** The interaction fails, logs an error and keeps the interface closed until a core is built within range.

---

## Block Data

| Block | Reactor Control Panel |
| :--- | :--- |
| **ID** | `vibranium:reactor_control_panel` |
| **Hardness** | 1.5 |
| **Blast Resistance** | 6.0 |
| **Map Color** | Cyan |
| **Light Level** | 0 |
| **Tool** | Diamond Pickaxe |