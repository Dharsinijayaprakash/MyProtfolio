# Portfolio Website Documentation

## Overview
This is a personal portfolio website built with plain HTML, CSS, and JavaScript.
The site includes animated visuals, smooth scrolling navigation, and multiple content sections to present profile, skills, achievements, projects, and contact links.

## Features
- Fixed top navigation with section-based anchor links
- Smooth scroll behavior between sections
- Hero section with animated heading effects
- About section for personal profile summary
- Education section with academic background
- Skills section with categorized technical and soft skills
- Achievement section with an interactive timeline-style design
- Work section with modern project cards and tags
- Contact section with direct links to Email, LinkedIn, and GitHub
- Visual effects using gradients, blur layers, hover interactions, and particle-style background behavior

## Tech Stack
- HTML5
- CSS3
- Vanilla JavaScript

## Project Structure
- index.html: Main webpage structure and content
- style.css: All visual styles, layouts, animations, and responsive rules
- script.js: General page interactions (if present)
- interactive.js: Additional interactive behavior
- particles.js: Particle or background effect logic
- IPL/: Additional sub-pages and assets for IPL-related content

## Section Map in Main Page
The main page includes these sections in order:
1. Hero
2. About
3. Education
4. Skills
5. Achievement
6. Work
7. Contact

Navigation links point to each section using section ids.

## Setup and Run
This is a static website, so no package installation is required.

### Option 1: Open directly
1. Open index.html in a browser.

### Option 2: Use VS Code Live Server
1. Open the project folder in VS Code.
2. Install the Live Server extension (if needed).
3. Right-click index.html and choose Open with Live Server.

## Content Update Guide
Edit content inside index.html.

### Update About text
- Locate the section with id about and edit the paragraph text.

### Update Education
- Locate the section with id education.
- Edit list items inside education-list.

### Update Skills
- Locate the section with id skills.
- Edit cards inside skills-grid and skill-category blocks.

### Update Achievement
- Locate the section with id achievement.
- Edit entries inside achievement-timeline and achievement-badge blocks.

### Update Work
- Locate the section with id work.
- Edit project cards inside project-grid.

### Update Contact Links
- Locate the section with id contact.
- Edit href values for Email, LinkedIn, and GitHub.

## Design and Theme Customization
Most color and theme values are centralized in style.css using CSS variables in the :root block.

Recommended variables to adjust:
- --bg-primary
- --bg-surface
- --bg-surface-alt
- --text-primary
- --text-muted
- --accent-primary
- --accent-secondary
- --accent-tertiary
- --border-soft

Changing these variables updates the site color identity consistently.

## Responsive Behavior
The site includes responsive rules for smaller screens.
Mobile-specific adjustments include:
- Reduced spacing in navigation
- Scaled hero heading size
- Adjusted timeline and content flow
- Vertical stacking of contact links

## Maintenance Notes
- Keep section ids unchanged if navigation anchors should continue to work.
- Keep CSS class names synchronized with index.html.
- Test in desktop and mobile layouts after major content or style changes.
- If animations appear too heavy, reduce blur, box-shadow, and keyframe usage in style.css.

## Deployment
Because this is a static site, it can be deployed to:
- GitHub Pages
- Netlify
- Vercel (static deployment)
- Any standard web hosting service

Basic deployment flow:
1. Push project files to a repository.
2. Connect the repository to a hosting platform.
3. Set the publish root to the project folder.
4. Deploy.
