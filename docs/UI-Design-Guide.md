# Subsisters - UI Mockup Guide & Recommendations

## 📦 What's Included

I've created three interactive HTML mockups for you:

### 1. **deck-builder-mockup.html**

Interactive deck building interface showing:

- Collection panel with filterable cards (weapons, items, evolutions, synergies)
- Deck panel (20-25 card limit)
- Drag-style interaction (click to add/remove)
- Card rarity colors (white/blue/purple/gold)
- Hover tooltips with full card info
- Deck count tracker
- Functional filters and buttons

**Key Features:**

- Synth-wave color scheme (cyan/magenta/dark purple)
- Neon glow effects on hover
- Copy limits per rarity
- Interactive card management

### 2. **levelup-card-selection.html**

In-game level-up screen mockup showing:

- 3 cards presented on level up
- Keyboard shortcuts (1/2/3) or click to select
- Blurred gameplay background
- Card animations (appear, hover, select)
- Stat changes clearly shown (upgrades highlighted)
- Time-freeze aesthetic

**Key Features:**

- Dramatic presentation (gold "LEVEL UP" text)
- Quick selection (2-5 seconds typical)
- Visual hierarchy (important info largest)
- Rarity-based glow effects

### 3. **gameplay-flow-map.html**

Complete gameplay flow visualization showing:

- 6 phases of gameplay (Pre-run → Run → Post-run → Loop)
- All decision points
- Time estimates for each phase
- Interactive nodes (click for details)
- Color-coded by node type
- Info panel with detailed explanations

**Key Features:**

- Visual flowchart of entire game loop
- Click nodes to see detailed information
- Shows meta-progression feedback loop
- Helps identify pacing issues

---

## 🎨 Design Principles Applied

### Color Scheme

```text
Primary:   #00ffff (Cyan) - Player actions, info
Secondary: #ff00ff (Magenta) - Emphasis, actions
Accent:    #ffd700 (Gold) - Important, legendary
Success:   #00ff00 (Green) - Positive, start
Danger:    #ff0000 (Red) - Death, end
Background: #0a0a1f → #1a0a2e (Dark purple gradient)
```

### Typography

- **Font:** Courier New (monospace) - Retro-future feel
- **Sizes:** Large for important info (3-4em), medium for content (1-1.5em), small for metadata (0.7-0.9em)
- **Effects:** Text shadows with glow (0 0 10px color)
- **Letter spacing:** 0.05-0.2em for headers

### Visual Effects

- **Glow:** Drop shadows and box shadows with color
- **Scan lines:** Diagonal repeating gradients
- **Animations:** Subtle pulse, glow, float
- **Hover:** Scale up (1.05-1.1x), stronger glow
- **Transitions:** 0.3-0.4s cubic-bezier for smooth feel

---

## 🛠️ Tool Recommendations

### For Static Mockups (Pre-Development)

**1. Figma (Recommended) - FREE**

- Best for: UI/UX design, deck builder interface, menus
- Pros:
  - Component system perfect for cards
  - Easy to share and iterate
  - Can create interactive prototypes
  - Auto-layout for responsive design
- Cons:
  - Learning curve if new to design tools
- **Use for:** Deck builder, character select, main menu, HUD

**2. Excalidraw - FREE**

- Best for: Quick sketches, flow diagrams, brainstorming
- Pros:
  - Extremely fast
  - Hand-drawn aesthetic
  - Great for sharing ideas
- Cons:
  - Not pixel-perfect
  - Limited styling
- **Use for:** Combat flow, spawn patterns, enemy behaviors

**3. Miro - FREE (with limits)**

- Best for: System design, gameplay loops, architecture
- Pros:
  - Infinite canvas
  - Great for big-picture planning
  - Collaborative
- Cons:
  - Can get messy
- **Use for:** Overall game systems, progression trees

### For Interactive Prototypes

**4. HTML/CSS/JS (What I used) - FREE**

- Best for: Functional prototypes, testing interactions
- Pros:
  - Can test real interactions
  - Easy to iterate
  - Can become actual UI code
- Cons:
  - Requires coding knowledge
- **Use for:** Testing card selection feel, menu navigation

**5. Phaser Editor 2D - ~$90 (optional)**

- Best for: Phaser-specific scene layouts
- Pros:
  - Visual scene editor
  - Direct Phaser integration
  - Sprite placement
