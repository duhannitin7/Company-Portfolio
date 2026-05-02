<p align="center">
  <img src="Company%20Portfolio/img/favicon.ico" alt="Company Portfolio Logo" width="80" height="80">
</p>

<h1 align="center">🏢 Company Portfolio</h1>

<p align="center">
  <strong>A modern, fully responsive multi-page business portfolio website built with HTML5, CSS3, Bootstrap 4, and jQuery.</strong>
</p>

<p align="center">
  <a href="#-features">Features</a> •
  <a href="#-pages">Pages</a> •
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-getting-started">Getting Started</a> •
  <a href="#-project-structure">Project Structure</a> •
  <a href="#-screenshots">Screenshots</a> •
  <a href="#-author">Author</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/Bootstrap_4-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap 4">
  <img src="https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white" alt="jQuery">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
</p>

---

## 📋 Overview

**Company Portfolio** is a sleek, professional multi-page website template designed for IT companies, software agencies, startups, and creative businesses. It showcases services, portfolio work, pricing plans, team members, and provides a full contact section complete with an embedded Google Map and contact form.

The website features a clean green-and-dark color scheme (`#1dbf73` accent), smooth animations, a fullscreen image carousel hero section, and is fully responsive across all device sizes — from large desktop monitors down to mobile phones.

---

## ✨ Features

### 🎨 Design & UI
- **Fullscreen Hero Carousel** — Three-slide image carousel with fade transitions, overlay text, and call-to-action buttons
- **Sticky Navigation Bar** — Fixed header that changes background on scroll for improved readability
- **Mobile-First Responsive Design** — Fully functional hamburger menu and adaptive layouts for all screen sizes
- **Smooth Scroll Animations** — Back-to-top button with easing, animated skill progress bars, and counter-up effects
- **Green Accent Theme** — Professional `#1dbf73` green color scheme with dark (`#353535`) and light (`#f2f2f2`) contrasts

### 📄 Content Sections
- **About Us** — Company introduction with Mission, Vision, and Objective cards featuring hover effects and icon overlays
- **Services** — Eight service cards in a responsive grid showcasing Web Design, Web Development, App Design, and App Development
- **Call to Action** — Full-width green CTA banner section to drive user engagement
- **Pricing Plans** — Three-tier pricing table (Silver, Gold, Platinum) with feature comparison and highlighted "featured" plan
- **Skills & Stats** — Animated progress bars (HTML, CSS, jQuery, PHP) and counter-up statistics (100 Staffs, 200 Clients, 300 Completed Projects, 400 Running Projects)
- **Portfolio Gallery** — Filterable isotope grid with lightbox image previews, categorized by Web Design, Web Development, App Design, and App Development
- **Contact Section** — Embedded Google Maps iframe, contact info (address, phone, email), and a fully styled contact form

### ⚙️ Technical
- **Bootstrap 4 Grid System** — Responsive 12-column layout with breakpoints for all device sizes
- **jQuery Plugins** — Superfish menus, Owl Carousel, Isotope filtering, Lightbox, CounterUp, Waypoints, TouchSwipe
- **Google Fonts** — Montserrat (200, 300) and Nunito (400, 700) for beautiful typography
- **IonIcons** — Full icon set integration for service icons, social links, navigation arrows, and UI elements
- **Cross-Browser Compatible** — Works on Chrome, Firefox, Safari, Edge, and other modern browsers
- **SEO-Ready** — Semantic HTML5 structure with proper meta tags and heading hierarchy

---

## 📑 Pages

| Page | File | Description |
|------|------|-------------|
| 🏠 **Home** | `index.html` | Main landing page with hero carousel, about, services, CTA, pricing, skills, portfolio, and contact sections |
| ℹ️ **About** | `about.html` | Detailed company information, mission, vision, and objectives |
| 🛠️ **Services** | `service.html` | Full breakdown of all services offered with icons and descriptions |
| 🖼️ **Portfolio** | `portfolio.html` | Filterable project gallery with lightbox image previews |
| 💰 **Pricing** | `price.html` | Detailed pricing plans comparison with feature lists |
| 📞 **Contact** | `contact.html` | Contact form, Google Maps embed, and company contact details |

