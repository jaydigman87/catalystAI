# CatalystAI — AI Toolkit v2

A world-class slide deck hosted on GitHub Pages. Built with a dark aesthetic, amber accents, scroll animations, and keyboard navigation.

---

## 🚀 Setting Up GitHub Pages

Follow these steps once — your site auto-deploys on every push to `main`.

### Step 1 — Push to GitHub

If you haven't created a GitHub repo yet:

```bash
# Create the repo via GitHub CLI (or do it at github.com/new)
gh repo create catalystAI --public --source=. --remote=origin --push
```

If the repo already exists, just push:

```bash
git add .
git commit -m "Add GitHub Pages site"
git push origin main
```

### Step 2 — Enable GitHub Pages

1. Go to your repo on **github.com**
2. Click **Settings** → **Pages** (left sidebar)
3. Under **Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: `main` · Folder: `/ (root)`
4. Click **Save**

### Step 3 — Wait ~60 seconds

GitHub will build and deploy your site. You'll see a banner:

> ✅ Your site is live at `https://<your-username>.github.io/catalystAI/`

### Step 4 — (Optional) Custom Domain

In **Settings → Pages → Custom domain**, enter your domain (e.g. `slides.catalystai.com`) and add a CNAME DNS record pointing to `<your-username>.github.io`.

---

## 📁 Project Structure

```
catalystAI/
├── index.html                    # Main site — single-page scroll viewer
├── ai_toolkit_v2.pptx (1).svg   # Slide 1
├── ai_toolkit_v2.pptx (2).svg   # Slide 2
├── ai_toolkit_v2.pptx (3).svg   # Slide 3
└── README.md
```

## ✨ Site Features

| Feature | Details |
|---|---|
| Scroll animations | Slides fade + rise in as you scroll |
| 3D hover effect | Subtle parallax tilt on each slide card |
| Dot navigation | Fixed right-side dots jump to any slide |
| Keyboard nav | ← → ↑ ↓ arrow keys to move between slides |
| Progress bar | Amber gradient bar tracks scroll depth |
| Ambient glows | Decorative background orbs matching slide palette |
| Responsive | Adapts cleanly to mobile screens |

---

## 🔄 Updating Slides

Re-export your PowerPoint as SVG (File → Save As → SVG, one file per slide), replace the `.svg` files in the repo, then:

```bash
git add "ai_toolkit_v2.pptx (1).svg" "ai_toolkit_v2.pptx (2).svg" "ai_toolkit_v2.pptx (3).svg"
git commit -m "Update slides"
git push
```

GitHub Pages redeploys automatically within ~60 seconds.
