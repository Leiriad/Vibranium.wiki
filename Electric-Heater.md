The **Electric Heater** is a compact, surface-mountable heating unit designed to provide heat when powered by electricity or redstone signals. Like the Flat Electric Lamp, it attaches flat against walls, floors, or ceilings.

<img width="200" height="200" alt="2026-09-15_11 00 33" src="https://github.com/user-attachments/assets/8e99d2e4-63eb-42a3-88e2-62c0bd20d608" />

---

## Obtaining

### Recipe

<img width="400" height="400" alt="2026-09-15_11 01 50" src="https://github.com/user-attachments/assets/e0e3716e-59c8-4ab5-bdbd-9830adb2cca2" />

### Breaking
The **Electric Heater** can be harvested with any tool.

---

## Behavior & Mechanics

### Powering
The heater evaluates two valid power sources during server ticks to update its `LIT` state:

* **Electrical Power:** Consumes up to **20 FE per tick**. If energy drops below 20 FE, remaining buffer energy is consumed to maintain operation.
* **Redstone Power:** Continuously checks for neighbor redstone signals. An active redstone signal powers the heater indefinitely without consuming FE.

<img width="400" height="400" alt="2026-09-15_11 02 58" src="https://github.com/user-attachments/assets/2508396d-4359-4b84-8c1c-ee23f762db7f" />

---

## Block Data

| Property | Value |
| :--- | :--- |
| **ID** | `vibranium:electric_heater` |
| **Hardness** | 3.5 |
| **Blast Resistance** | 3.5 |
| **Thickness** | 1.0 unit |
| **Energy Capacity** | 1 FE buffer |
| **Energy Consumption** | 20 FE/tick |