---

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| **HTML5** | Semantic page structure and content |
| **CSS3** | Custom styling, animations, transitions, and responsive media queries |
| **Bootstrap 4** | Responsive grid system, utility classes, and UI components |
| **jQuery 3.x** | DOM manipulation, event handling, and plugin integration |
| **Superfish** | Enhanced dropdown navigation menus with hover intent |
| **Owl Carousel** | Touch-enabled responsive carousels for testimonials and clients |
| **Isotope** | Animated, filterable portfolio grid layout |
| **Lightbox** | Image preview overlay for portfolio items |
| **CounterUp** | Animated number counting for statistics section |
| **Waypoints** | Trigger animations on scroll position |
| **TouchSwipe** | Touch/swipe gesture support for mobile carousel navigation |
| **Google Fonts** | Montserrat and Nunito typefaces |
| **IonIcons** | Comprehensive icon library |

---

## 🚀 Getting Started

### Prerequisites

No build tools or package managers are required. This is a purely static website — all you need is a web browser.

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/duhannitin7/Company-Portfolio.git
   ```

2. **Navigate into the project:**
   ```bash
   cd Company-Portfolio
   ```

3. **Open the website:**
   
   Simply open `Company Portfolio/index.html` in your preferred web browser:
   ```bash
   # On Windows
   start "Company Portfolio/index.html"
   
   # On macOS
   open "Company Portfolio/index.html"
   
   # On Linux
   xdg-open "Company Portfolio/index.html"
   ```

4. **Or use a local development server** (optional, for a better experience):
   ```bash
   # Using Python 3
   cd "Company Portfolio"
   python -m http.server 8000
   # Then visit http://localhost:8000

   # Using VS Code Live Server extension
   # Right-click index.html → "Open with Live Server"
   ```

---

## 📁 Project Structure

```
Company-Portfolio/
├── README.md                          # This file
├── .gitignore                         # Git ignore rules
└── Company Portfolio/                 # Main website directory
    ├── index.html                     # Home page (main landing page)
    ├── about.html                     # About Us page
    ├── service.html                   # Services page
    ├── portfolio.html                 # Portfolio gallery page
    ├── price.html                     # Pricing plans page
    ├── contact.html                   # Contact page
    ├── css/
    │   └── style.css                  # Main custom stylesheet (1564 lines)
    ├── js/
    │   └── main.js                    # Main JavaScript file (jQuery-based)
    ├── img/
    │   ├── favicon.ico                # Browser tab icon
    │   ├── slider-1.jpg               # Hero carousel slide 1
    │   ├── slider-2.jpg               # Hero carousel slide 2
    │   ├── slider-3.jpg               # Hero carousel slide 3
    │   ├── banner.jpg                 # Inner page banner background
    │   ├── about.jpg                  # About section image
    │   ├── about-mission.jpg          # Mission card image
    │   ├── about-vision.jpg           # Vision card image
    │   ├── about-objective.jpg        # Objective card image
    │   ├── portfolio-[1-6].jpg        # Portfolio gallery images
    │   ├── team-[1-4].jpg             # Team member photos
    │   ├── testimonial-[1-3].jpg      # Testimonial author photos
    │   └── client-[1-8].jpg           # Client logo images
    └── vendor/
        ├── bootstrap/                 # Bootstrap 4 CSS & JS
        ├── jquery/                    # jQuery & jQuery Migrate
        ├── ionicons/                  # IonIcons icon font
        ├── owlcarousel/               # Owl Carousel plugin
        ├── isotope/                   # Isotope layout plugin
        ├── lightbox/                  # Lightbox image viewer
        ├── counterup/                 # CounterUp animation plugin
        ├── waypoints/                 # Waypoints scroll trigger
        ├── easing/                    # jQuery Easing functions
        ├── superfish/                 # Superfish dropdown menus
        └── touchSwipe/                # Touch gesture support
