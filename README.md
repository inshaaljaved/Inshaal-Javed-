# Creative Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, and JavaScript. Features a unique design with smooth animations, interactive elements, and a professional layout.

## ✨ Features

- **Modern Design**: Clean, professional layout with gradient accents
- **Responsive**: Fully responsive design that works on all devices
- **Smooth Animations**: CSS animations and JavaScript-powered interactions
- **Interactive Elements**: Project filtering, skill bars, and contact form
- **Mobile-First**: Optimized for mobile devices with hamburger navigation
- **Performance**: Lightweight and fast-loading
- **SEO Ready**: Semantic HTML structure for better search engine optimization

## 🚀 Getting Started

### Prerequisites
- A modern web browser
- Basic knowledge of HTML, CSS, and JavaScript (for customization)

### Installation
1. Download or clone this repository
2. Open `index.html` in your web browser
3. That's it! The portfolio is ready to use

### Local Development
If you want to make changes:
1. Use a local development server (like Live Server in VS Code)
2. Edit the files and see changes in real-time
3. Refresh your browser to see updates

## 🎨 Customization Guide

### Personal Information
Edit the following sections in `index.html`:

#### Hero Section
```html
<h1 class="hero-title">
    <span class="title-line">Creative</span>
    <span class="title-line">Developer</span>
    <span class="title-line">& Designer</span>
</h1>
<p class="hero-subtitle">Crafting digital experiences with passion and innovation</p>
```

#### About Section
```html
<h3>Hello, I'm [Your Name]</h3>
<p>I'm a passionate creative developer and designer who loves turning ideas into reality through code and design...</p>
```

#### Statistics
```html
<div class="stat-item">
    <span class="stat-number">3+</span>
    <span class="stat-label">Years Experience</span>
</div>
```

#### Contact Information
```html
<p>hello@yourportfolio.com</p>
<p>+1 (555) 123-4567</p>
<p>San Francisco, CA</p>
```

### Skills
Update the skills section with your actual skills and proficiency levels:

```html
<div class="skill-item" data-skill="HTML/CSS">
    <div class="skill-icon">
        <i class="fab fa-html5"></i>
    </div>
    <span class="skill-name">HTML/CSS</span>
    <div class="skill-level">
        <div class="skill-bar" data-level="95"></div>
    </div>
</div>
```

The `data-level` attribute controls the skill bar width (0-100).

### Projects
Add your projects by duplicating the project card structure:

```html
<div class="project-card" data-category="web">
    <div class="project-image">
        <div class="project-overlay">
            <div class="project-links">
                <a href="#" class="project-link"><i class="fas fa-external-link-alt"></i></a>
                <a href="#" class="project-link"><i class="fab fa-github"></i></a>
            </div>
        </div>
        <div class="image-placeholder">
            <i class="fas fa-laptop-code"></i>
        </div>
    </div>
    <div class="project-content">
        <h3 class="project-title">Your Project Name</h3>
        <p class="project-description">Project description here...</p>
        <div class="project-tags">
            <span class="tag">React</span>
            <span class="tag">Node.js</span>
        </div>
    </div>
</div>
```

### Colors and Styling
Customize the color scheme in `styles.css`:

```css
:root {
    --primary-color: #667eea;
    --secondary-color: #764ba2;
    --text-color: #2c3e50;
    --light-bg: #f8f9fa;
}
```

### Fonts
Change fonts by updating the Google Fonts import in `index.html`:

```html
<link href="https://fonts.googleapis.com/css2?family=YourFont:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```

Then update the font-family in `styles.css`:

```css
body {
    font-family: 'YourFont', sans-serif;
}
```

## 📱 Responsive Design

The portfolio is fully responsive with breakpoints at:
- **Desktop**: 1200px and above
- **Tablet**: 768px - 1199px
- **Mobile**: Below 768px

## 🎭 Animations

### CSS Animations
- Hero title slide-in effects
- Floating elements with parallax
- Skill bar animations
- Hover effects on cards and buttons

### JavaScript Animations
- Smooth scrolling navigation
- Project filtering with fade effects
- Counter animations for statistics
- Scroll-triggered reveal animations

## 🔧 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Internet Explorer 11+

## 📁 File Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and animations
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## 🚀 Deployment

### GitHub Pages
1. Push your code to a GitHub repository
2. Go to Settings > Pages
3. Select your source branch
4. Your portfolio will be available at `https://username.github.io/repository-name`

### Netlify
1. Drag and drop your portfolio folder to [Netlify](https://netlify.com)
2. Your site will be deployed instantly
3. Customize the URL in the site settings

### Vercel
1. Connect your GitHub repository to [Vercel](https://vercel.com)
2. Deploy automatically on every push
3. Get a custom domain and SSL certificate

## 🎯 SEO Optimization

The portfolio includes:
- Semantic HTML structure
- Meta tags for social sharing
- Alt text for images
- Proper heading hierarchy
- Fast loading times

## 🔒 Security

- No external dependencies that could pose security risks
- Form validation on both client and server side
- XSS protection through proper HTML escaping

## 🤝 Contributing

Feel free to fork this project and customize it for your needs. If you make improvements that could benefit others, consider submitting a pull request.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Font Awesome for icons
- Google Fonts for typography
- CSS Grid and Flexbox for layout
- Modern CSS features for animations

## 📞 Support

If you need help customizing your portfolio or have questions, feel free to:
- Open an issue on GitHub
- Check the documentation
- Look at the code comments for guidance

---

**Happy coding! 🎉** 