The **Reactor Outlet** is a fluid management block designed to automatically eject hot fluids—specifically **Hot Water** produced by an active [**Reactor Core**](https://github.com/Leiriad/Vibranium/wiki/Reactor-Core)—directly into the world environment. It functions as a specialized [**FluidTankEntity**](https://github.com/Leiriad/Vibranium/wiki/Fluid-Tank) capable of purging coolant fluids into open air or existing water bodies without requiring connected storage tanks.

<img width="200" height="200" alt="2026-09-15_09 53 49" src="https://github.com/user-attachments/assets/fb50edf0-a368-4adc-902e-5b6eaf47eabc" />

---

## Obtaining

### Recipe

<img width="400" height="400" alt="2026-09-15_09 54 06" src="https://github.com/user-attachments/assets/44a315d9-f8d6-44b8-abfe-938d075d4890" />

### Breaking
The Reactor Outlet requires a **Diamond Pickaxe** to be harvested correctly.

---

## Ejection Mechanics & Validation

The outlet processes its fluid payload on every server tick, attempting to drain **100 mB** per tick if it contains fluid. It first validates the target block directly in front of it.

Fluids will **only** be ejected if the target block is either **Air** or a **Water** (Vanilla or Hot Water) block that is connected to at least one adjacent water block (it cannot eject into an isolated, single water block).

If the target block is solid or an invalid single water block, the ejection fails, and the fluid remains stored safely inside the outlet's internal tank.

---

## Block Data

| Block | Reactor Outlet |
| :--- | :--- |
| **ID** | `vibranium:reactor_outlet` |
| **Hardness** | 50.0 |
| **Blast Resistance** | 1200.0 |
| **Map Color** | Gray |
| **Tool** | Pickaxe |