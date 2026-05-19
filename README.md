# 🚀 Sandeep Atwal - Professional Portfolio Website

A premium, classical portfolio website built with **HTML5**, **CSS3**, and **Vanilla JavaScript** showcasing projects, skills, and achievements of an entry-level software engineer specializing in **MERN Stack** development.

## ✨ Features

### 🎯 Core Sections
- **Hero Section**: Eye-catching introduction with gradient effects and animated avatar
- **About Section**: Professional introduction with statistics
- **Education**: Academic credentials and timeline
- **Skills Section**: Technical skills organized by category (MERN Stack, Programming Languages, Soft Skills)
- **Projects Section**: Detailed portfolio of key projects with technologies and features
- **Achievements**: Hackathon wins and recognition
- **Contact Section**: Multiple contact methods
- **Responsive Navigation**: Sticky navbar with smooth scrolling

### 🎨 Design Features
- **Modern Classical Design**: Premium look with gradient effects and smooth animations
- **Premium Color Scheme**: 
  - Primary: Vibrant Green (#14f195)
  - Secondary: Deep Navy (#0a0e27)
  - Accents: Cyan gradients
- **Fully Responsive**: Optimized for desktop, tablet, and mobile devices
- **Smooth Animations**: Fade-in effects, floating animations, hover transitions
- **Dark Mode**: Eye-friendly dark theme throughout
- **Professional Typography**: Using Montserrat and Poppins fonts

### ⚡ Interactive Elements
- Smooth scroll navigation with active link highlighting
- Mobile hamburger menu
- Scroll-to-top button
- Intersection Observer for fade-in animations
- Hover effects on cards and buttons
- Smooth scrolling behavior

### 📱 Mobile Optimized
- Responsive design for all screen sizes
- Touch-friendly buttons and navigation
- Optimized for mobile viewing
- Hamburger menu for small screens

## 📁 Project Structure

```
frontend/
├── index.html          # Main HTML file with all sections
├── styles.css          # Complete styling (1000+ lines)
├── script.js           # Interactive JavaScript functionality
└── README.md          # This file
```

## 🚀 Getting Started

### Quick Start (Local Server)

#### Option 1: Python HTTP Server
```bash
cd frontend
python -m http.server 8000
# Visit: http://localhost:8000
```

#### Option 2: VS Code Live Server
1. Install "Live Server" extension in VS Code
2. Right-click `index.html` → "Open with Live Server"
3. Browser opens automatically

#### Option 3: Node.js HTTP Server
```bash
npm install -g http-server
http-server
# Visit: http://localhost:8080
```

## 🛠️ Technologies Used

### Frontend
- **HTML5**: Semantic markup with proper structure
- **CSS3**: Advanced styling with:
  - CSS Variables
  - Flexbox & Grid
  - Gradients & Animations
  - Media Queries for responsiveness
- **JavaScript**: Vanilla JS for interactivity
  - DOM Manipulation
  - Event Listeners
  - Intersection Observer API
  - Debouncing for performance

### Design Tools
- **Fonts**: Google Fonts (Montserrat, Poppins)
- **Icons**: Emoji icons for visual appeal
- **Animations**: CSS keyframes and JavaScript

## 📋 Content Included

### Personal Information
- **Name**: Sandeep Atwal
- **Title**: Entry-Level Software Engineer
- **Contact**: 
  - Email: sandeepatwal2301@gmail.com
  - Phone: 9351730853
  - Location: Jaipur, Rajasthan
  - GitHub: sandeepatwal2301

### Education
- Bachelor of Computer Application (08/2023 – Present)
- JECRC University, Jaipur

### Skills
**MERN Stack:**
- HTML, CSS, JavaScript
- React.js
- Node.js, Express.js
- MongoDB

**Programming Languages:**
- C, C++, Java

**Soft Skills:**
- Problem Solving
- Team Collaboration
- Communication
- Debugging
- Database Management

### Projects
1. **Hospital Management System**
   - Full-stack application with authentication
   - Role-based access control
   - Appointment management
   - Patient records system
   - Cloudinary image storage
   - Razorpay payment integration

2. **Student Management System**
   - Console-based C++ application
   - Student record management
   - CRUD operations
   - Data persistence

### Achievements
- **INNOV8 Hackathon (JECRC)**
  - Top 5 position out of 100 teams
  - Core team member (4 people)
  - Startup-based tech solution
  - Recognized for innovation and teamwork

## 🎨 Customization Guide

### Change Personal Information
Edit these values in `index.html`:
```html
<!-- Hero Section -->
<h1 class="hero-title">
    <span class="highlight">Your Name</span>
</h1>

<!-- Contact Links -->
<a href="mailto:your-email@example.com">Your Email</a>
<a href="tel:+91XXXXXXXXXX">Your Phone</a>

<!-- Social Links -->
<a href="https://github.com/yourprofile">GitHub</a>
```

### Change Color Scheme
Edit CSS variables in `styles.css`:
```css
:root {
    --primary: #14f195;           /* Main green */
    --primary-dark: #0ed18a;      /* Darker green */
    --secondary: #0a0e27;         /* Dark navy */
    --secondary-light: #1a1f3a;   /* Light navy */
}
```

### Add/Edit Projects
In `index.html`, add to the `.projects-grid`:
```html
<div class="project-card">
    <div class="project-header">
        <h3>Your Project Name</h3>
        <span class="project-type">Your Type</span>
    </div>
    <!-- Add project details -->
</div>
```

### Customize Fonts
Replace Google Fonts link in `index.html`:
```html
<link href="https://fonts.googleapis.com/css2?family=YourFont:wght@400;700&display=swap" rel="stylesheet">
```

Update CSS:
```css
--font-primary: 'YourFont', sans-serif;
```

## 📊 SEO & Meta Tags

The portfolio includes:
- ✅ Proper meta description
- ✅ Keywords for searchability
- ✅ Author metadata
- ✅ Open Graph tags for social sharing
- ✅ Twitter Card tags
- ✅ Responsive viewport meta tag
- ✅ Proper semantic HTML structure

## 🚀 Deployment

### Deploy to Vercel (Recommended)
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

### Deploy to GitHub Pages
```bash
# Push to GitHub
git add .
git commit -m "Add portfolio"
git push origin main

# Enable Pages in GitHub Settings
# Branch: main, Directory: / (root)
```

### Deploy to Netlify
1. Drag and drop the `frontend` folder to Netlify
2. Or connect your GitHub repository

## 📈 Performance Optimization

- ✅ Lightweight CSS (single file)
- ✅ Vanilla JavaScript (no dependencies)
- ✅ Optimized animations
- ✅ Lazy loading ready
- ✅ No external libraries (except Google Fonts)
- ✅ Proper image optimization

## 🔍 Browser Support

- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)
- ✅ IE11 (basic support)

## 📱 Responsive Breakpoints

- Desktop: 1025px+
- Tablet: 769px - 1024px
- Mobile: 481px - 768px
- Small Mobile: 480px and below

## ✅ Features Checklist

- [x] Premium design with gradients
- [x] Fully responsive
- [x] Smooth animations
- [x] Mobile menu
- [x] Scroll-to-top button
- [x] Active link highlighting
- [x] All sections included
- [x] Contact information
- [x] Project showcase
- [x] Skills display
- [x] Achievement showcase
- [x] Professional typography
- [x] SEO optimized
- [x] Performance optimized
- [x] Accessibility friendly

## 📞 Contact Information

**Sandeep Atwal**
- 📧 Email: sandeepatwal2301@gmail.com
- 📱 Phone: 9351730853
- 📍 Location: Jaipur, Rajasthan
- 💻 GitHub: [sandeepatwal2301](https://github.com/sandeepatwal2301)

## 📝 License

This portfolio is open source and available for personal and educational use.

## 🙏 Credits

- Design: Premium Classical Portfolio
- Built with: HTML5, CSS3, Vanilla JavaScript
- Fonts: Google Fonts (Montserrat, Poppins)
- Deployment Ready: Vercel, Netlify, GitHub Pages

## 🎯 Future Enhancements

- [ ] Add blog section
- [ ] Add testimonials
- [ ] Add contact form with email
- [ ] Add dark/light theme toggle
- [ ] Add animation on scroll
- [ ] Add parallax effects
- [ ] Add PDF download for resume

---

**Status**: ✅ Production Ready

**Last Updated**: May 2024

**Version**: 1.0

Made with ❤️ by Sandeep Atwal
