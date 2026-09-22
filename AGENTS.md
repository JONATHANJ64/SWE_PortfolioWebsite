# AGENTS.md - Portfolio Website Documentation

## Overview
This is Jonathan Johnson's software engineering portfolio website, built with Bootstrap 5, featuring a modern dark theme and comprehensive information about professional experience, skills, and projects.

## Architecture

### Tech Stack
- **Frontend Framework**: Bootstrap 5.x
- **Styling**: Custom CSS with modern dark theme
- **Animations**: AOS (Animate On Scroll)
- **Icons**: Line Awesome
- **JavaScript**: Bootstrap Bundle, AOS.js, custom main.js

### File Structure
```
SWE_PortfolioWebsite/
├── index.html                    # Main single-page application
├── style.css                     # Legacy styles (kept for compatibility)
├── assests/
│   ├── css/
│   │   ├── bootstrap.min.css    # Bootstrap framework
│   │   ├── aos.css              # Animation library
│   │   ├── line-awesome.min.css # Icon library
│   │   ├── style.css            # Original custom styles
│   │   └── modern-theme.css     # Modern dark theme (2025 update)
│   ├── js/
│   │   ├── bootstrap.bundle.min.js
│   │   ├── aos.js
│   │   └── main.js
│   ├── Images/
│   │   ├── Projects/            # Project screenshots
│   │   └── [other images]
│   └── fonts/
├── favicon files
└── AGENTS.md                     # This file
```

## Design System

### Color Palette (Modern Theme)
```css
--bg-primary: #0a0e27      /* Main dark background */
--bg-secondary: #151a35    /* Secondary background */
--bg-card: #1a1f3a         /* Card backgrounds */
--text-primary: #e2e8f0    /* Primary text color */
--text-secondary: #94a3b8  /* Secondary text color */
--accent: #3b82f6          /* Blue accent (links, buttons) */
--accent-hover: #60a5fa    /* Lighter blue for hover states */
--border: rgba(255, 255, 255, 0.1) /* Subtle borders */
```

### Design Principles
1. **Minimal & Clean**: Simple color scheme (dark + blue accent)
2. **Scannable**: One-page layout optimized for quick scanning
3. **Project-First**: Professional projects prominently featured
4. **Mobile-Responsive**: Fully responsive design using Bootstrap grid
5. **Smooth Interactions**: Hover effects, transitions, scroll animations

## Sections

### Navigation
- **About Me**: Professional summary and contact info
- **Focus**: Core focus areas
- **Education**: Academic background
- **Certifications**: Professional certifications (Linux, ITIL, AWS GenAI)
- **Work Experience**: Chronological work history (Amazon Leo, AWS, Scotts)
- **Skills**: Technical skills organized by category
- **Professional Projects**: Detailed project experience from professional work
- **Personal Projects**: Personal and school projects with live demos
- **Contact**: Contact form using FormSubmit

### Key Features
- **Sticky Sidebar Navigation**: Desktop navigation with profile photo
- **Responsive Mobile Menu**: Collapsible navigation for mobile devices
- **Scroll Animations**: AOS library for smooth reveal animations
- **Hover Effects**: Card and button hover effects with transforms
- **External Links**: GitHub, LinkedIn, project demos
- **Contact Form**: Integrated with FormSubmit service

## Content Guidelines

### Professional Summary
- Located in Los Angeles, CA
- 4+ years building AWS services and production systems
- Experience with embedded systems (vehicles, automation, satellites)
- Expertise in AWS, Oracle, Azure clouds

### Work Experience Format
Each role includes:
- Company and position
- Location and dates
- **Focus**: Brief overview of role
- **Highlights**: 3-5 bullet points of key achievements

### Skills Categories
1. Backend & Distributed Systems
2. Cloud & Infrastructure
3. Programming Languages
4. Data & Analytics
5. AI & ML Principles
6. AI Tooling & Integration
7. DevOps & Reliability
8. Frameworks & Libraries

### Projects Structure
**Professional Projects** (detailed format):
- Project title
- Description paragraph
- Bulleted achievements
- Tech stack list

**Personal Projects** (card format):
- Project image
- Title and description
- Links to live demo and source code

## Recent Updates (2025)

### Content Updates
- ✅ Added Amazon Leo position (April 2026 - Present)
- ✅ Updated AWS position details (April 2025 - April 2026)
- ✅ Added AWS Certified Generative AI Developer - Professional certification
- ✅ Updated skills: Added Kotlin, Ruby, TypeScript, Kubernetes
- ✅ Added Professional Project Experience section with 3 major projects
- ✅ Updated professional summary with embedded systems experience

### Design Updates
- ✅ Implemented modern dark theme (modern-theme.css)
- ✅ Updated color palette to contemporary dark blue scheme
- ✅ Improved hover effects and transitions
- ✅ Enhanced card layouts with better spacing
- ✅ Updated button and link styles

## For AI Agents

### When Making Updates
1. **Keep Images Intact**: All existing images in `assests/Images/` should remain unchanged
2. **Preserve Bootstrap Structure**: Maintain Bootstrap grid and components
3. **Layer Styles**: New styles go in `modern-theme.css` to override base styles
4. **Test Responsiveness**: Check mobile (< 768px), tablet (768-992px), desktop (> 992px)
5. **Maintain Navigation**: Keep all section IDs for smooth scrolling

### Common Tasks

#### Adding a New Project
```html
<div class="col-12" data-aos="fade-up">
    <div class="bg-base p-4 rounded-3 shadow-effect">
        <h4 class="mb-3">Project Title</h4>
        <p class="mb-3">Description</p>
        <ul class="mb-3">
            <li>Achievement 1</li>
            <li>Achievement 2</li>
        </ul>
        <p class="mb-0"><strong>Tech Stack:</strong> Technologies used</p>
    </div>
</div>
```

#### Updating Work Experience
1. Find the Work Experience section
2. Add new role at the top of the list
3. Update dates on existing roles if needed
4. Follow the existing format (Focus + Highlights)

#### Adding New Skills
1. Locate the Skills section
2. Find the appropriate skill category card
3. Add new skills using middot separator (·)

### Theme Customization
To change colors, edit `assests/css/modern-theme.css`:
```css
:root {
    --accent: #your-new-color;
}
```

## Deployment
- Currently deployed on Vercel: https://jonathan-johnson-portfolio.vercel.app
- GitHub repository: https://github.com/JONATHANJ64/SWE_PortfolioWebsite
- Single-page static site, no build process required

## Contact Form
- Service: FormSubmit (https://formsubmit.co/)
- Endpoint: Configured in form action
- Features: Honeypot spam protection, no CAPTCHA

## Browser Support
- Modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile browsers (iOS Safari, Chrome Mobile)
- Bootstrap 5 browser requirements apply

## License
Copyright © 2026 Jonathan Johnson. All rights reserved.

---

**Last Updated**: September 2026
**Maintained By**: Jonathan Johnson
**Portfolio URL**: https://jonathan-johnson-portfolio.vercel.app
