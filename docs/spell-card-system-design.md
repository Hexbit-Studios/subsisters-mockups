# Spell Card & Hand Management System Design

## 🎴 Core Concept

**Deck building meets hand management meets bullet heaven**

Players build a deck before each run that contains:
- **Permanent Upgrades:** Weapons, Items, Evolutions, Synergies
- **Spell Cards:** Single-use powerful effects that go to your hand

During the run:
- Start with 3 cards in hand (drawn from deck)
- Can play spells from hand anytime for resource cost
- On level up: Draw 1 card → Then pick 1 of 3 cards to play for free
- Spells gain power the longer you hold them

---

## ⚡ Resource System Options

### Option A: Mana System (Recommended)

**Mana Pool:**
- Starts at 100, increases with levels (+10 per level)
- Regenerates over time (5 per second)
- Regenerates faster from kills (+2 per kill)

**Spell Costs:**
- Minor spells: 20-30 mana
- Major spells: 50-70 mana
- Ultimate spells: 100+ mana

**Why this works:**
- Familiar to players
- Allows for resource management decisions
- Ties into the action (kills = more mana)
- Creates tension (save mana or spend it?)

### Option B: Charge System

**Charges:**
- Build charges from kills (1 charge per 5 kills)
- Max charges: 10
- Spells cost 1-5 charges

**Why this works:**
- Simpler than mana
- Directly rewards aggression
- Easy to understand visually

### Option C: Cooldown System

**No resource, just cooldowns:**
- Each spell has individual cooldown
- Playing a spell starts its timer
- Can't play same spell again until ready

**Why this works:**
- No resource to track
- Encourages diverse spell usage
- Simpler UI

**Recommendation: Option A (Mana) - most flexible and strategic**

---

## 🃏 Card Flow System

### Phase 1: Game Start
```
Deck → Shuffle → Draw 3 cards to hand
```

Your starting hand of 3 cards can be:
- All permanent upgrades (weapons/items)
- All spells
- Mix of both

### Phase 2: During Combat

**Playing from Hand:**
```
Player Action → Click spell card → Pay mana cost → Spell activates
```

**Spell holds in hand:**
- Each level you hold a spell, it gains power
- Visual indicator shows power level (stars/glow)
- Trade-off: Use now for immediate help, or save for bigger impact?

### Phase 3: Level Up

**New Flow:**
```
1. Fill XP bar
2. LEVEL UP! screen appears
3. Draw 1 card from deck to hand (if room)
4. Show 3 cards to choose from deck
5. Pick 1 card to play FOR FREE
   - If permanent upgrade: Apply it
   - If spell: Cast it immediately (ignores mana cost)
6. Return to combat
```

**Key Decision:**
- The 3 cards shown can be permanents OR spells
- If you pick a spell to play for free, you skip getting a permanent upgrade
- But the spell is likely more powerful since you're "spending" a level-up on it
- Creates interesting choices!

---

## 🎯 Card Types Breakdown

### Permanent Upgrade Cards
*Same as before, but now share deck space with spells*

**Weapons (12 zodiac):**
- Aries, Taurus, Gemini, etc.
- When drawn to hand: Sits there until you pick it at level-up
- When picked at level-up: Gain weapon or level it up

**Items (10 celestial):**
- Galaxy Heart, Comet Core, etc.
- Same behavior as weapons

**Evolutions (15+):**
- Auto-drawn when conditions met
- Or can be in hand waiting for you to meet conditions

### Spell Cards (NEW!)
*Single-use powerful effects*

**Offensive Spells:**
```
METEOR STRIKE
Cost: 50 mana
Effect: Drop a massive meteor at target location, dealing 500 damage in large area
Scaling: +100 damage per level held
Rarity: Common
```

```
CONSTELLATION BEAM
Cost: 70 mana
Effect: Fire a piercing beam across screen, dealing 300 damage to all enemies hit
Scaling: +50 damage and +10% width per level held
Rarity: Rare
```

```
COSMIC ANNIHILATION
Cost: 100 mana
Effect: Clear all enemies on screen, dealing 1000+ damage
Scaling: +200 damage per level held
Rarity: Epic
```

**Defensive Spells:**
```
TEMPORAL SHIELD
Cost: 40 mana
Effect: Become invulnerable for 3 seconds
Scaling: +1 second per level held
Rarity: Rare
```

```
BLINK STEP
Cost: 30 mana
Effect: Teleport to target location, leaving behind a damaging afterimage
Scaling: +50% afterimage damage per level held
Rarity: Common
```

