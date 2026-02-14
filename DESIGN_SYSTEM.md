# MoneyPath Blog Design System

## 🎨 Color Palette

### Primary Colors
```css
--gradient-start: #667eea   /* Light purple */
--gradient-mid: #7c3aed     /* Medium purple */
--gradient-end: #764ba2     /* Deep purple */
--gradient-accent: #f093fb  /* Pink accent */
```

### Text Colors
```css
--text: #1a202c           /* Primary text */
--text-light: #4a5568     /* Secondary text */
--text-lighter: #718096   /* Tertiary text */
```

### Background Colors
```css
--bg: #ffffff            /* Page background */
--bg-alt: #f7fafc        /* Alternate background */
--bg-card: #ffffff       /* Card background */
```

### Accent Colors
```css
--accent-green: #10b981   /* Success/positive */
--accent-yellow: #fbbf24  /* Warning/attention */
--accent-blue: #3b82f6    /* Info/neutral */
--accent-red: #ef4444     /* Error/negative */
```

## 📏 Typography

### Font Family
```css
font-family: -apple-system, BlinkMacSystemFont, 'Inter', 'Segoe UI', Roboto, sans-serif;
```

### Font Sizes
- **Hero H1**: 3.5rem (desktop), 2.5rem (mobile)
- **Section H2**: 2.5rem (desktop), 2rem (mobile)
- **Article H1**: 3rem (desktop), 2rem (mobile)
- **Article H2**: 2rem
- **Article H3**: 1.5rem
- **Body**: 1.15rem (articles), 1.05rem (cards)

### Line Heights
- **Headings**: 1.1-1.3
- **Body**: 1.7-1.8

## 🎭 Components

### Navigation Bar
```html
<nav class="nav">
    <div class="nav-container">
        <a href="index.html" class="nav-logo">💰 MoneyPath</a>
        <div class="nav-links">
            <a href="index.html" class="nav-link">Blog</a>
            <a href="calculator.html" class="nav-link">Calculator</a>
            <a href="https://moneypathapp.com" class="nav-cta">Try MoneyPath Free</a>
        </div>
    </div>
</nav>
```

### Hero Section
```html
<div class="hero">
    <div class="hero-content">
        <h1><span class="emoji">💰</span> Title</h1>
        <p>Description text</p>
        <a href="#" class="hero-cta">Call to Action →</a>
    </div>
</div>
```

### Article Card
```html
<a href="article.html" class="article-card">
    <span class="article-tag">⭐ Featured</span>
    <h3>Article Title</h3>
    <p>Article description</p>
</a>
```

### CTA Box
```html
<div class="cta-box">
    <h2>Call to Action Title</h2>
    <p>Description text</p>
    <a href="#" class="cta-button">Button Text →</a>
</div>
```

### Footer
```html
<footer class="footer">
    <div class="footer-content">
        <div class="footer-section">
            <h3>Section Title</h3>
            <ul>
                <li><a href="#">Link</a></li>
            </ul>
        </div>
    </div>
    <div class="footer-bottom">
        <p>Copyright text</p>
    </div>
</footer>
```

## 📐 Spacing System

### Container
```css
max-width: 1200px
padding: 4rem 1.5rem (desktop)
padding: 3rem 1rem (mobile)
```

### Cards
```css
padding: 2rem (desktop)
padding: 1.5rem (mobile)
gap: 2rem (desktop grid)
gap: 1.5rem (mobile grid)
```

## 🎬 Animations

### Hover Transitions
```css
transition: all 0.3s ease;         /* General */
transition: transform 0.3s ease;   /* Movement */
transition: box-shadow 0.3s ease;  /* Shadows */
```

### Keyframe Animations
- **fadeInUp**: Fade in with upward motion (0.6s-0.8s)
- **slideDown**: Slide down from top (0.5s)
- **slideUp**: Slide up from bottom (0.5s)
- **bounce**: Gentle bounce effect (2s infinite)
- **moveBackground**: Moving background pattern (20s infinite)

## 🔧 Utilities

### Text Gradient
```css
.text-gradient {
    background: linear-gradient(135deg, var(--gradient-start), var(--gradient-end));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
}
```

### Fade In
```css
.fade-in {
    animation: fadeInUp 0.6s ease-out;
}
```

## 📱 Responsive Breakpoints

### Mobile
```css
@media (max-width: 768px) {
    /* Tablet and below */
}

@media (max-width: 480px) {
    /* Small mobile */
}
```

## 🎨 Shadows

```css
--shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.05);
--shadow-md: 0 4px 16px rgba(0, 0, 0, 0.08);
--shadow-lg: 0 10px 30px rgba(0, 0, 0, 0.12);
--shadow-xl: 0 20px 50px rgba(0, 0, 0, 0.15);
```

## 🔘 Border Radius

```css
--radius-sm: 0.5rem;   /* 8px */
--radius-md: 1rem;     /* 16px */
--radius-lg: 1.5rem;   /* 24px */
--radius-xl: 2rem;     /* 32px */
```

## 🎯 Best Practices

### Adding New Pages
1. Link to `styles.css` in the `<head>`
2. Include navigation bar after `<body>`
3. Use semantic HTML5 tags
4. Add emojis to section headers
5. Include footer before closing `</body>`
6. Test on mobile (resize browser to 375px)

### Creating New Sections
1. Use consistent spacing (margin/padding)
2. Apply appropriate shadows to cards
3. Use CSS variables for colors
4. Add hover effects for interactive elements
5. Include emojis for visual interest
6. Test animations are smooth

### Maintaining Consistency
- Always use the defined color variables
- Stick to the spacing system
- Use the standard animation timings
- Follow the typography scale
- Apply consistent border radius

## 📚 Component Examples

### Tag Variations
```html
<span class="article-tag">⭐ Featured</span>
<span class="article-tag">🔥 Most Popular</span>
<span class="article-tag">💡 Strategy</span>
<span class="article-tag">🌱 Beginner</span>
<span class="article-tag">📊 Method</span>
<span class="article-tag">📱 Apps</span>
<span class="article-tag">⚖️ Reviews</span>
```

### Emoji Headers
```html
<h2>💸 The Monthly Budget Illusion</h2>
<h2>🧠 The Psychology of Financial Blindness</h2>
<h2>🎯 The Real Reason You're Always Broke</h2>
<h2>💡 The One Number That Changes Everything</h2>
```

## 🚀 Performance Tips

1. **CSS only**: No JavaScript for animations
2. **Single stylesheet**: One external CSS file
3. **Optimized selectors**: Use classes over IDs
4. **Hardware acceleration**: Use `transform` over `top/left`
5. **Lazy loading**: Add loading="lazy" to images
6. **Minimal HTTP requests**: Inline small images as data URLs

---

**Design System Version**: 1.0  
**Last Updated**: February 13, 2026  
**Maintained by**: MoneyPath Team
