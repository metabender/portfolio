# Syrqrim Portfolio Website

A minimalistic, ultra-clean, space-themed UI/UX designer portfolio website featuring cosmic aesthetics, neon accents, and smooth animations.

## 🌟 Features

- **Space-themed Design**: Cosmic particle effects with deep navy/black background
- **Neon Accents**: Pink and blue neon highlights throughout
- **Smooth Animations**: Fade-in effects, parallax scrolling, and hover interactions
- **Fully Responsive**: Optimized for desktop, tablet, and mobile devices
- **Modern Stack**: Pure HTML, CSS, and vanilla JavaScript
- **Professional Sections**: Hero, About, Services, Portfolio, Contact, and Footer

## 📁 File Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # Complete styling with animations
├── script.js           # Interactive features and particle effects
├── README.md           # This file
├── banner.jpg          # Hero banner image (ADD YOUR OWN)
├── project1.jpg        # Portfolio UI #1 (ADD YOUR OWN)
├── project2.jpg        # Portfolio UI #2 (ADD YOUR OWN)
├── project3.jpg        # Portfolio UI #3 (ADD YOUR OWN)
└── project4.jpg        # Portfolio UI #4 (ADD YOUR OWN)
```

## 🎨 Adding Your Images

### **REQUIRED: Add Your Hero Banner**

Replace the placeholder with your actual banner image:

1. Save your banner image as `banner.jpg` in the root directory
2. Recommended size: **1920x800px** (or similar wide aspect ratio)
3. The banner will display at 40% opacity with a gradient overlay

### **REQUIRED: Add Your 4 UI Designs**

Add your portfolio pieces:

1. **project1.jpg** - Your first UI design showcase
2. **project2.jpg** - Your second UI design showcase
3. **project3.jpg** - Your third UI design showcase
4. **project4.jpg** - Your fourth UI design showcase

**Recommended specifications:**
- **Size**: 1200x750px (16:10 aspect ratio)
- **Format**: JPG or PNG
- **Quality**: High resolution for crisp display

### Updating Project Information

To customize the project titles and tags, edit the HTML in `index.html`:

```html
<!-- Example for Project 1 -->
<div class="portfolio-item" data-project="1">
    <div class="portfolio-image">
        <img src="project1.jpg" alt="UI Design Project 1" class="project-img">
        <div class="portfolio-overlay">
            <div class="portfolio-info">
                <h3 class="project-title">Your UI Design #1</h3>
                <p class="project-category">UI/UX Design</p>
                <div class="project-tags">
                    <span class="tag">Roblox</span>
                    <span class="tag">Interface</span>
                </div>
            </div>
        </div>
    </div>
</div>
```

Simply update:
- `project-title`: Change "Your UI Design #1" to your project name
- `project-category`: Update the category
- `tag` spans: Modify or add tags that describe your project

## 🚀 Quick Start

1. **Add your images** (banner.jpg + project1-4.jpg)
2. **Open `index.html`** in a web browser
3. **Deploy** to your preferred hosting service

## 🌐 Deployment Options

### GitHub Pages
```bash
git add .
git commit -m "Add Syrqrim portfolio website"
git push origin main
```
Then enable GitHub Pages in repository settings.

### Netlify
1. Drag and drop the entire folder to [Netlify Drop](https://app.netlify.com/drop)
2. Your site will be live instantly

### Vercel
```bash
vercel deploy
```

## ✏️ Customization

### Colors
Edit the CSS variables in `styles.css`:

```css
:root {
    --neon-pink: #ff0080;        /* Primary neon color */
    --accent-blue: #00d4ff;      /* Secondary accent */
    --bg-primary: #0a0a0f;       /* Main background */
    --text-primary: #ffffff;     /* Main text color */
}
```

### Contact Information
Update your contact details in `index.html`:

```html
<div class="contact-card">
    <h3>Discord</h3>
    <a href="#" class="contact-link">syrqrim</a>
</div>

<div class="contact-card">
    <h3>Email</h3>
    <a href="mailto:your@email.com" class="contact-link">your@email.com</a>
</div>

<div class="contact-card">
    <h3>X (Twitter)</h3>
    <a href="https://x.com/yourusername" class="contact-link">@yourusername</a>
</div>
```

### Services & Pricing
Edit the pricing cards in the Services section of `index.html` to match your actual rates.

### About Me
Update the bio text in the About section to reflect your personal experience and style.

## 🎯 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📱 Mobile Responsiveness

The site is fully responsive with breakpoints at:
- Desktop: 1200px+
- Tablet: 768px - 1199px
- Mobile: < 768px
- Small mobile: < 480px

## 🔧 Technical Details

### Dependencies
- **Particles.js**: For cosmic particle effects (loaded via CDN)
- **Google Fonts**: Inter & Orbitron typefaces

### Performance
- Optimized CSS with minimal animations
- Lazy-loaded sections with Intersection Observer
- Smooth scrolling without jQuery
- Lightweight particle configuration

## 🎨 Design Philosophy

This portfolio embodies:
- **Minimalism**: Clean layouts with ample white space
- **Futuristic**: Space theme with neon accents
- **Professional**: Sharp typography and premium feel
- **User-friendly**: Intuitive navigation and smooth interactions

## 📞 Support

For questions or customization help, contact:
- **Discord**: syrqrim
- **Email**: syrqrim.designs@example.com
- **Twitter**: [@syrqrim](https://x.com/syrqrim)

## 📄 License

This portfolio template is created for Syrqrim's personal use.

---

**© 2025 Syrqrim — Designed in the Cosmos** ✨