- Cons:
  - Paid tool
  - Learning curve
- **Use for:** Arena layouts, sprite positioning

### For Level/Arena Design

**6. Tiled Map Editor - FREE**

- Best for: Arena layouts, spawn zones, obstacles
- Pros:
  - Industry standard
  - Phaser integration
  - Layer system
- Cons:
  - Tile-based (might not fit your style)
- **Use for:** Level layouts if using tilemaps

### For Visual Assets

**7. Piskel - FREE (browser)**

- Best for: Pixel art, sprite animations
- Pros:
  - Simple interface
  - Animation timeline
  - Export sprite sheets
- Cons:
  - Basic features
- **Use for:** Character sprites, weapon effects

**8. Aseprite - $20**

- Best for: Professional pixel art
- Pros:
  - Industry standard for pixel art
  - Powerful animation tools
  - Layer system
- Cons:
  - Paid
- **Use for:** Character animations, detailed sprites

---

## 📋 Next Steps Recommendations

### Immediate Actions

1. **Test the HTML mockups**
   - Open in browser
   - Click around and test interactions
   - Note what feels good/bad
   - Share with potential players for feedback

2. **Choose your primary tool**
   - If you're comfortable coding → Use HTML/CSS/JS for prototypes
   - If you prefer visual tools → Start with Figma
   - For quick ideas → Use Excalidraw

3. **Create your first mockup**
   - Start with the deck builder (most complex UI)
   - Get the card visual design right first
   - Then do main menu and character select

### UI Design Workflow

```text
1. Sketch (Excalidraw or paper)
   ↓
2. High-fidelity mockup (Figma or HTML)
   ↓
3. Get feedback
   ↓
4. Iterate
   ↓
5. Implement in Phaser
```

### Critical UI Elements to Mock Up

**Priority 1 (Must have before coding):**

- [ ] Deck builder interface
- [ ] Level-up card selection
- [ ] Main menu
- [ ] In-game HUD

**Priority 2 (Nice to have):**

- [ ] Character select screen
- [ ] Post-run stats screen
- [ ] Unlock notification
- [ ] Pause menu

**Priority 3 (Can design while coding):**

- [ ] Settings menu
- [ ] Collection browser
- [ ] Achievement display
- [ ] Tutorial overlays

---

## 💡 Design Tips for Your Game

### Deck Builder Interface

**Key Considerations:**

1. **Card Visibility:** Players need to see 20-30 cards at once
   - Solution: Grid layout with good spacing
   - Allow zoom or enlarge on hover

2. **Filtering:** Essential for finding cards quickly
   - Weapon/Item/Evolution/Synergy tabs
   - Search by name
   - Sort by rarity, level, type

3. **Deck Summary:** Show at-a-glance info
   - Card count (23/25)
   - Rarity distribution
   - Weapon count vs Item count
   - Average level

4. **Quick Actions:**
   - Double-click to add/remove
   - Right-click for details
   - Keyboard shortcuts
   - "Clear deck" and "Random deck" options

### Level-Up Card Selection

**Key Considerations:**

1. **Speed:** Players should decide in 2-5 seconds
   - Large, clear cards
   - Important info prominent
   - Keyboard shortcuts (1/2/3)

2. **Information Hierarchy:**

   ```text
   Most Important: Card name, icon
   Important: What it does (upgrade/new)
   Nice to have: Detailed stats
   ```

3. **Visual Feedback:**
   - Hover effect immediately
   - Selection animation dramatic
   - Return to game seamless

4. **Accessibility:**
   - High contrast
   - Large text
   - Color not the only indicator

### In-Game HUD

**Key Considerations:**

1. **Minimal:** Don't cover gameplay
2. **Essential Info Only:**
   - Player HP (large, always visible)
   - Current level / XP bar
   - Timer (small, corner)
   - Active weapons (icons only)

3. **Placement:**

   ```text
   Top-left: Level & XP
   Top-right: Timer
   Bottom-center: HP bar (large)
   Bottom-left: Active weapons
   Bottom-right: Active items
   ```

---

## 🎮 Game Feel Considerations

### Juice & Polish

Your mockups should test:

1. **Timing:**
   - How fast do cards appear?
   - How long does hover take to trigger?
   - Selection animation duration?

