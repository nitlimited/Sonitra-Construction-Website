# Sonitra Construction Limited Website

A modern, responsive multi-page website for Sonitra Construction Limited (SCL) - a full-service construction firm dedicated to transforming Ghana's infrastructure.

## Features

- **5-Page Website**: Home, About, Services, Team, Contact
- **Hero Slider**: Auto-rotating hero section with construction images
- **Interactive Header**: Animated menu with hover effects and mobile hamburger menu
- **Modern UI**: Clean design with color scheme from company logo (Navy #242659, Gold #c4a35a)
- **Responsive Design**: Works on desktop, tablet, and mobile devices
- **Animations**: Scroll-triggered fade-in animations and number counters
- **Preloader**: Animated logo preloader on page load
- **Back-to-Top Button**: Smooth scroll to top functionality
- **Contact Form**: Functional contact form with validation
- **Docker Support**: Easy local preview with Docker

## Tech Stack

- HTML5
- CSS3 (Grid, Flexbox, Animations)
- Vanilla JavaScript (ES6+)
- Nginx (Docker container)

## Quick Start

### Option 1: Direct Browser
Simply open `index.html` in your browser.

### Option 2: Docker (Recommended)
```bash
docker run -d --name sonitra-web -p 8081:80 -v $(pwd):/usr/share/nginx/html:ro nginx:alpine
```

Then visit: http://localhost:8081

## Project Structure

```
sonitra-construction-website/
├── index.html              # Home page
├── about.html             # About page (vision, mission, values)
├── services.html         # Services page
├── team.html             # Team page
├── contact.html          # Contact page
├── css/
│   └── styles.css       # All styles
├── js/
│   └── script.js        # JavaScript functionality
├── images/
│   ├── logo.svg         # Company logo
│   └── logo-icon.svg   # Favicon
├── Dockerfile            # Docker configuration
└── README.md
```

## Pages

### Home (index.html)
- Hero slider with 3 slides
- Company stats bar
- Features section (Integrity, Quality, Innovation, Client-Centric)
- Intro section with company overview
- Services preview
- Call-to-action section

### About (about.html)
- Company background
- Vision & Mission
- Core values (6 pillars)
- Stats banner
- Company advantages

### Services (services.html)
- Civil Works
- Road Construction
- Bridge Construction
- Project Financing
- Capabilities section

### Team (team.html)
- Joseph Fuchs - CEO
- Mussa Nakhla - COO
- Nabeel Esawi - Managing Director
- Michael Petri - Head of Bridge Division

### Contact (contact.html)
- Contact form
- Phone, email, and address
- Business hours
- Map placeholder

## Color Scheme

Based on the company logo:
- Primary: `#242659` (Navy Blue)
- Secondary: `#c4a35a` (Gold)
- Accent: `#e8dcc4` (Light Beige)
- Text: `#242424` (Dark Gray)

## Company Info

**Sonitra Construction Limited (SCL)**
- Phone: +233-540-111-710
- Email: Info@sclsonitra.com
- Location: Ghana

## License

All rights reserved. Sonitra Construction Limited.

---

Built with ❤️ for Ghana's infrastructure development.