**Utility Spells:**
```
XP SURGE
Cost: 60 mana
Effect: Instantly gain 50% of a level worth of XP
Scaling: +10% per level held
Rarity: Rare
```

```
TIME DILATION
Cost: 80 mana
Effect: Slow all enemies by 50% for 10 seconds
Scaling: +5% slow per level held
Rarity: Epic
```

**Summoning Spells:**
```
STAR GUARDIAN
Cost: 50 mana
Effect: Summon a shooting star that orbits you for 30 seconds, dealing damage
Scaling: +10 seconds and +20% damage per level held
Rarity: Rare
```

---

## 🎲 Hand Management Rules

### Hand Size
- **Max hand size: 7 cards**
- If hand is full and you draw, must discard 1 card
- Discarded cards go to discard pile (can be reshuffled when deck empty)

### Drawing Cards
- Start of run: Draw 3
- Level up: Draw 1 (before choosing)
- Spell effect: Some spells let you draw extra cards
- Deck empty: Shuffle discard pile back into deck

### Deck Size Implications
- 25 card deck with mix of permanents and spells
- Example split: 15 permanents + 10 spells
- Or: 20 permanents + 5 spells (fewer spells, more consistent)
- Player chooses ratio in deck builder!

---

## 💎 Scaling System: "Constellation Power"

### How It Works

**Each spell has a "held level" counter:**
```
Level 1: Base power (just drew it)
Level 2: +1 level held (slightly stronger)
Level 3: +2 levels held (notably stronger)
Level 4+: +3+ levels held (significantly stronger)
```

**Visual Indicator:**
```
★ = Held 1 level
★★ = Held 2 levels  
★★★ = Held 3 levels
â˜…â˜…â˜…â˜… = Held 4+ levels (max glow)
```

**Example:**
```
METEOR STRIKE
Base (★): 500 damage
+1 (★★): 600 damage  
+2 (★★★): 700 damage
+3 (â˜…â˜…â˜…â˜…): 800 damage
Max at 4 stars
```

### Strategic Depth

**When to play:**
- Early: Immediate help, smaller impact
- Late: Bigger impact, but had to survive without it

**Risk/Reward:**
- Hold for 4 levels = powerful but you had fewer options
- Use immediately = helpful now but less impactful

---

## 🎮 Level-Up Choice Dynamics

### Scenario 1: All Permanent Upgrades
```
Choose 1:
[Aries +1] [Galaxy Heart +1] [Gemini New Weapon]
```
Standard choice - pick best permanent upgrade

### Scenario 2: Mix of Permanents and Spells
```
Choose 1:
[Aries +1] [METEOR STRIKE ★★★] [Gemini New Weapon]
```
Tough choice:
- Aries = strengthen core weapon
- Meteor = big immediate impact, uses up choice
- Gemini = new weapon

### Scenario 3: High-Level Held Spell
```
Choose 1:
[Aries +1] [COSMIC ANNIHILATION â˜…â˜…â˜…â˜…] [Galaxy Heart +1]
```
That spell has been in your hand for 4 levels... it's VERY powerful now
Tempting to pick it!

### Scenario 4: Multiple Spells
```
Choose 1:
[METEOR ★] [BLINK STEP ★★] [SHIELD ★★★]
```
All spells - pick based on current need:
- Need damage? Meteor
- Need mobility? Blink
- About to die? Shield

**This creates amazing decision-making!**

---

## 🎨 UI Mockup Needs

### In-Game HUD Additions

**Hand Display (Bottom-Right):**
```
┌─────────────────────────────┐
│  YOUR HAND                  │
│                             │
│  [Card] [Card] [Card]       │
│   30★   50★★  70★★★         │
│                             │
│  Mana: ████░░ 67/100        │
└─────────────────────────────┘
```

**Card in Hand:**
- Small card visual
- Mana cost on top-left
- Star rating on top-right
- Click/hotkey to play

**Mana Bar:**
- Below hand
- Fills from kills and time
- Glows when full

### Level-Up Screen Update

**New flow:**
```
┌──────────────────────────────┐
│       ✦ LEVEL UP! ✦          │
│        Level 5 → 6           │
│                              │
│  [Drew: METEOR STRIKE ★]     │  ← Shows card drawn to hand
│   Added to hand!             │
│                              │
│  Now choose 1 to play:       │
│                              │
│  [ARIES +1]                  │
│  [METEOR ★★★]                │  ← This one held 3 levels!
│  [GEMINI NEW]                │
│                              │
└──────────────────────────────┘
```

