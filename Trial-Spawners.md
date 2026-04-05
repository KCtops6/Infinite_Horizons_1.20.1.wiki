# Feature Specification: Ritual of Awakening

The **Dormant Trial Spawner** is a dormant relic that can be specialized into a functional Trial Spawner through a specific lunar ritual. This allows players to curate their own challenges and farm specific mob drops.

---

## 1. The Ritual Construction
To awaken the spawner, it must be placed atop a specific 3x3 foundation. The ritual will fail if the blocks are not placed exactly as follows in the layer directly beneath the spawner:

| Position | Required Block |
| :--- | :--- |
| **Center** (Directly Below) | Block of Copper |
| **Sides** (N, S, E, W) | Chiseled Copper |
| **Corners** (4 Blocks) | **Ritual Blocks** (Must all match) |

## 2. Activation Requirements
Once the structure is built, you must meet the following conditions to trigger the transformation:

* **Moonlight:** The ritual can only be performed at night (between roughly 7:00 PM and 5:00 AM in-game time).
* **The Catalyst:** You must right-click the **Dormant Trial Spawner** with a **Trial Core**. This will consume the Core.
* **The Omen:** If you have the **Trial Omen** effect active, the ritual will prioritize spawning the **Ominous** version of the mob (if applicable).

## 3. Ritual Block Catalog
The four matching blocks placed in the corners determine which entity is bound to the spawner:

### Overworld & Nether Mobs
* **Zombie:** Mossy Cobblestone
* **Skeleton:** Bone Block
* **Creeper:** Grass Block
* **Spider:** White Wool
* **Cave Spider:** Oak Planks
* **Slime:** Moss Block
* **Husk:** Chiseled Sandstone
* **Silverfish:** Stone Bricks
* **Stray:** Packed Ice
* **Drowned:** Gravel
* **Bogged:** Mycelium
* **Phantom:** Lime Wool
* **Blaze:** Nether Bricks
* **Ghast:** Soul Soil
* **Magma Cube:** Magma Block
* **Hoglin:** Crimson Nylium
* **Wither Skeleton:** Coal Block

### Challenging & Ominous Rituals
Certain blocks can summon elite variants if you have a **Trial Omen**:

| Ritual Block | Standard Mob | Ominous Mob (Requires Omen) |
| :--- | :--- | :--- |
| **Chiseled Tuff** | Breeze | - |
| **Polished Blackstone** | Piglin | Piglin Brute |
| **Dark Oak Log** | Pillager | Ravager |
| **Emerald Block** | Vindicator | Evoker |
| **Dark Prismarine** | Guardian | Elder Guardian |
| **Sculk** | - | Warden |

### Ars Nouveau Integration
If the world contains Archwood, you can summon the Wilden Kin:
* **Blue Archwood:** Wilden Guardian
* **Purple Archwood:** Wilden Hunter
* **Red Archwood:** Wilden Stalker