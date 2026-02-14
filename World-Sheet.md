# Introduction

The World Sheet was introduced in Twodsix v7.x to provide a centralized location for world data and rudimentary trade management. A World actor serves as the source for Universal World Profile (UWP) data and trade good pricing for a specific planet or station.

The World Sheet is designed to:
- Store and display UWP statistics in a format compatible with Traveller and Cepheus Engine variants (currently set to Cepheus SRD rules, some systems might be slightly different for descriptions)
- Calculate trade codes automatically based on UWP values per Cepheus SRD rules
- Generate trade good pricing using 2d6 checks with modifiers from world characteristics, trade codes, starport class, and travel zones
- Enable drag-and-drop transfer of trade goods to ship cargo holds
- Generate trade reports to chat for reference during speculative trade

**Important:** Trade calculations vary by ruleset. The system currently implements distinct pricing rules for **CE** (Cepheus Engine) and **CDEE/CD/CEL/CLU/AC** (Cepheus Deluxe, Cepheus Light, Cepheus Light Upgraded, Alpha Cephei). Other rulesets (CT, CEATOM, etc.) use the CE pricing table but follow their own characteristic/skill rules.

# Universal World Profile (UWP)

The UWP is the foundation of world data in Traveller-based systems. The World Sheet provides input fields for all standard UWP characteristics and automatically generates the UWP string.

## UWP Fields

The following fields are available on the World Sheet (defined in `src/module/data/world.ts`):

- **Starport** - Quality rating from A (excellent) to E (frontier) or X (no starport)
- **Size** - Planetary diameter code (0-10+, where 0 is asteroid belt, 10 is Earth-sized)
- **Atmosphere** - Atmospheric composition and pressure (0-15+)
- **Hydrographics** - Percentage of surface water (0-10, where 10 is 100%)
- **Population** - Population scale (0-10+, logarithmic)
- **Government** - Government type code (0-15+)
- **Law Level** - Restrictiveness of local laws (0-10+)
- **Tech Level** - Technological advancement (0-15+)

Each field accepts hexadecimal values (0-9, A-F) consistent with standard UWP notation. For example, a UWP of "A867AA9-C" would be entered as:

| Field | Value | Meaning |
|-------|-------|---------|
| Starport | A | Excellent starport |
| Size | 8 | Large (Earth-sized) |
| Atmosphere | 6 | Standard breathable |
| Hydrographics | 7 | 70% water coverage |
| Population | A | Tens of billions |
| Government | A | Charismatic dictator |
| Law Level | 9 | Extreme restrictions |
| Tech Level | C | Tech Level 12 (high tech) |

The system also tracks **populationModifier**, **numPlanetoidBelts**, and **numGasGiants** for complete sector/subsector data.

**Screenshot:**  
<img width="838" height="452" alt="Screenshot 2026-02-14 at 10 37 23 AM" src="https://github.com/user-attachments/assets/1fbcf52d-dd4a-4f93-8b29-6c4fd08d3c9b" />


## Travel Zones

The World Sheet includes a **Travel Zone** field with three options:
- **Green** - Safe for travel (default)
- **Amber** - Travel caution advised
- **Red** - Dangerous, travel prohibited

Travel zones affect trade pricing in CDEE/CD/CLU/AC rulesets. Amber and Red zones add risk premiums to purchase and sale prices.

## Features and Bases

