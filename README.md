# Antonii Sarychev - AI/LLM Product Engineer Portfolio

A professional, visually striking single-page portfolio website built with Tailwind CSS.

## Features

- 🎨 High-end dark theme with neon/cyber-AI accents (#00f3ff, #bc13fe, #0affc2)
- ✨ Beautiful UI elements: neon glows, floating orbs, skill shimmer effects
- 📱 Fully responsive (mobile-first) with functional mobile menu
- 🎯 Smooth scroll and reveal animations on scroll (Intersection Observer)
- 🔍 SEO-friendly with proper meta tags and Open Graph
- ⚡ 100% static, zero configuration required

## Quick Deployment to GitHub Pages (30 seconds)

### Option 1: Using GitHub Web Interface (Fastest)

1. **Create a new repository** on GitHub (or use existing one)
2. **Upload `index.html`** to the repository:
   - Click "Add file" → "Upload files"
   - Drag and drop `index.html`
   - Click "Commit changes"
3. **Enable GitHub Pages**:
   - Go to repository Settings → Pages
   - Under "Source", select `main` branch and `/ (root)` folder
   - Click "Save"
4. **Done!** Your site will be live at `https://yourusername.github.io/repo-name`

### Option 2: Using Git Command Line

```bash
# Clone your repository
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME

# Copy index.html to the repository
cp /path/to/index.html .

# Commit and push
git add index.html
git commit -m "Add portfolio website"
git push origin main

# Enable GitHub Pages in repository settings
# Settings → Pages → Source: main branch → Save
```

### Option 3: One-Command Deployment (if repo exists)

```bash
# Add file directly via git
echo '# Deploying portfolio...'
git add index.html && git commit -m "Deploy portfolio" && git push origin main
```

Then enable GitHub Pages in Settings → Pages.

## Customization

### Update CV Link

The CV download button links to:
```
https://github.com/Kirillpix/personal-portfolio/raw/anton-sarychev-ai-portfolio-website-e9e78/%20Сарычев_Антоний_Евгеньевич_AI_рroduct_engineer.pdf
```

To change it, edit the `href` attribute in both "Download CV" buttons in `index.html`.

### Update Social Links

Edit the contact section in `index.html`:
- X (Twitter): `https://x.com/apartmanchik`
- GitHub: `https://github.com/Apartman36`

## File Structure

```
├── index.html          # Complete portfolio (HTML, CSS, JS in one file)
└── README.md           # This file
```

## Technologies Used

- **Tailwind CSS** (via CDN) - Utility-first CSS framework
- **HTML5** - Semantic markup
- **Vanilla JavaScript** - No frameworks, pure JS for animations
- **Intersection Observer API** - Scroll reveal animations
- **CSS Custom Animations** - Floating orbs, shimmer effects, glows

## Browser Support

Works on all modern browsers:
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

© 2026 Antonii Sarychev. All rights reserved.

---

**Live Demo**: [Your GitHub Pages URL will appear here after deployment]