2. **Audio Cues:** (note in mockups)
   - Card hover: Soft synth blip
   - Card select: Power chord
   - Level up: Crescendo
   - Evolution: Dramatic fanfare

3. **Screen Effects:**
   - Level up: Gold flash
   - Evolution: Rainbow explosion
   - Death: Red fade
   - Victory: Gold confetti

### Responsive Design

Test your UI at:

- 1920x1080 (primary)
- 1366x768 (common laptop)
- 2560x1440 (high-end)

Ensure:

- Cards scale appropriately
- Text remains readable
- Buttons stay clickable
- No overlap or cut-off

---

## 📚 Resources

### Figma Templates

- Search Figma Community for "card game UI"
- Look at: Hearthstone, Slay the Spire UI kits
- Adapt to your style

### Inspiration

- **Vampire Survivors:** Clean, minimal HUD
- **Slay the Spire:** Excellent card presentation
- **Hades:** Great use of neon colors
- **Hotline Miami:** Synth-wave aesthetic

### Phaser UI Libraries

- **phaser3-rex-plugins:** UI components
- **PhaserUI:** Pre-built UI elements
- Or roll your own (recommended for learning)

---

## ✅ Validation Checklist

Before implementing in code:

**Deck Builder:**

- [ ] Can see 20+ cards at once?
- [ ] Easy to add/remove cards?
- [ ] Clear deck count visible?
- [ ] Filtering works intuitively?
- [ ] Tooltips show enough info?

**Level-Up Screen:**

- [ ] Cards appear fast (< 0.5s)?
- [ ] Selection is obvious?
- [ ] Can decide in < 5 seconds?
- [ ] Stats clearly show upgrade?
- [ ] Works with keyboard?

**Gameplay Flow:**

- [ ] All phases identified?
- [ ] Decision points clear?
- [ ] Timing feels right?
- [ ] Loop is compelling?
- [ ] Progression evident?

---

## 🚀 Implementation Tips

### From Mockup to Code

1. **Start with static layout**
   - Get positioning right
   - No interactivity yet

2. **Add basic interaction**
   - Click handlers
   - Hover states

3. **Add animations**
   - Tweens for movement
   - Particles for effects

4. **Polish**
   - Sounds
   - Screen shake
   - Juice

### Phaser-Specific Tips

```typescript
// Card as Phaser GameObject
class Card extends Phaser.GameObjects.Container {
  constructor(scene, x, y, cardData) {
    super(scene, x, y);
    
    // Background
    this.bg = scene.add.rectangle(0, 0, 200, 300, 0x1a0a2e);
    this.add(this.bg);
    
    // Icon
    this.icon = scene.add.text(0, -50, cardData.icon, {
      fontSize: '64px'
    });
    this.add(this.icon);
    
    // Interactive
    this.setSize(200, 300);
    this.setInteractive();
    this.on('pointerover', () => this.onHover());
    this.on('pointerout', () => this.onHoverEnd());
  }
  
  onHover() {
    this.scene.tweens.add({
      targets: this,
      scale: 1.1,
      duration: 200
    });
  }
}
```

---

## 🎯 Final Recommendations

### Best Workflow for You

Based on your project (solo dev, Phaser + TypeScript):

1. **Use Figma for:**
   - Initial designs
   - Sharing with testers
   - Style guide creation

2. **Use HTML mockups for:**
   - Testing interactions
   - Validating timing
   - Getting feedback on feel

3. **Use Excalidraw for:**
   - Quick brainstorming
   - Combat flow diagrams
   - Enemy patterns

4. **Skip:**
   - Heavy prototyping tools (Unity, Construct)
   - 3D modeling software
   - Video editing (until trailer time)

### Time Investment

**Week 1: Design Phase**

- Day 1-2: Deck builder mockup (Figma)
- Day 3: Level-up screen mockup
- Day 4: Main menu + character select
- Day 5: In-game HUD
- Day 6-7: Get feedback, iterate

**Week 2-4: Implementation**

- Implement designs in Phaser
- Test with real data
- Iterate based on feel

---

**Remember:** The mockups I created are fully interactive - open them in a browser and click around! They demonstrate the interactions and timing you should aim for.

Good luck with your game! The deck building mechanic is genuinely unique in the bullet heaven space. 🚀✨
