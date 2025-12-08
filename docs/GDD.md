That is an excellent next step. A living **Game Design Document (GDD)** is the cornerstone of successful development. It ensures the team is aligned on the mechanics and feature scope.

Based on our final theme, the **Grand Artisan's Commission** (Strategic Contracts + Runic Risk), here is a comprehensive GDD written entirely in Markdown, covering the core systems and the expanded features.

---

# 📜 The Grand Artisan's Commission: Game Design Document

**Theme:** Industrial Fantasy Automation (Rune-Based Mechanics)
**Target Audience:** Intelligent 11-12 year olds / Automation & Strategy fans.
**Core Loop:** Phased Production Cycle (Planning $\leftrightarrow$ Production).
**Prototype Goal:** Reach Grand Master Artisan Reputation Tier.

---

## I. Core Game Loop: The Phased Production Cycle

The game is structured into discrete turns (cycles), forcing the player to balance construction (real-time build) and strategic decision-making (turn-based planning).

### A. Phase Flow

1.  **Planning Phase (Strategic):** Player spends limited **Action Points (AP)** on strategic buffs, research, and financial maneuvers. The clock is paused.
2.  **Building Phase (Real-Time):** The clock is paused. The player constructs, modifies, or deletes factory buildings and conveyors using accumulated **Capital**.
3.  **Production Phase (Real-Time):** A 60-second timer begins. The factory runs, consuming resources, producing items, and generating **Runic Overcharge** risk. Player cannot build or plan.
4.  **Audit Phase (Automatic):** The clock is paused. Temporary effects are removed, contracts are checked, and the game returns to the Planning Phase.

---

## II. Strategic Layer: The Guild Charter Board

This is the primary strategic interface, available only during the **Planning Phase**.

### A. Action Points (AP)

| Mechanic | Detail |
| :--- | :--- |
| **Starting AP** | **3 AP** per cycle. |
| **Cost** | All actions cost **1 AP** unless specified. |
| **Refill** | AP resets to the current maximum at the start of the Planning Phase. |
| **Upgrades** | A permanent fourth AP slot can be purchased for **500 Capital**. |

### B. Available Mandates (Actions)

| Action Name | Type | Cost | Effect | Risk Impact |
| :--- | :--- | :--- | :--- | :--- |
| **Temporarily Engrave Mana Runes** | Optimization | 1 AP | **Doubles the production rate** of one selected Harvester (e.g., Aetheric Condenser) for the next Production Phase. | **+10%** Runic Overcharge |
| **Consult the Grand Codex** | Research | 1 AP | **Draws a new Schema Blueprint** (unlocks a new building or complex recipe). | None |
| **Fulfill Guild Quota** | Financial | 1 AP | Converts **10 Enchanted Filaments** (Intermediate Product) into **50 Capital**. | None |
| **Runic Overcharge** | Risk/Optimization | 2 AP | **Triples the production rate** of one selected Fabricator for the next Production Phase. | **+30%** Runic Overcharge |

---

## III. Production Layer: The Factory Floor

The factory operates on a strict **32x32 tile grid**. Resource flow is the primary puzzle.

### A. Resources

Resources are divided into three tiers based on complexity:

| Tier | Example Resources | Source | Purpose |
| :--- | :--- | :--- | :--- |
| **Tier 1 (Base)** | **Raw Mana Vials**, **Catalytic Dust**, **Aetheric Metals** | Harvesters/Furnaces (Directly gathered). | Inputs for Refiners. |
| **Tier 2 (Intermediate)** | **Enchanted Filaments**, **Sparkling Essence** | Refiners (Requires 2+ T1 items). | Inputs for Fabricators and Contract fulfillment. |
| **Tier 3 (Goal)** | **Stabilized Mana Cores**, **Volatile Mana Vial** | Complex Fabricators (Requires T2 items + T1 items). | Final contract components. |

### B. Buildings

All buildings are 1x1 tile size unless specified (Prototype MVP).

| Building Name | Type | Functionality |
| :--- | :--- | :--- |
| **Aetheric Condenser** | Harvester | Produces **Raw Mana Vials** from the environment (T1 output). |
| **Grinding Wheel** | Refiner | Consumes 1 T1 item $\rightarrow$ Produces 1 T1 item (e.g., Mana $\rightarrow$ Dust). |
| **Conveyor** | Transport | Moves one resource unit per tick to the next adjacent tile. Stops if the destination is blocked. |
| **Rune Fabricator** | Processor | Consumes multiple resource types (e.g., 2 Dust + 1 Vial) to produce Intermediate/Goal items. |
| **Containment Field** | Risk Mitigation | **Passive Effect:** Lowers the Runic Overcharge Meter by **-5%** at the start of the Audit Phase. |

### C. Resource Flow Rules

1.  **Transport:** Resources move along conveyors until they hit the input side of a building or a dead end.
2.  **Input:** Buildings have a small internal buffer/queue. If the input buffer is full, the resource pauses on the conveyor belt, blocking upstream traffic.
3.  **Consumption:** Consumption is instantaneous once the time required for processing has elapsed AND the required input resources are in the buffer.
4.  **Output:** Output items are spawned onto the grid tile designated as the output direction. If the output tile is blocked, the building stops processing.

---

## IV. Risk System: Runic Overcharge

The **Runic Overcharge Meter** introduces risk to highly efficient production.

### A. Overcharge Mechanics

* **Initial State:** Meter starts at **0%**.
* **Increase:** Certain high-impact actions (e.g., *Engrave Mana Runes*, *Runic Overcharge*) directly increase the meter during the Planning Phase (See Section II.B).
* **Decrease:**
    * **Containment Fields:** Each field reduces the meter by **5%** during the Audit Phase.
    * **Natural Decay:** The meter decays by **2%** during the Audit Phase, regardless of player actions.

### B. Catastrophe Trigger

If the **Runic Overcharge Meter $\ge 100\%$** at the start of the Production Phase, a **Catastrophe** is triggered.

| Catastrophe Name | Effect | Outcome |
| :--- | :--- | :--- |
| **Mana Leak** | Targets a random 3x3 area around a Fabricator. | All Conveyors and non-Harvester buildings in the area are **shut down** for **30 seconds** of the Production Phase. |
| **Component Backlash** | Targets a random Fabricator. | All **Intermediate Product** items currently inside that Fabricator's input buffer are **destroyed**. |

---

## V. Goal System: Grand Artisan's Commission

The game goal is achieved by earning **Reputation Points (VP)** through contract fulfillment, replacing the singular fixed goal of the prototype.

### A. Guild Contracts

* **Generation:** A set of 3-5 randomized contracts appears on the Guild Charter Board at the start of the Planning Phase.
* **Requirements:** Contracts require specific quantities of **Tier 2 and Tier 3 resources** and have a strict **Turn Limit** (e.g., 3 turns).
* **Fulfillment:** The player must have the required resources in their global inventory and select the "Fulfill Contract" action (not an AP action, but a transaction) during the Planning Phase.
* **Rewards:** Successful fulfillment grants **Capital** and **Reputation Points (VP)**. Failure to meet the deadline results in reputation loss.

### B. Reputation Tiers (Win Condition)

The game is won when the player achieves the final reputation tier.

| Tier Name | VP Required | Effect/Goal |
| :--- | :--- | :--- |
| **Apprentice** | 0 | Starting Rank. |
| **Journeyman** | 500 VP | Unlocks **Advanced Schematics**. |
| **Master Artisan** | 1500 VP | Unlocks **Capital AP Upgrade** (4th AP slot). |
| **Grand Master Artisan** | **3000 VP** | **WIN CONDITION.** |