**Key UI Elements:**
- Show what card was drawn (briefly)
- Then show 3 choices
- Highlight spells with star count
- Tooltip shows full spell effect with current power

---

## ⚖️ Balance Considerations

### Deck Building Decisions

**Permanent-Heavy Deck (20 permanents, 5 spells):**
- Pros: Consistent power growth, reliable weapons
- Cons: Fewer tactical options, less flexibility
- Playstyle: Steady, methodical

**Spell-Heavy Deck (10 permanents, 15 spells):**
- Pros: Tons of options, high skill ceiling
- Cons: Less reliable permanent power
- Playstyle: Reactive, tactical

**Balanced Deck (15 permanents, 10 spells):**
- Middle ground

### Mana Economy

**Early Game (Levels 1-5):**
- Mana: 100-150
- Spell costs: 20-30 for basic spells
- Can cast 3-5 spells per level

**Mid Game (Levels 6-15):**
- Mana: 150-250
- Spell costs: 30-70
- Can cast 3-4 spells per level

**Late Game (Levels 16+):**
- Mana: 250+
- Spell costs: 50-100
- Can cast 2-3 big spells per level

### Spell Power vs Permanent Power

**Spell power needs to be worth "spending" a level-up:**
- Base spell = roughly equal to 1 level of weapon
- Held 2 levels = ~1.5x level value
- Held 3-4 levels = ~2x level value

**Example:**
```
Aries level up: +15 damage per shot
vs
Meteor Strike (held 3 levels): 700 damage once

If you fire Aries 50 times = 750 damage total
So Meteor held 3 levels is roughly equivalent
```

---

## 🔧 Implementation Phases

### Phase 1: Basic System
- [ ] Add mana resource to player
- [ ] Create hand UI (bottom-right)
- [ ] Implement 5 simple spell cards
- [ ] Allow playing spells from hand
- [ ] Test if it feels good

### Phase 2: Level-Up Integration  
- [ ] Draw 1 card to hand on level-up
- [ ] Show drawn card briefly
- [ ] Spells can appear in level-up choices
- [ ] Playing spell from choice is free

### Phase 3: Scaling System
- [ ] Track "levels held" on each card in hand
- [ ] Increment on each level-up
- [ ] Modify spell power based on stars
- [ ] Add visual star indicators

### Phase 4: Balance & Polish
- [ ] Tune mana costs
- [ ] Balance spell power
- [ ] Add spell animations
- [ ] Sound effects
- [ ] Juice the hand UI

---

## 🎯 Design Goals Achieved

### ✅ Adds Strategic Depth
- Hand management decisions
- Resource management (mana)
- Hold vs play tension

### ✅ Maintains Fast Pace
- Spells are instant activation
- Level-up still 2-5 seconds
- Optional complexity (can ignore spells)

### ✅ Increases Build Variety
- Spell-heavy builds
- Permanent-heavy builds
- Hybrid builds

### ✅ Creates "Wow" Moments
- Holding spell for 4 levels then unleashing it
- Perfectly timed defensive spell
- Drawing exactly the spell you need

### ✅ Differentiates from Competitors
- No other bullet heaven has hand management
- Unique in the genre
- Combines best of roguelikes and auto-battlers

---

## ❓ Open Questions to Decide

1. **Mana or Charges?**
   - Mana more flexible, charges simpler

2. **Max hand size?**
   - 7 feels right, but could be 5 or 10

3. **How many spells in a 25-card deck?**
   - 5-10 seems balanced
   - Let players decide ratio

4. **Can you play spells while level-up screen is up?**
   - Probably no (time is frozen)

5. **What happens if hand is full and you draw?**
   - Auto-discard oldest card?
   - Force player to discard?
   - Prevent drawing?

6. **Do evolution cards go to hand or auto-apply?**
   - Could go to hand and wait for conditions
   - Or auto-apply when conditions met

7. **Hotkeys for spells?**
   - 1-7 for hand positions?
   - Q, W, E, R keys?
   - Click only?

---

## 🚀 Next Steps

1. Create hand UI mockup
2. Design 10-15 starter spell cards
3. Prototype mana system
4. Test playing spells during combat
5. Implement draw-on-level-up
6. Playtest to see if it's fun!

---

**This system adds SO much depth while maintaining the fast-paced feel. It's like you're getting Slay the Spire's best feature (interesting card choices) into a Vampire Survivors format. Brilliant idea!**
