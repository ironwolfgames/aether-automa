# Aether Automa: Implementation Plan

**Document Version:** 1.0  
**Date:** February 2, 2026  
**Status:** Pre-Prototype Planning

---

## Table of Contents

1. [Open Design Questions](#i-open-design-questions)
2. [Prototype Components List](#ii-prototype-components-list)
3. [Implementation Timeline](#iii-implementation-timeline)
4. [Playtesting Framework](#iv-playtesting-framework)
5. [Pre-Production Readiness Checklist](#v-pre-production-readiness-checklist)

---

## I. Open Design Questions

The following questions and details must be resolved before prototype construction begins.

### A. Core Mechanics Clarifications

#### Phase System
| Question | Context | Priority |
|:---------|:--------|:---------|
| How is the 60-second Production Phase timer managed? | Physical sand timer, app timer, or player-counted? | High |
| Can the Building Phase have a time limit or is it unlimited? | May cause analysis paralysis in competitive settings | Medium |
| What happens if a player has unused AP at the end of Planning Phase? | Lost, converted, or banked? | High |
| Is the game solo, competitive multiplayer, or cooperative? | GDD doesn't specify player count | **Critical** |
| If multiplayer, do players share a factory or have separate boards? | Fundamentally changes component requirements | **Critical** |

#### Resource & Building System
| Question | Context | Priority |
|:---------|:--------|:---------|
| What is the "tick" rate for conveyors? | Per second? Multiple times per Production Phase? | High |
| How many tiles can a conveyor move resources in 60 seconds? | Determines factory scale viability | High |
| What are the processing times for each building type? | Not specified in GDD | **Critical** |
| What is the input buffer size for buildings? | Affects blocking/flow mechanics | High |
| How are "output directions" for buildings determined? | Fixed, rotatable, or configurable? | Medium |
| Can buildings be rotated? | Affects tile design | Medium |
| What is the starting Capital amount? | Not specified | High |
| What are the costs of each building type? | Not specified | **Critical** |

#### Resource Recipes
| Question | Context | Priority |
|:---------|:--------|:---------|
| Complete recipe list for all Tier 2 products? | Only Enchanted Filaments mentioned | **Critical** |
| Complete recipe list for all Tier 3 products? | Stabilized Mana Cores, Volatile Mana Vial mentioned but recipes unclear | **Critical** |
| How many distinct T1 resources exist? | Raw Mana Vials, Catalytic Dust, Aetheric Metals mentioned—is this exhaustive? | High |
| What does Grinding Wheel specifically produce? | "Mana → Dust" example given but unclear if this is the only conversion | High |

#### Risk System
| Question | Context | Priority |
|:---------|:--------|:---------|
| Is there a maximum number of Catastrophes per phase? | Or can multiple trigger? | Medium |
| How is the "random" 3x3 area or Fabricator selected? | Dice roll? Card draw? | Medium |
| Does the meter reset after Catastrophe or persist? | GDD unclear on post-Catastrophe state | High |
| Can the meter go negative with many Containment Fields? | Floor at 0% or can go negative for buffer? | Low |

#### Contract System
| Question | Context | Priority |
|:---------|:--------|:---------|
| How much reputation is lost on contract failure? | Not specified | High |
| Are unfulfilled contracts persistent or do they expire immediately? | Affects strategy | Medium |
| What is the range of Capital/VP rewards per contract? | Scaling with difficulty? | High |
| Can players hold resources between turns or must they be spent? | "Global inventory" mentioned but not detailed | Medium |
| Contract deck size and composition? | How many unique contracts? | High |

### B. Player Experience Questions

| Question | Context | Priority |
|:---------|:--------|:---------|
| Estimated game length in minutes? | For box labeling and playtesting targets | High |
| How is the 32x32 grid represented physically? | Too large for practical board—is this digital-only or scaled down? | **Critical** |
| What visual/tactile feedback indicates Overcharge risk? | Meter, track, tokens? | Medium |
| How do players track which buildings have temporary buffs? | Tokens? Cards placed on buildings? | Medium |
| What happens if a player cannot legally take an action? | Pass mechanic? | Low |

### C. Schema Blueprint System

| Question | Context | Priority |
|:---------|:--------|:---------|
| How many Blueprints exist in the deck? | Not specified | High |
| What do Blueprints unlock specifically? | Buildings only? Recipes? Upgrades? | High |
| Are Blueprints shuffled randomly or in tiers? | Progression pacing | Medium |
| Is there a hand limit for unbuilt Blueprints? | Or unlimited holding? | Low |
| Are "Advanced Schematics" (Journeyman unlock) a separate deck? | Or shuffled into main deck? | Medium |

---

## II. Prototype Components List

### A. Boards & Play Surfaces

| Component | Quantity | Size/Spec | Notes |
|:----------|:---------|:----------|:------|
| **Factory Grid Board** | 1 (or per player) | TBD—32x32 impractical, suggest **16x16** for prototype | Grid squares ~1" each |
| **Guild Charter Board** | 1 | ~8.5" x 11" | AP track, Mandate cards display, Contract slots |
| **Runic Overcharge Track** | 1 | Linear track 0-100% | Could be integrated into Charter Board |
| **Reputation Track** | 1 | 0 → 3000 VP (or tiered) | Could be integrated into Charter Board |
| **Capital/Resource Tracker** | 1 per player | Dial or track | For currency tracking |

### B. Tiles

| Component | Quantity | Size | Notes |
|:----------|:---------|:-----|:------|
| **Aetheric Condenser Tile** | 8 | 1" x 1" | Harvester – T1 output |
| **Grinding Wheel Tile** | 6 | 1" x 1" | Refiner – T1 → T1 conversion |
| **Rune Fabricator Tile** | 6 | 1" x 1" | Processor – Multi-input |
| **Containment Field Tile** | 4 | 1" x 1" | Risk mitigation |
| **Conveyor Tile (Straight)** | 30 | 1" x 1" | Directional arrows |
| **Conveyor Tile (Corner)** | 15 | 1" x 1" | 90° turn variants (L/R) |
| **Conveyor Tile (T-Junction)** | 8 | 1" x 1" | Optional splitter/merger |
| **Conveyor Tile (Cross)** | 4 | 1" x 1" | Optional 4-way |
| **Blank/Empty Tiles** | 20 | 1" x 1" | For marking blocked areas |

**Total Building/Conveyor Tiles: ~101**

### C. Cards

#### Contract Cards
| Component | Quantity | Content |
|:----------|:---------|:--------|
| **Tier 1 Contracts** | 15 | Low VP (25-75), T2 resources only, 2-3 turn limits |
| **Tier 2 Contracts** | 12 | Medium VP (100-200), T2+T3 resources, 3-4 turn limits |
| **Tier 3 Contracts** | 8 | High VP (250-500), Complex T3 requirements, 4-5 turn limits |

**Total Contract Cards: 35**

#### Schema Blueprint Cards
| Component | Quantity | Content |
|:----------|:---------|:--------|
| **Basic Blueprints** | 10 | Starting buildings, simple recipes |
| **Advanced Blueprints** | 8 | Unlocked at Journeyman tier |
| **Master Blueprints** | 5 | Unlocked at Master Artisan tier |

**Total Blueprint Cards: 23**

#### Reference Cards
| Component | Quantity | Content |
|:----------|:---------|:--------|
| **Phase Summary Card** | 2-4 | Turn order, phase rules |
| **Building Reference Card** | 2-4 | All buildings, costs, functions |
| **Recipe Reference Card** | 2-4 | All resource conversions |
| **Mandate Reference Card** | 2-4 | All AP actions with costs/effects |

**Total Reference Cards: 8-16**

#### Catastrophe Cards
| Component | Quantity | Content |
|:----------|:---------|:--------|
| **Mana Leak** | 3 | 3x3 shutdown effect |
| **Component Backlash** | 3 | Buffer destruction effect |

**Total Catastrophe Cards: 6**

### D. Tokens & Markers

| Component | Quantity | Material | Notes |
|:----------|:---------|:---------|:------|
| **Raw Mana Vial Tokens** | 30 | Blue cubes/gems | T1 Resource |
| **Catalytic Dust Tokens** | 30 | Gray cubes | T1 Resource |
| **Aetheric Metal Tokens** | 30 | Silver cubes | T1 Resource |
| **Enchanted Filament Tokens** | 20 | Purple cylinders | T2 Resource |
| **Sparkling Essence Tokens** | 20 | Yellow cylinders | T2 Resource |
| **Stabilized Mana Core Tokens** | 10 | Large blue crystal | T3 Resource |
| **Volatile Mana Vial Tokens** | 10 | Red/orange crystal | T3 Resource |
| **Capital Coins (1 value)** | 40 | Cardboard/metal coins | Currency |
| **Capital Coins (5 value)** | 20 | Larger coins | Currency |
| **Capital Coins (25 value)** | 12 | Largest coins | Currency |
| **Action Point Markers** | 4 | Distinct tokens | Per player |
| **Overcharge Meter Marker** | 1 | Red/orange marker | Track position |
| **Reputation Marker** | 1 per player | Player color | Track position |
| **Turn Marker** | 1 | Numbered dial or token | Current cycle |
| **Temporary Buff Tokens** | 8 | "2x" and "3x" indicators | Place on boosted buildings |
| **Blocked/Shutdown Markers** | 6 | Red X tokens | For Catastrophe effects |

**Total Tokens: ~241+**

### E. Timing Components

| Component | Quantity | Notes |
|:----------|:---------|:------|
| **60-Second Sand Timer** | 1 | Production Phase timing |
| **30-Second Sand Timer** | 1 | Catastrophe shutdown duration |

### F. Dice (If needed for randomization)

| Component | Quantity | Notes |
|:----------|:---------|:------|
| **D6 (Direction/Location)** | 2 | For Catastrophe targeting |
| **D8 or Custom Die** | 1 | Contract generation (optional) |

### G. Storage & Organization

| Component | Quantity | Notes |
|:----------|:---------|:------|
| **Resource Bins/Trays** | 3-4 | Sorted by tier |
| **Card Dividers** | 5 | Contract, Blueprint, Catastrophe, Reference |
| **Tile Storage Tray** | 1 | Buildings and conveyors |

---

## III. Implementation Timeline

### Phase 1: Design Finalization (Weeks 1-3)

| Week | Tasks | Deliverables |
|:-----|:------|:-------------|
| **Week 1** | Resolve all **Critical** priority questions | Updated GDD with complete rules |
| **Week 1** | Finalize player count and game mode | Player count specification |
| **Week 1** | Determine grid size for physical prototype | Board dimensions |
| **Week 2** | Complete all resource recipes | Recipe document |
| **Week 2** | Define all building costs and processing times | Building specification sheet |
| **Week 2** | Write complete Contract card content | Contract spreadsheet |
| **Week 3** | Write complete Blueprint card content | Blueprint spreadsheet |
| **Week 3** | Finalize Catastrophe mechanics | Catastrophe rules addendum |
| **Week 3** | Create detailed turn flowchart | Visual rules reference |

### Phase 2: Prototype Construction (Weeks 4-6)

| Week | Tasks | Deliverables |
|:-----|:------|:-------------|
| **Week 4** | Design and print Factory Grid board | Board PDF/print |
| **Week 4** | Design and print Guild Charter board | Board PDF/print |
| **Week 4** | Design and print all building tiles | Tile sheets |
| **Week 5** | Design and print all card types | Card PDFs |
| **Week 5** | Source/create all tokens (cubes, markers) | Token inventory |
| **Week 5** | Acquire sand timers, dice | Component acquisition |
| **Week 6** | Assemble complete prototype | Playable prototype |
| **Week 6** | Write complete rulebook draft v1.0 | Rulebook document |
| **Week 6** | Create setup guide with diagrams | Setup sheet |

### Phase 3: Internal Playtesting (Weeks 7-10)

| Week | Tasks | Focus Areas |
|:-----|:------|:------------|
| **Week 7** | Solo playtests (designer only) | Core loop functionality, timing |
| **Week 7** | Document all rule ambiguities | Issue log |
| **Week 8** | Small group playtests (2-3 trusted testers) | Pacing, fun factor, clarity |
| **Week 8** | Iterate on rules based on feedback | Rulebook v1.1 |
| **Week 9** | Balance testing: AP economy | AP spreadsheet analysis |
| **Week 9** | Balance testing: Resource flow rates | Flow rate calculations |
| **Week 10** | Balance testing: Contract difficulty vs. rewards | VP economy analysis |
| **Week 10** | Balance testing: Overcharge risk vs. reward | Risk threshold tuning |

### Phase 4: External Playtesting (Weeks 11-16)

| Week | Tasks | Participants |
|:-----|:------|:-------------|
| **Week 11-12** | Blind playtests (rules only, no designer) | 3-4 groups, mixed experience |
| **Week 12** | Collect and analyze blind test feedback | Feedback synthesis document |
| **Week 13** | Major revision cycle | Rulebook v2.0, Component updates |
| **Week 14** | Target audience testing (11-12 year olds) | 2-3 groups with parental consent |
| **Week 15** | Experienced gamer playtests | Strategy game enthusiasts |
| **Week 16** | Final feedback integration | Rulebook v2.1 |

### Phase 5: Pre-Production Preparation (Weeks 17-20)

| Week | Tasks | Deliverables |
|:-----|:------|:-------------|
| **Week 17** | Finalize all game content | Locked GDD v2.0 |
| **Week 17** | Complete component specifications | Manufacturing spec sheet |
| **Week 18** | Commission or create final artwork briefs | Art direction document |
| **Week 18** | Graphic design templates for all components | Template files |
| **Week 19** | Final rulebook editing and layout | Print-ready rulebook |
| **Week 19** | Box design and marketing copy | Box mockup |
| **Week 20** | Manufacturing quotes and timeline | Vendor selection |
| **Week 20** | Pre-production sign-off | GO/NO-GO decision |

---

## IV. Playtesting Framework

### A. Key Metrics to Track

| Metric | Target Range | Measurement Method |
|:-------|:-------------|:-------------------|
| **Game Length** | 45-75 minutes | Stopwatch per session |
| **Turns to Win** | 12-20 cycles | Turn counter |
| **AP Utilization Rate** | 85-95% used | AP tracking sheet |
| **Catastrophe Frequency** | 1-3 per game | Event log |
| **Contract Completion Rate** | 60-80% | Contract tracking |
| **Player Downtime** | <2 min between actions | Observation |
| **Rules Questions per Game** | <5 (declining over time) | Question log |

### B. Playtester Feedback Form (Template)

```
SESSION INFO
- Date: ___________
- Players: ___________
- Game Length: ___________
- Winner's Final VP: ___________

RATINGS (1-5 scale)
- Overall Fun: ___
- Rules Clarity: ___
- Pacing: ___
- Strategic Depth: ___
- Replayability Interest: ___
- Theme Integration: ___

OPEN QUESTIONS
1. What was the most enjoyable moment?
2. What was the most frustrating moment?
3. Were any rules confusing? Which?
4. Did the game feel too long, too short, or just right?
5. Would you play again? Why or why not?
6. Any suggestions for improvement?
```

### C. Balance Testing Scenarios

| Scenario | Purpose | Success Criteria |
|:---------|:--------|:-----------------|
| **Rush Strategy** | Test aggressive early-game | Should not guarantee win, but viable |
| **Turtle Strategy** | Test defensive play with Containment Fields | Should not guarantee win, but viable |
| **High-Risk Strategy** | Maximize Overcharge bonuses | High reward possible, high failure rate |
| **No Catastrophe Run** | Never trigger Overcharge | Slower but consistent path to victory |
| **Blueprint Denial** | Ignore "Consult Grand Codex" entirely | Should be suboptimal but not impossible |

---

## V. Pre-Production Readiness Checklist

### A. Game Content Locked

- [ ] All rules finalized (no planned changes)
- [ ] All card text finalized
- [ ] All component quantities confirmed
- [ ] Balance validated through playtesting
- [ ] Rulebook professionally edited
- [ ] FAQ/Errata document prepared

### B. Art & Graphic Design

- [ ] Art style guide created
- [ ] All unique illustrations commissioned/created
- [ ] Iconography system designed
- [ ] Card templates finalized
- [ ] Board layouts finalized
- [ ] Box art designed
- [ ] Token/component art finalized

### C. Manufacturing Specifications

- [ ] Component list with exact quantities
- [ ] Material specifications (cardstock weight, token material, etc.)
- [ ] Box dimensions and insert design
- [ ] Print specifications (colors, finishes)
- [ ] Assembly instructions for manufacturer

### D. Business & Legal

- [ ] Trademark search completed
- [ ] Game name finalized
- [ ] Copyright registration
- [ ] Manufacturing quotes obtained (minimum 3)
- [ ] Budget approved
- [ ] Timeline approved

### E. Marketing Preparation

- [ ] Sell sheet created
- [ ] Promotional images ready
- [ ] Demo copy prepared
- [ ] Crowdfunding page draft (if applicable)
- [ ] Press kit prepared

---

## Appendix A: Recommended Design Decisions

Based on analysis of the GDD, here are recommended resolutions for critical questions:

| Question | Recommendation | Rationale |
|:---------|:---------------|:----------|
| Player count | **1-2 players** (solo or head-to-head) | Matches automation genre; simplifies prototype |
| Grid size | **16x16** for prototype | 32x32 too large for physical play; can scale up digitally |
| Production Phase timer | **Sand timer** (physical) | No app dependency; tactile experience |
| Unused AP | **Lost** (use it or lose it) | Creates tension; rewards planning |
| Processing times | **10-15 seconds** per building operation | Allows meaningful factory output in 60 seconds |
| Building rotation | **Yes, 4 directions** | Increases puzzle depth |
| Starting Capital | **100 Capital** | Allows 2-3 buildings to start |

---

## Appendix B: Suggested Recipe Matrix (Draft)

### Tier 1 → Tier 2 Recipes

| Output | Input 1 | Input 2 | Building | Time |
|:-------|:--------|:--------|:---------|:-----|
| Enchanted Filament | 2 Raw Mana Vials | 1 Catalytic Dust | Rune Fabricator | 15s |
| Sparkling Essence | 1 Catalytic Dust | 2 Aetheric Metals | Rune Fabricator | 15s |

### Tier 2 → Tier 3 Recipes

| Output | Input 1 | Input 2 | Input 3 | Building | Time |
|:-------|:--------|:--------|:--------|:---------|:-----|
| Stabilized Mana Core | 2 Enchanted Filaments | 1 Sparkling Essence | 1 Raw Mana Vial | Rune Fabricator | 20s |
| Volatile Mana Vial | 1 Enchanted Filament | 2 Sparkling Essences | 1 Catalytic Dust | Rune Fabricator | 20s |

---

*Document maintained by: [Designer Name]*  
*Last updated: February 2, 2026*
