# GREFINS Landing Page

A premium, minimal, one-page landing website for GREFINS — an AI-powered platform that helps SMEs with CBAM compliance and connects them to green finance. Inspired by the obys.agency aesthetic with large typography, minimal sections, smooth animations, and generous whitespace.

## 🎯 Project Overview

**GREFINS** is an AI-powered bridge for SMEs to achieve CBAM compliance and access green finance through direct bank integrations. This landing page showcases the platform's capabilities with a sophisticated, finance-grade design.

## ✨ Features

### Design System
- **Minimalist Color Palette**: Only 3 colors (#0D0D0D, #FFFFFF, #39FF14)
- **Typography**: Inter font family with large, bold headings and clean body text
- **Layout**: Obys-style numbered sections with generous whitespace
- **Animations**: Smooth fade-in and slide-up effects with reduced-motion support

### Sections
1. **Hero** - Compelling headline with primary CTA
2. **What We Offer** - 4-card feature grid highlighting key benefits
3. **How It Works** - 4-step process flow
4. **About** - Company mission, vision, and team information
5. **Why Grefins** - Value proposition with emoji icons
6. **Contact** - Dual CTAs and contact form

### Technical Features
- **Responsive Design**: Mobile-first approach with breakpoints
- **Accessibility**: WCAG AA compliance, keyboard navigation, screen reader support
- **Performance**: Optimized CSS/JS, GPU acceleration, lazy loading
- **SEO**: Complete meta tags, Open Graph, Twitter Cards
- **Interactive**: Smooth scrolling, active nav highlighting, form validation

## 🚀 Getting Started

### Prerequisites
- Modern web browser
- Local web server (Python, Node.js, or any static file server)

### Installation Options

#### Option 1: Quick Launch (Windows)
1. Double-click on `open-grefins-website.bat` to launch the website launcher
2. Choose your preferred option:
   - Open in default browser
   - Start local server (requires Python)
   - Open simplified version

#### Option 2: HTML Launcher
1. Double-click on `website-launcher.html`
2. Click "Open Main Website" to launch

#### Option 3: Manual Method
1. Navigate to the project directory
2. Start a local server:

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js (if you have http-server installed)
npx http-server

# Using PHP
php -S localhost:8000
```

3. Open `http://localhost:8000` in your browser

#### Option 4: Direct File Opening
1. Right-click on `index.html`
2. Select "Open with" and choose your preferred browser

**Note**: For full functionality (especially the contact form), it's recommended to use the local server method.

## 📁 Project Structure

```
grefins-website/
├── index.html          # Main HTML file with semantic structure
├── styles.css          # Complete CSS with responsive design
├── script.js           # Interactive JavaScript features
└── README.md           # Project documentation
```

## 🎨 Design Guidelines

### Color System
- **Background**: `#0D0D0D` (primary), `#111111` (fallback)
- **Text**: `#FFFFFF` (primary), `#B3B3B3` (secondary)
- **Accent**: `#39FF14` (neon green for CTAs and highlights)

### Typography Hierarchy
- **H1**: 64-80px desktop, 32-48px mobile (Hero titles)
- **H2**: 32-56px desktop, 24-36px mobile (Section titles)
- **H3**: 20-28px (Card titles, subsections)
- **Body**: 16-18px (Regular content)

### Spacing System
- **Section Padding**: 128px vertical (desktop), 80px (mobile)
- **Container Max-Width**: 1200px
- **Grid Gaps**: 48px (desktop), 32px (mobile)

## 🔧 Customization

### Updating Content
- Edit text content directly in `index.html`
- Maintain exact copy as specified in requirements
- Keep semantic HTML structure intact

### Styling Changes
- All styles are in `styles.css`
- Use CSS custom properties (variables) for consistent theming
- Maintain the 3-color restriction

### Adding Features
- Extend `script.js` for additional interactivity
- Follow accessibility best practices
- Test across devices and browsers

## 📱 Browser Support

- **Modern Browsers**: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- **Features**: CSS Grid, Flexbox, Custom Properties, Intersection Observer
- **Fallbacks**: Graceful degradation for older browsers

## ♿ Accessibility Features

- **Semantic HTML**: Proper landmarks and heading hierarchy
- **Keyboard Navigation**: Full keyboard accessibility
- **Screen Readers**: ARIA labels and descriptions
- **Focus Management**: Visible focus indicators
- **Reduced Motion**: Respects user motion preferences
- **Contrast**: WCAG AA compliant color ratios

## 🔍 SEO Optimization

- **Title Tags**: Descriptive and keyword-rich
- **Meta Descriptions**: Compelling and under 160 characters
- **Open Graph**: Social media sharing optimization
- **Twitter Cards**: Enhanced Twitter sharing
- **Structured Data**: Schema markup ready
- **Canonical URLs**: Proper URL structure

## 📈 Performance

- **Optimized Loading**: Critical CSS inline, non-critical deferred
- **Image Optimization**: SVG icons, minimal graphics
- **JavaScript**: Vanilla JS, no external dependencies
- **Animations**: GPU-accelerated transforms
- **Caching**: Static assets ready for CDN

## 🧪 Testing Checklist

- [ ] **Responsive Design**: Test on mobile, tablet, desktop
- [ ] **Cross-Browser**: Verify in Chrome, Firefox, Safari, Edge
- [ ] **Accessibility**: Screen reader testing, keyboard navigation
- [ ] **Performance**: Check loading speed, animation smoothness
- [ ] **Forms**: Test contact form validation and submission
- [ ] **Navigation**: Verify smooth scrolling and active states

## 🔄 Future Enhancements

### Phase 2 Additions
- **Analytics Integration**: Google Analytics 4 setup
- **Contact Form Backend**: API integration for form submissions
- **Content Management**: Headless CMS integration
- **Advanced Animations**: Scroll-triggered animations
- **Multi-language**: Internationalization support

### Technical Improvements
- **Build Process**: Webpack/Vite setup for optimization
- **Testing**: Unit tests for JavaScript functionality
- **CI/CD**: Automated deployment pipeline
- **Performance Monitoring**: Core Web Vitals tracking

## 🤝 Contributing

1. Follow the established design system
2. Maintain accessibility standards
3. Test across multiple devices/browsers
4. Document any changes in this README

## 📄 License

This project is proprietary to GREFINS. All rights reserved.

## 📞 Support

For technical issues or questions about this landing page, please contact the development team.

---

**Built with ❤️ for GREFINS - Empowering SMEs to Success**