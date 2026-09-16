The **Vibranium Sword** is a high-tier weapon used by Wakandian soldiers and engineered for defensive parrying and heavy kinetic counter-attacks. It absorbs physical impact to charge its blade and releases energy on direct target hits.

<img width="200" height="200" alt="vibranium_sword" src="https://github.com/user-attachments/assets/27ebf983-6d7b-4b8a-9c7a-e846bc0e415c" />

---

## Abilities & Kinetic Discharge Mechanics

### Blocking Stance
* **Right-Click/Use Action:** Holding right-click places the player in a blocking guard stance (utilizing standard shield / blocking animations).

### On-Hit Kinetic Discharge
* Attacking an enemy when the blade's charge meets or exceeds the discharge threshold triggers an explosive kinetic shockwave at the struck target's position.
* **Area Damage & Knockback:**

| Property | Value |
| :--- | :--- |  
| **Radius** | 2.5 + (Charge / 25.0) blocks |
| **Knockback Force** | 1.0 + (Charge / 50.0) |

* **Bonus Damage**: Deals Charge × 0.25 area damage to all surrounding enemies, resetting target invulnerability frames briefly to ensure impact. 
* Resets stored kinetic charge to zero following the explosion.

---

## Item Data

| Property | Value |
| :--- | :--- |
| **ID** | `vibranium:vibranium_sword` |
| **Max Stacks ** | 1 |
| **Base Attack Damage** | +6.0 (Total 9.0) |
| **Attack Speed** | -2.2 (1.8 speed)] |
| **Knockback Resistance** | +25% (Passive when held in main hand) |
| **Enchantability** | 22 |