The World Sheet tracks planetary features including:
- Naval Base
- Scout Base
- Pirate Base
- TAS (Travellers' Aid Society)
- HighPort

These features are displayed as icons on the world token and affect the calculated UWP base code (N=Naval, S=Scout, A=Both, G=Scout+Pirate, P=Pirate).

**Screenshot:**
<img width="866" height="771" alt="Screenshot 2026-02-14 at 10 39 12 AM" src="https://github.com/user-attachments/assets/2343ad2e-da28-4130-9cfe-e16efa982a2f" />

## Trade Code Derivation

Trade codes are automatically calculated based on UWP values per **Cepheus SRD rules** (implemented in `src/module/sheets/TwodsixWorldSheet.ts:generateTradeCodes()`). The system derives the following trade codes:

| Code | Name | Conditions |
|------|------|------------|
| **Ag** | Agricultural | Atmosphere 4-9, Hydrographics 4-8, Population 5-7 |
| **As** | Asteroid | Size 0, Atmosphere 0, Hydrographics 0 |
| **Ba** | Barren | Population 0, Government 0, Law Level 0 |
| **De** | Desert | Atmosphere >= 2, Hydrographics 0 |
| **Fl** | Fluid Oceans | Atmosphere >= 10, Hydrographics >= 1 |
| **Ga** | Garden | Size 5, 6, or 8; Atmosphere 4-9; Hydrographics 4-8 |
| **Hi** | High Population | Population >= 9 |
| **Ht** | High Technology | Tech Level >= 12 |
| **Ic** | Ice-Capped | Atmosphere 0-1, Hydrographics >= 1 |
| **In** | Industrial | (Atmosphere 0-2, 4, 7, or 9) AND Population >= 9 |
| **Lo** | Low Population | Population 1-3 |
| **Lt** | Low Technology | Tech Level <= 5 |
| **Na** | Non-Agricultural | Atmosphere 0-3, Hydrographics 0-3, Population >= 6 |
| **Ni** | Non-Industrial | Population 4-6 |
| **Po** | Poor | Atmosphere 2-5, Hydrographics 0-3 |
| **Ri** | Rich | (Atmosphere 6 or 8) AND Population 6-8 |
| **Va** | Vacuum | Atmosphere 0 |
| **Wa** | Water World | Hydrographics 10 |

The World Sheet displays derived trade codes beneath the UWP fields. These codes are used automatically in trade price calculations. World tokens are tinted with colors based on primary trade classification (Garden=green, Water=blue, Desert=orange, Barren=gray, etc.).

# Trade System

The trade system models speculative cargo using the **Cepheus Engine SRD Chapter 7** trade rules. Prices are calculated using 2d6 skill checks modified by world characteristics, trade codes, broker skill, starport class, and travel zones.

## How Trade Pricing Works

Trade pricing follows this workflow (implemented in `src/module/utils/TradeGenerator.ts`):

1. **Base Price** - Each trade good has a base price (in Credits per ton)
2. **Supplier Check** - Roll 2d6 + Broker Skill + Starport Bonus + Supplier Modifier to find goods
3. **Purchase Price Check** - Roll 2d6 + Broker Skill + Trade Code DM + Traffic Mod + Zone Mod
4. **Price Modifier Table** - Look up the check result on the price table (varies by ruleset)
5. **Final Purchase Price** - Base Price × (percentage from table) ± Broker Commission
6. **Sale Price Check** - Roll 2d6 + Broker Skill + Trade Code DM + Traffic Mod + Zone Mod + Illegal Bonus
7. **Final Sale Price** - Base Price × (percentage from table) ± Broker Commission

### Price Modifier Tables

The system uses two different price modifier tables:

**CE (Cepheus Engine, Classic Traveller, Cepheus Atom):**
| Check | Purchase % | Sale % |
|-------|------------|--------|
| 2 | 200% | 40% |
| 3-7 | 180%-110% | 50%-90% |
| 8 | 100% | 100% |
| 9-14 | 90%-40% | 110%-200% |
| 15 | 30% | 300% |
| 16+ | 20% | 400% |

**CDEE/CD/CEL/CLU/AC (Cepheus Deluxe, Light, Upgraded, Alpha Cephei):**
| Check | Purchase % | Sale % |
|-------|------------|--------|
| 2 | 200% | 40% |
| 3-7 | 180%-110% | 50%-90% |
| 8 | 100% | 100% |
| 9-14 | 90%-40% | 110%-160% |
| 15 | 30% | 180% |
| 16+ | 20% | 200% |

The CDEE table is more conservative at high rolls, limiting windfall profits from exceptional sale checks.

### Starport Bonuses (Supplier Check)

Starport class affects the availability of trade goods:

| Starport | Supplier Bonus |
|----------|----------------|
| A | +6 |
| B | +4 |
| C | +2 |
| D, E, X | +0 |

### Traffic Modifiers (CDEE/CD/CLU/AC only)

High-traffic starports have competitive markets. Traffic modifiers apply to price checks:

**Purchase (buying from world):**
- A: +2, B: +1, C: 0, D: -1, E: -2, X: -3 (CLU: -2)

**Sale (selling to world):**
- **CDEE/CD/AC:** A: -1, B: -2, C/D/E: 0, X: +1
- **CLU:** A: -3, B: -2, C: -1, D/E: 0, X: +1

### Zone Safety Modifiers (CDEE/CD/CLU/AC only)

Dangerous zones increase prices due to risk:

**Purchase:**
- Green: 0, Amber: +1, Red: +3

**Sale:**
- Green: 0, Amber: 0, Red: +2

**Illegal Goods Sale Bonus:**
- Green/Amber: +1, Red: +2

## Trade Good Categories

Trade goods are organized into two categories (defined in `src/module/utils/TradeGenerator.ts`):

### Common Goods (Always Available)

These six goods are available on any world at base price:
- **Basic Consumable Goods** - 1,000 Cr/ton, 2D6×5 tons
- **Electronics** - 25,000 Cr/ton, 2D6×5 tons
- **Machine Parts** - 10,000 Cr/ton, 2D6×5 tons
- **Manufactured Goods** - 20,000 Cr/ton, 2D6×5 tons
- **Raw Materials** - 5,000 Cr/ton, 2D6×5 tons
- **Unrefined Ore** - 2,000 Cr/ton, 2D6×5 tons

Common goods use the same 2d6 price checks but have no trade code modifiers.

### Trade Goods (Speculative Cargo)

30+ trade goods with specific trade code modifiers. Examples:

- **Advanced Electronics** (100,000 Cr/ton) - Purchase DM: Ht+2, In+3; Sale DM: Ni+2, Po+1
- **Agricultural Equipment** (150,000 Cr/ton) - Purchase DM: In+3, Ri+2; Sale DM: Ag+2, Ga+1
- **Luxury Goods** (150,000 Cr/ton) - Purchase DM: Ag+2, Ga+3; Sale DM: In+1, Ri+2
- **Medical Equipment** (50,000 Cr/ton) - Purchase DM: Ht+2, In+3; Sale DM: Ni+1, Po+2
- **Weapons** (250,000 Cr/ton, **illegal**) - Purchase DM: In+2; Sale DM: Po+1, Ri+2

The system uses the **largest applicable trade code modifier** for each good. For example, if a world has both Ag (DM+2) and Ga (DM+3) for a good, the system applies DM+3.

## Broker Skill and Local Brokers

**Trader's Broker Skill** (0-15) modifies all purchase and sale checks.

**Local Brokers:**
- Available at starports A-E (capped by starport class: A=4, B=3, C=2, D=1, E=1, X=0)
- Charge commission based on skill level: 1=5%, 2=10%, 3=15%, 4=20%
- Commission increases purchase prices and decreases sale prices
- Useful when the trader has no Broker skill

## Generating Trade Reports

To generate a trade report:

1. Open the World Sheet
2. Click the **Trade** tab
3. Click **"Generate Speculative Trade"** button
4. Configure the dialog:
   - Broker Skill (0-15) or use Local Broker checkbox
   - Supplier Modifier (availability)
   - Buyer Modifier (demand)
   - Restrict to trade codes (limits goods to those with world's trade code DMs)
   - Cap same-world resale (prevents buying and reselling on the same world)
   - Include illegal goods checkbox
5. Click **Generate**

The system will:
- Roll supplier checks to determine available goods
- Roll quantity (using dice formulas like "1D6×5", "2D6", etc.)
- Calculate purchase and sale prices with all applicable modifiers
- Post a formatted report to chat

Trade reports show:
- Good name and quantity available
- Purchase price (if available from this world)
- Sale price (what this world pays for imported goods)
- Trade code DMs and applicability
- Broker commission (if enabled)
 
<img width="499" height="730" alt="Screenshot 2026-02-14 at 10 42 16 AM" src="https://github.com/user-attachments/assets/74844594-2da8-48d6-977f-f3a537543b60" />

<img width="702" height="858" alt="Screenshot 2026-02-14 at 10 45 08 AM" src="https://github.com/user-attachments/assets/2bb5a33b-04c9-4fe3-92b9-13e83ddaf048" />


## Dragging Trade Goods to Ships

Trade goods can be transferred from the World Sheet or chat trade reports to ship cargo holds using drag-and-drop.

### From World Sheet to Ship

1. Open the World Sheet and navigate to the Trade tab (after generating trade)
2. Open the target Ship Sheet
3. Drag a trade row from the World Sheet
4. Drop it onto the Ship Sheet (anywhere on the sheet)
5. Enter the quantity to transfer (up to available max)
6. Click OK

### From Chat to Ship

1. Generate a trade report to chat (from World Sheet)
2. Open the target Ship Sheet
3. Drag a trade row from the chat message
4. Drop it onto the Ship Sheet
5. Enter the quantity to transfer
6. Click OK

The cargo entry created on the ship includes:
- Good name
- Quantity transferred
- Purchase price per ton (at time of transfer)
- Total value

**Important:** Prices are locked at transfer time. If world prices change (e.g., regenerating the trade report after time passes), existing cargo retains its original purchase price.

**Screenshot:**  
![Dragging Trade from Chat to Ship](PLACEHOLDER_IMAGE_URL)

# Settings Affecting Trade

Trade behavior is controlled by the **ruleset** setting under **Game Settings > System Settings**.

## Ruleset Selection

The ruleset determines which price modifier table and optional rules are used:

- **CE (Cepheus Engine)** - Standard Cepheus Engine trade, higher sale multipliers at extremes
- **CT (Classic Traveller)** - Uses CE price table, CT skill mechanics
- **CEATOM (Cepheus Atom)** - Uses CE price table, Atom characteristic system
- **CD/CDEE (Cepheus Deluxe / Deluxe Enhanced)** - Conservative price table, traffic and zone modifiers
- **CEL (Cepheus Light)** - Conservative price table, traffic and zone modifiers
- **CLU (Cepheus Light Upgraded)** - Conservative price table, stricter traffic penalties
- **AC (Alpha Cephei)** - Conservative price table, traffic and zone modifiers

Changing the ruleset affects:
- Which price modifier table is used
- Whether traffic modifiers apply (A/B/C starport effects)
- Whether zone safety modifiers apply (Amber/Red premiums)
- Roll mechanics for skill checks

**Screenshot:**  
![Ruleset Setting](PLACEHOLDER_IMAGE_URL)

## Price Display Format

**Note:** Currently, prices are displayed in **Credits (Cr)**. The system uses base prices in credits per ton as specified in the Cepheus SRD. For large trades, GMs may want to track values in KCr (thousands) or MCr (millions) manually.

## Automatic Trade Code Calculation

Trade codes are always automatically recalculated whenever UWP values change. The system uses the `generateTradeCodes()` function to derive codes per Cepheus SRD rules each time the world sheet renders.

# World Sheet Workflow Example

Here's a typical workflow for using the World Sheet in play:

### Step 1: Create and Configure the World

1. Create a World actor for the planet the party is visiting (e.g., "Regina")
2. Enter the UWP values:
   - Starport: A
   - Size: 8
   - Atmosphere: 6
   - Hydrographics: 7
   - Population: A (10)
   - Government: 5
   - Law Level: 9
   - Tech Level: C (12)
3. Set Travel Zone: Green
4. Add features: Naval Base, Scout Base
5. Save the world

The system automatically:
- Calculates trade codes: Hi, Ht, Ri
- Generates UWP string: "A867A59-C A"
- Tints the world token (if placed on a scene)

## Step 2: Generate Trade Report

1. Open the World Sheet and click the Trade tab
2. Click "Generate Speculative Trade"
3. Enter Broker Skill 2
4. Leave other modifiers at 0
5. Uncheck "Restrict to trade codes"
6. Check "Include illegal goods"
7. Click Generate

The system rolls:
- Supplier check: 2d6 + 2 (Broker) + 6 (Starport A) = high availability
- Purchase checks for each good: 2d6 + 2 (Broker) + Trade DMs
- Sale checks for each good: 2d6 + 2 (Broker) + Trade DMs
- Applies Hi, Ht, Ri modifiers where relevant

Trade report posts to chat showing available goods, quantities, and prices.

## Step 3: Purchase Cargo

1. Players review the trade report and identify profitable goods
2. Example: Luxury Goods available, 5 tons, purchase price 135,000 Cr/ton
3. Drag the Luxury Goods row from chat to the ship sheet
4. Enter quantity: 5
5. Click OK

Cargo entry created on ship:
- Luxury Goods, 5 tons, 135,000 Cr/ton, Total: 675,000 Cr

## Step 4: Travel to Destination

1. Party travels to destination world (e.g., "Catuz")
2. Create or open the destination World actor
3. Enter Catuz UWP: "A967742-9"
4. Trade codes automatically calculated: Ag, Ga, Ri
5. Generate trade report for Catuz

## Step 5: Sell Cargo

1. Review Catuz trade report to see sale prices
2. Example: Luxury Goods sale price on Catuz: 180,000 Cr/ton (Ag +1, Ga +3, Ri +2)
3. Manually track sale: 5 tons × 180,000 = 900,000 Cr
4. Profit: 900,000 - 675,000 = 225,000 Cr
5. Update ship finances
6. Delete cargo entry from ship

**Note:** The system does not automatically apply cargo sales. GMs and players must track transactions manually and update ship finances.

# Tips for Trade Management

- **Keep World actors for major trade hubs** - Create persistent World actors for frequently visited systems
- **Use consistent UWP notation** - Hexadecimal values (0-9, A-F) for all UWP fields
- **Regenerate trade reports when time passes** - Trade availability and prices are randomly generated per Cepheus rules
- **Check cargo capacity before loading** - Ships have finite cargo tonnage
- **Track purchase locations** - Add notes to cargo items indicating where they were purchased and at what price
- **Use broker NPCs for narrative flavor** - Local broker checkbox represents hiring an NPC
- **Restrict to trade codes for realistic markets** - Checking this option limits goods to those with world-appropriate modifiers
- **Zone matters for CDEE/CD/CLU/AC** - Red zones offer higher profits but also higher costs
- **Illegal goods are risky but profitable** - DM+1 or +2 on sale checks, but subject to Law Level enforcement

# Limitations

- World Sheet trade prices do not automatically update cargo already stored on ships. Cargo retains its purchase price at time of transfer.
- Drag-and-drop is only supported from World Sheet to Ship Sheet. Dropping trade goods onto traveller or non-ship actors shows a warning.
- Cargo sales are not automated. Players must manually calculate profit/loss and update ship finances.
- Trade reports reflect a single moment in time. Real-world economies would shift over time, requiring GMs to regenerate reports or rule on how prices change.
- Some rulesets have complex trade modifiers (e.g., speculative availability rolls, passenger trade, mail contracts) that are not fully automated.
- The system does not track supply/demand dynamics across worlds. GMs may need to manually adjust or restrict goods if the party repeatedly farms the same trade route.
- Broker commission is applied to prices, but the system does not automatically deduct the commission from ship finances.
- Law Level enforcement for illegal goods is not automated. GMs must manually adjudicate smuggling checks and penalties.