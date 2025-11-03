# How to Share Your Subsisters Mockups

## 🎯 Quick Answer by Audience

| Audience | Best Method | Why |
|----------|-------------|-----|
| Friends/Testers | GitHub Pages (free) | Easy link, looks professional |
| Social Media | Netlify Drop + GIF/video | Quick deploy + visual preview |
| Potential Players | itch.io page | Gaming audience, built-in feedback |
| Investors/Publishers | Password-protected site | Professional, controlled access |
| Development Team | GitHub repo | Version control, collaborative |

---

## 🚀 Method 1: GitHub Pages (Recommended for Most Cases)

**Best for:** Sharing with testers, potential players, posting on social media  
**Cost:** FREE  
**Difficulty:** Easy (10 minutes)  
**Result:** https://yourusername.github.io/subsisters-mockups/

### Step-by-Step:

1. **Create GitHub account** (if you don't have one)
   - Go to github.com
   - Sign up for free

2. **Create new repository**
   ```
   Name: subsisters-mockups
   Description: Interactive UI mockups for Subsisters
   ✓ Public
   ✓ Add README
   ```

3. **Upload your HTML files**
   - Click "Add file" → "Upload files"
   - Drag all your .html files:
     - deck-builder-mockup.html
     - levelup-card-selection.html
     - gameplay-flow-map.html
     - hand-management-hud.html
     - levelup-with-spells.html
     - deck-builder-with-spells.html
   - Commit changes

4. **Enable GitHub Pages**
   - Go to Settings → Pages
   - Source: Deploy from branch
   - Branch: main
   - Folder: / (root)
   - Save

5. **Wait 1-2 minutes**, then visit:
   ```
   https://yourusername.github.io/subsisters-mockups/deck-builder-mockup.html
   ```

6. **Create an index page** (optional but recommended)
   - Create `index.html` with links to all mockups
   - See template below

### Index Page Template:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Subsisters - Interactive Mockups</title>
    <style>
        body {
            font-family: 'Courier New', monospace;
            background: linear-gradient(180deg, #0a0a1f 0%, #1a0a2e 100%);
            color: #00ffff;
            padding: 40px;
            min-height: 100vh;
        }
        .container {
            max-width: 1000px;
            margin: 0 auto;
        }
        h1 {
            text-align: center;
            font-size: 3em;
            text-shadow: 0 0 20px #00ffff, 0 0 40px #ff00ff;
            margin-bottom: 20px;
        }
        .subtitle {
            text-align: center;
            font-size: 1.2em;
            color: #ff00ff;
            margin-bottom: 50px;
        }
        .mockup-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-bottom: 50px;
        }
        .mockup-card {
            background: rgba(0, 0, 0, 0.7);
            border: 2px solid #00ffff;
            border-radius: 10px;
            padding: 30px;
            text-align: center;
            transition: all 0.3s;
            cursor: pointer;
        }
        .mockup-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 10px 40px rgba(0, 255, 255, 0.5);
            border-color: #ff00ff;
        }
        .mockup-icon {
            font-size: 4em;
            margin-bottom: 20px;
        }
        .mockup-title {
            font-size: 1.5em;
            margin-bottom: 15px;
            color: #ffd700;
        }
        .mockup-desc {
            font-size: 0.9em;
            line-height: 1.6;
            opacity: 0.9;
        }
        .btn {
            display: inline-block;
            margin-top: 15px;
            padding: 12px 30px;
            background: rgba(0, 255, 255, 0.2);
            border: 2px solid #00ffff;
            border-radius: 5px;
            color: #00ffff;
            text-decoration: none;
            font-weight: bold;
            transition: all 0.3s;
        }
        .btn:hover {
            background: rgba(0, 255, 255, 0.4);
            box-shadow: 0 0 20px #00ffff;
        }
        .about {
            background: rgba(0, 0, 0, 0.5);
            border: 2px solid #ff00ff;
            border-radius: 10px;
            padding: 30px;
            margin-bottom: 30px;
        }
        .about h2 {
            color: #ff00ff;
            margin-bottom: 15px;
        }
        .footer {
            text-align: center;
            opacity: 0.7;
            margin-top: 50px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>✦ SUBSISTERS ✦</h1>
        <div class="subtitle">Interactive UI Mockups</div>

        <div class="about">
            <h2>About This Project</h2>
            <p>
                Subsisters is a bullet heaven roguelike that combines pre-run deck building 
                with real-time hand management. Think "Slay the Spire meets Vampire Survivors" 
                with a synth-wave cosmic aesthetic.
            </p>
            <p style="margin-top: 15px;">
                These mockups demonstrate the game's unique mechanics. All are fully interactive - 
                click around and explore!
            </p>
        </div>

        <div class="mockup-grid">
            <div class="mockup-card" onclick="window.location='deck-builder-mockup.html'">
                <div class="mockup-icon">🎴</div>
                <div class="mockup-title">Deck Builder (Original)</div>
                <div class="mockup-desc">
                    Pre-run deck building interface. Select 20-25 cards for your run.
                    Filter by type, manage copies, build your strategy.
                </div>
                <a href="deck-builder-mockup.html" class="btn">EXPLORE ▶</a>
            </div>

            <div class="mockup-card" onclick="window.location='deck-builder-with-spells.html'">
                <div class="mockup-icon">⚡</div>
                <div class="mockup-title">Deck Builder (With Spells)</div>
                <div class="mockup-desc">
                    Updated deck builder showing permanent upgrades vs spell cards.
                    Balance your deck between consistency and flexibility.
                </div>
                <a href="deck-builder-with-spells.html" class="btn">EXPLORE ▶</a>
            </div>

            <div class="mockup-card" onclick="window.location='levelup-card-selection.html'">
                <div class="mockup-icon">✨</div>
                <div class="mockup-title">Level Up (Original)</div>
                <div class="mockup-desc">
                    In-game level up screen. Choose 1 of 3 cards from your deck.
                    Press 1/2/3 or click to select.
                </div>
                <a href="levelup-card-selection.html" class="btn">EXPLORE ▶</a>
            </div>

            <div class="mockup-card" onclick="window.location='levelup-with-spells.html'">
                <div class="mockup-icon">⭐</div>
                <div class="mockup-title">Level Up (With Spells)</div>
                <div class="mockup-desc">
                    Two-phase level up: Draw a card, then choose your power.
                    See how spells with ★★★ create tough decisions!
                </div>
                <a href="levelup-with-spells.html" class="btn">EXPLORE ▶</a>
            </div>

            <div class="mockup-card" onclick="window.location='hand-management-hud.html'">
                <div class="mockup-icon">🎮</div>
                <div class="mockup-title">In-Game HUD</div>
                <div class="mockup-desc">
                    Complete HUD with hand management and mana system.
                    Click cards to cast spells, watch mana regenerate!
                </div>
                <a href="hand-management-hud.html" class="btn">EXPLORE ▶</a>
            </div>

            <div class="mockup-card" onclick="window.location='gameplay-flow-map.html'">
                <div class="mockup-icon">🗺️</div>
                <div class="mockup-title">Gameplay Flow</div>
                <div class="mockup-desc">
                    Interactive flowchart of the entire game loop.
                    Click nodes for detailed information on each phase.
                </div>
                <a href="gameplay-flow-map.html" class="btn">EXPLORE ▶</a>
            </div>
        </div>

        <div class="footer">
            <p>Made with Claude | Subsisters © 2025</p>
            <p style="margin-top: 10px;">
                <a href="https://github.com/yourusername/subsisters-mockups" style="color: #00ffff;">View on GitHub</a>
            </p>
        </div>
    </div>
</body>
</html>
```

### Pros:
✅ Free forever  
✅ Professional URL  
✅ Easy to update (just push changes)  
✅ No hosting maintenance  
✅ Good for portfolios  

### Cons:
❌ Public (anyone can see)  
❌ Requires GitHub account  
❌ URL has "github.io" in it  

---

## 🚀 Method 2: Netlify Drop (Fastest!)

**Best for:** Quick shares, social media posts, testing  
**Cost:** FREE  
**Difficulty:** Easiest (2 minutes)  
**Result:** https://random-name-12345.netlify.app/

### Step-by-Step:

1. Go to https://app.netlify.com/drop
2. Drag your folder containing HTML files
3. Wait 10 seconds
4. Get instant URL!

### Create the folder first:
```
subsisters-mockups/
├── index.html (use template above)
├── deck-builder-mockup.html
├── levelup-card-selection.html
├── gameplay-flow-map.html
├── hand-management-hud.html
├── levelup-with-spells.html
└── deck-builder-with-spells.html
```

### Pros:
✅ Insanely fast (2 minutes)  
✅ No account needed  
✅ Clean URL  
✅ Custom domain possible  

### Cons:
❌ Random URL (can upgrade to custom)  
❌ Harder to update (must re-deploy)  
❌ No version control  

---

## 🚀 Method 3: Vercel (Professional)

**Best for:** Professional presentations, potential investors  
**Cost:** FREE  
**Difficulty:** Easy (5 minutes)  
**Result:** https://subsisters-mockups.vercel.app/

### Step-by-Step:

1. Go to vercel.com
2. Sign up with GitHub
3. Import your repository
4. Deploy!
5. Get custom subdomain

### Pros:
✅ Professional appearance  
✅ Custom subdomain  
✅ Auto-deploys on GitHub push  
✅ Fast global CDN  
✅ Analytics available  

### Cons:
❌ Requires GitHub account  
❌ Slightly more setup  

---

## 🎮 Method 4: itch.io (For Gamers)

**Best for:** Getting feedback from potential players, building community  
**Cost:** FREE  
**Difficulty:** Medium (15 minutes)  
**Result:** https://yourusername.itch.io/subsisters-mockups

### Step-by-Step:

1. Create itch.io account
2. Create new project: "Subsisters Mockups"
3. Upload as HTML5 game
4. Zip your files:
   ```
   zip -r mockups.zip *.html
   ```
5. Upload zip
6. Set as "This file will be played in the browser"
7. Publish!

### Pros:
✅ Gaming audience  
✅ Built-in community  
✅ Embedded comments  
✅ Can collect emails  
✅ Devlog support  

### Cons:
❌ Gamer-focused (not for investors)  
❌ Embed sizing can be tricky  
❌ Less "professional" feel  

---

## 🔒 Method 5: Password-Protected (Private)

**Best for:** Investors, publishers, private testing  
**Cost:** $5-10/month  
**Difficulty:** Medium  

### Options:

**A) Netlify with Password Protection:**
1. Deploy to Netlify (see Method 2)
2. Add password protection (requires paid plan $19/mo)

**B) Cloudflare Pages + Access:**
1. Deploy to Cloudflare Pages (free)
2. Add Cloudflare Access (free for up to 50 users)
3. Require email authentication

**C) Simple Auth Script:**
Add this to the top of each HTML file:

```html
<script>
(function() {
    const password = "subsisters2025"; // Change this!
    const entered = prompt("Enter password to view mockup:");
    if (entered !== password) {
        document.body.innerHTML = "<h1>Access Denied</h1>";
    }
})();
</script>
```

⚠️ **Note:** This is NOT secure, just obscurity. Fine for casual protection.

---

## 📱 Method 6: Share as ZIP

**Best for:** Email, Discord, small groups  
**Cost:** FREE  
**Difficulty:** Easiest  

### Step-by-Step:

1. Create a folder with all HTML files + index.html
2. Zip it:
   ```
   Mac/Linux: zip -r subsisters-mockups.zip mockups/
   Windows: Right-click folder → "Compress"
   ```
3. Share via:
   - Email attachment
   - Google Drive / Dropbox
   - Discord / Slack
   - WeTransfer (for large files)

### Include README:

```markdown
# Subsisters Interactive Mockups

## How to View:
1. Unzip this folder
2. Open `index.html` in your browser
3. Click on any mockup to explore

## Mockups Included:
- Deck Builder (original and with spells)
- Level Up screens
- In-game HUD with hand management
- Complete gameplay flow map

## Feedback:
Please share your thoughts at [your email]
```

### Pros:
✅ Works offline  
✅ No hosting needed  
✅ Easy for non-tech people  
✅ Fast to share  

### Cons:
❌ Manual distribution  
❌ Hard to update  
❌ Requires download  
❌ File size (though these are small)  

---

## 🎬 Method 7: Record Video/GIF

**Best for:** Social media, quick previews, trailers  
**Tools:** OBS Studio (free), ScreenToGif (free)  

### Step-by-Step:

1. **Record the mockup:**
   - Open mockup in browser
   - Use OBS Studio or ScreenToGif
   - Record yourself interacting with it
   - Keep it 30-60 seconds

2. **Add text overlays:**
   ```
   "Pre-run deck building 🎴"
   "Choose 20-25 cards"
   "Mix permanent upgrades & spells ⚡"
   ```

3. **Export and share:**
   - Twitter: MP4 or GIF
   - Instagram: MP4 (Stories or Reels)
   - Reddit: Upload directly
   - YouTube: Longer format

### Example Script:

```
[0-5s]   "Subsisters: Deck Building"
[5-15s]  Show deck builder, filtering cards
[15-25s] Show level up with spell choices
[25-35s] Show hand management in action
[35-40s] "Slay the Spire meets Vampire Survivors"
[40-45s] "Wishlist on Steam: [link]"
```

### Pros:
✅ Great for social media  
✅ No need for hosting  
✅ Shows features quickly  
✅ Shareable everywhere  

### Cons:
❌ Not interactive  
❌ Time to create  
❌ Can't get deep feedback  

---

## 🎯 Best Practices for Getting Feedback

### 1. **Include Context**

Always explain what they're looking at:

```markdown
Hi! I'm building a bullet heaven roguelike called Subsisters.

These mockups show the unique deck building + hand management system.

**What I need feedback on:**
- Does the deck builder feel intuitive?
- Is the level-up flow clear?
- Would you play a game with these mechanics?
- Any confusing elements?

**How to test:**
1. Start with the Deck Builder
2. Try the Level Up screen
3. Check out the In-Game HUD

Thanks! 🙏
```

### 2. **Ask Specific Questions**

Bad: "What do you think?"

Good:
- "Is the mana bar visible enough?"
- "Does the spell ★ rating make sense?"
- "Would you choose the spell or the permanent upgrade?"
- "Is the hand size (7 cards) too many or too few?"

### 3. **Use Google Forms for Structured Feedback**

Create a form with:
```
1. Which mockup did you try? (checkboxes)
2. Rate the deck builder UI (1-5 stars)
3. Did you understand the spell system? (Yes/No)
4. What was confusing? (text)
5. What was exciting? (text)
6. Would you play this game? (Yes/Maybe/No)
7. Email (optional, for follow-up)
```

Link the form in your index.html!

### 4. **Track Analytics**

If using Netlify/Vercel, add simple analytics:

```html
<!-- Simple page view counter -->
<script async src="https://cdn.splitbee.io/sb.js"></script>
```

Or use Google Analytics (free).

This tells you:
- Which mockups are viewed most
- How long people stay
- Where visitors are from

---

## 📊 Recommendation Matrix

| Your Goal | Best Method | Backup Method |
|-----------|-------------|---------------|
| Quick feedback from friends | Netlify Drop | ZIP file |
| Show investors/publishers | Vercel + custom domain | GitHub Pages |
| Build gaming community | itch.io | GitHub Pages |
| Social media buzz | Video/GIF + GitHub Pages | Netlify Drop |
| Private testing | Cloudflare + Access | Password script |
| Portfolio piece | GitHub Pages | Vercel |

---

## 🚀 My Recommendation

**Do this (30 minutes total):**

1. **GitHub Pages for main link** (15 min)
   - Professional, permanent, free
   - Good for sharing everywhere
   - Example: https://yourusername.github.io/subsisters-mockups/

2. **Record 60-second video** (10 min)
   - Show deck building + spell casting
   - Post on Twitter/Reddit
   - Link to GitHub Pages for "try it yourself!"

3. **Create feedback form** (5 min)
   - Google Forms with 5-7 questions
   - Link in index.html
   - Link in social media posts

### Sample Tweet:

```
Working on a bullet heaven roguelike that mixes 
Slay the Spire deck building with Vampire Survivors action 🎮⚡

Added a spell card system with real-time hand management!

Try the interactive mockups:
[GitHub Pages link]

What do you think? 

#gamedev #indiedev #roguelike
[GIF showing deck builder]
```

---

## 🎬 Quick Start Guide

**Right now (10 minutes):**

1. Create `index.html` using template above
2. Upload everything to GitHub
3. Enable GitHub Pages
4. Share the link!

**This weekend (1 hour):**

1. Record video showing mockups
2. Post on social media with link
3. Create feedback form
4. Ask 5-10 friends to test

**Next week (analyze):**

1. Review feedback
2. Update mockups based on input
3. Push changes to GitHub (auto-updates!)
4. Repeat

---

## 💡 Pro Tips

1. **Use short links:** bit.ly or tinyurl.com for ugly URLs
2. **Mobile test:** 30% of viewers will be on mobile
3. **Add loading text:** Some effects take a moment
4. **Include controls:** "Click cards" "Press 1/2/3" etc.
5. **Fix typos:** Run through spell check
6. **Test in browsers:** Chrome, Firefox, Safari
7. **Add meta tags:** For better social media previews

### Meta Tags for index.html:

```html
<head>
    <!-- ... existing head content ... -->
    
    <!-- Open Graph / Social Media -->
    <meta property="og:type" content="website">
    <meta property="og:title" content="Subsisters - Interactive Mockups">
    <meta property="og:description" content="Bullet heaven roguelike with deck building and hand management. Try the interactive UI mockups!">
    <meta property="og:image" content="https://yourusername.github.io/subsisters-mockups/preview.png">
    
    <!-- Twitter -->
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Subsisters - Interactive Mockups">
    <meta name="twitter:description" content="Bullet heaven roguelike with deck building and hand management">
    <meta name="twitter:image" content="https://yourusername.github.io/subsisters-mockups/preview.png">
</head>
```

(You'll need to create a preview.png image)

---

## ✅ Checklist Before Sharing

- [ ] All mockups work in Chrome
- [ ] All mockups work in Firefox  
- [ ] Mobile-responsive (or note "desktop only")
- [ ] Typos fixed
- [ ] index.html created
- [ ] Context/description included
- [ ] Contact info or feedback method provided
- [ ] Preview image created (optional)
- [ ] Tested the final URL yourself
- [ ] Prepared 2-3 specific questions for feedback

---

**You're ready to share! Good luck! 🚀**
