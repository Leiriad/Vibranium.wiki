The **Kill Switch** is a specialized circuit control block designed to act as a safety interrupter for energy networks. While inheriting its placement and toggle behaviors from the vanilla **Lever**, its redstone logic and energy cable interactions are inverted.

<img width="200" height="200" alt="2026-09-15_10 25 04" src="https://github.com/user-attachments/assets/15372e0b-d29b-422a-b125-d158c629451e" />

---

## Obtaining

### Recipe
<img width="400" height="400" alt="2026-09-15_10 25 41" src="https://github.com/user-attachments/assets/9167c1f7-0491-437c-829d-9798bcc68745" />

### Breaking
The Kill Switch can be harvested with any tool.

---

## Behavior & Mechanics

### Inverted Redstone Signal
Unlike a standard Lever which emits power when turned ON, the Kill Switch inverts its signal outputs:
* **OFF (`POWERED = false`):** Emits a full redstone signal (**15**).
* **ON (`POWERED = true`):** Emits **no** redstone signal (**0**).

---

| Property | Value |
| :--- | :--- |
| **ID** | `vibranium:kill_switch` |
| **Hardness** | 0.5 |
| **Blast Resistance** | 0.5 |
| **Tool** | Any |
