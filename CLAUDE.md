# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static website for Ector Road Solutions, an AI consulting company focused on helping SMBs and teams leverage artificial intelligence. The site is built with vanilla HTML, CSS, and JavaScript without any build tools or frameworks.

## Architecture

- **Static Site**: Pure HTML/CSS/JS with no build process or dependencies
- **Multi-page Structure**: Each page (home, about, services, contact) is a separate HTML file
- **Shared Resources**: All pages use the same CSS (`styles.css`) and JavaScript (`script.js`)
- **Responsive Design**: Mobile-first approach with CSS Grid and Flexbox

### File Structure
```
/
├── index.html          # Homepage with hero section and animated cards
├── about.html          # About page with company information  
├── services.html       # Services page detailing AI offerings
├── contact.html        # Contact page with form
├── styles.css          # All styling including animations and responsive design
├── script.js           # Interactive functionality (nav, forms, animations)
└── assets/             # Images and logos
    ├── ers-red copy.png
    └── 2025-Default-headshot copy.jpeg
```

## Repository

**GitHub**: https://github.com/dsanchezNYC/ector-road-solutions-website/tree/main

## Development Workflow

Since this is a static site with no build tools:

1. **Development**: Edit HTML/CSS/JS files directly
2. **Testing**: Open HTML files in browser or use a local server
3. **Version Control**: Use git for tracking changes
4. **Deployment**: Push to main branch (likely auto-deploys to hosting service)

### Common Git Commands
```bash
# Check status and stage changes
git status
git add .
git commit -m "Description of changes"

# Push to GitHub
git push origin main

# Pull latest changes
git pull origin main
```

### Local Development
```bash
# Serve locally (if needed)
python -m http.server 8000
# or
npx serve .
```

## Key Features & Components

- **Navigation**: Fixed header with mobile hamburger menu
- **Hero Section**: Animated floating cards with progress bars and tags
- **Contact Form**: Client-side validation with form handling in `script.js`
- **Animations**: CSS keyframes for floating elements and intersection observer for scroll animations
- **Brand Colors**: Primary red (#F03723) used throughout design

## Styling Conventions

- **CSS Custom Properties**: Uses CSS variables for consistent theming
- **BEM-like Naming**: Class names follow component-based patterns
- **Mobile-First**: Responsive breakpoints at 768px and 480px
- **Typography**: System fonts (Segoe UI, etc.) for cross-platform consistency

## JavaScript Functionality

The `script.js` file handles:
- Mobile navigation toggle
- Contact form validation and submission
- Smooth scrolling for anchor links
- Navbar scroll effects
- Intersection observer animations for cards
- Form input focus effects

## Content Focus

The site emphasizes:
- AI strategy and consulting services
- SMB and team-focused solutions  
- Professional branding with modern design
- Clear service offerings and contact information