```

---

## 🎯 Key Sections Breakdown

### 🔝 Navigation
- Fixed-position header with transparent background that becomes opaque (`rgba(0,0,0,0.9)`) on scroll
- Desktop: Horizontal menu with Superfish-powered dropdowns
- Mobile: Slide-in side navigation with animated hamburger toggle

### 🎠 Hero Carousel
- Three fullscreen slides with background images, dark overlays, headings, descriptions, and CTA buttons
- Supports fade transitions, carousel indicators, prev/next arrows, and touch-swipe on mobile devices

### 📊 Skills & Statistics
- Waypoint-triggered animated progress bars showing proficiency levels
- CounterUp-animated statistics counters (Staffs, Clients, Completed Projects, Running Projects)

### 🖼️ Portfolio
- Isotope-powered filterable grid with categories: All, Web Design, Web Development, App Design, App Development
- Lightbox integration for full-size image previews
- Hover effects with preview and details action icons

### 💲 Pricing
- Three-column pricing table with Silver ($9.99), Gold ($19.99), and Platinum ($29.99) tiers
- Feature checklists with checkmark/cross indicators
- Highlighted "featured" plan styling for the Gold tier

---

## 🌐 Browser Support

| Browser | Supported |
|---------|-----------|
| Chrome | ✅ |
| Firefox | ✅ |
| Safari | ✅ |
| Edge | ✅ |
| Opera | ✅ |
| IE 11+ | ⚠️ Partial |

---

## 📱 Responsive Breakpoints

| Breakpoint | Device |
|-----------|--------|
| `≥1200px` | Large desktops |
| `≥992px` | Desktops |
| `≥768px` | Tablets |
| `<768px` | Mobile devices |

---

## 🎨 Color Palette

| Color | Hex Code | Usage |
|-------|----------|-------|
| 🟢 Primary Green | `#1dbf73` | Accent color, buttons, links, icons, CTA |
| ⬛ Dark | `#353535` | Headings, text, pricing plan headers, dark backgrounds |
| ⬜ Light Gray | `#f2f2f2` | Section backgrounds (About, Pricing) |
| 🔘 Body Text | `#656565` | Paragraph text |
| ⬜ White | `#ffffff` | Backgrounds, text on dark, button text |

---

## 🔧 Customization

### Changing the Color Scheme
Edit `css/style.css` and replace all instances of `#1dbf73` with your desired accent color.

### Updating Content
Each HTML page is well-structured with clearly commented sections. Simply edit the text, images, and links within the respective `<!-- Section Start -->` and `<!-- Section End -->` comments.

### Adding New Portfolio Items
In the portfolio section of your page, add a new item following this pattern:
```html
<div class="col-lg-4 col-md-6 portfolio-item YOUR-CATEGORY">
    <div class="portfolio-wrap">
        <figure>
            <img src="img/your-image.jpg" class="img-fluid" alt="Portfolio">
            <a href="img/your-image.jpg" data-lightbox="portfolio" data-title="Your Title" class="link-preview" title="Preview"><i class="ion-md-eye"></i></a>
            <a href="" class="link-details" title="More Details"><i class="ion-md-open"></i></a>
        </figure>
        <div class="portfolio-info">
            <h4>Your Project Title</h4>
            <p>Category Name</p>
        </div>
    </div>
</div>
```

---

## 📄 License

This project is open source and available for personal and commercial use.

---

## 👤 Author

**Nitin Duhan**

- GitHub: [@duhannitin7](https://github.com/duhannitin7)

---

<p align="center">
  Made with ❤️ by <strong>Nitin Duhan</strong>
</p>
