The **Flat Electric Lamp** is a compact, surface-mountable light fixture that operates on electrical power or standard redstone signals. Attached flat against walls, floors, or ceilings, it provides high-level illumination when active.

<img width="200" height="200" alt="2026-09-15_10 42 23" src="https://github.com/user-attachments/assets/a5f0b16b-646d-47a4-a964-937a80c33d32" />

---

## Obtaining

The **Flat Electric Lamp** is obtained by putting a redstone lamp through a **Stone Cutter**.

<img width="400" height="400" alt="2026-09-15_10 42 48" src="https://github.com/user-attachments/assets/c0cbeace-f602-48f6-af5b-cd4ab6f26192" />

---

## Placement & Hitboxes

When placed, the lamp automatically attaches to the clicked block face.

Its shape adapts directly to the attached surface to maintain a thin profile.

<img width="400" height="400" alt="2026-09-15_10 52 48" src="https://github.com/user-attachments/assets/2f9d936e-1afa-40de-bb7a-6388bdd4c95a" />

---

## Powering Mechanics

The lamp continuously checks two valid activation conditions during server ticks to update its `LIT` state:

### Electrical Power
* Consumes up to **20 FE per tick** from its internal storage to stay illuminated.
* If its stored energy drops below 20 FE, it burns through the remaining buffer before turning off.

### Redstone Signal
* Listens for adjacent redstone signals.
* If a neighbor redstone signal is active, the lamp turns **ON** regardless of internal FE storage.

---

## Block Data

| Property | Value |
| :--- | :--- |
| **ID** | `vibranium:flat_electric_lamp` |
| **Blast Resistance** | 0.3 |
| **Hardness** | 0.3 |
| **Light Level** | 15 (when `LIT = true`) |
| **Energy Capacity** | 1 FE buffer |
| **Energy Consumption** | 20 FE/tick |