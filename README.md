# Zoe Techs Trading PLC Website

![Zoe Techs Logo](https://img.shields.io/badge/Zoe%20Techs-Make%20Life%20Easier-FFBF00?style=for-the-badge)

A professional, animated, and interactive website for **Zoe Techs Trading PLC** — a full-service digital agency offering branding, printing, digital marketing, and IT solutions.

## 🎨 Design Features

### Brand Identity
- **Primary Color**: `#FFBF00` (Amber Gold)
- **Secondary Color**: `#FFFFFF` (White)
- **Accent Color**: `#000000` (Black)
- **Typography**: Inter font family with multiple weights
- **Slogan**: "Make life easier"

### UI/UX Highlights
- ✨ **Animated Custom Cursor** with glow and morph effects
- 🎭 **Dynamic Navigation Bar** that transforms from centered-top to left-vertical on scroll
- 🌊 **Floating Shapes Animation** in the hero section
- 📊 **Animated Counter Statistics** with intersection observer
- 🎠 **Interactive Service Cards** with hover elevation effects
- 💬 **Glass-style Floating Chatbot** with live chat functionality
- 🔄 **Smooth Page Transitions** and scroll animations
- 📱 **Fully Responsive Design** for all devices

## 🚀 Features

### Navigation & User Experience
- **Multi-page SPA Architecture**: Seamless navigation between Home, About, Portfolio, Testimony, and Contact pages
- **Scroll-triggered Animations**: Elements animate into view as users scroll
- **Mobile-first Responsive Design**: Optimized for all screen sizes
- **Accessibility Features**: Keyboard navigation support and screen reader friendly

### Interactive Components
- **Animated Statistics Counter**: 15+ years experience, 120+ clients, 52+ projects, 12+ awards
- **Service Portfolio**: 6 main services with interactive cards
- **Client Testimonial Carousel**: Auto-rotating testimonials with manual controls
- **Contact Form**: Animated submission with paper plane success animation
- **Live Chat Bot**: Intelligent responses for common queries

### Technical Features
- **Pure Vanilla JavaScript**: No external dependencies
- **CSS Grid & Flexbox**: Modern layout techniques
- **CSS Custom Properties**: Consistent theming system
- **Intersection Observer API**: Optimized scroll animations
- **LocalStorage Integration**: Persistent user preferences
- **Error Handling**: Graceful degradation and error recovery

## 📁 Project Structure

```
zoe-techs-website/
├── index.html          # Main HTML file with all pages
├── styles.css          # Complete CSS styling and animations
├── script.js           # JavaScript functionality and interactions
├── README.md           # Project documentation
└── assets/             # (Future: Images, fonts, and media files)
    ├── images/
    ├── fonts/
    └── icons/
```

## 🛠️ Installation & Setup

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Local web server (optional but recommended)

### Quick Start

1. **Clone or Download** the project files
2. **Open** `index.html` in your web browser
3. **For development**, use a local server:

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js (http-server)
npx http-server

# Using PHP
php -S localhost:8000
```

4. **Navigate** to `http://localhost:8000` to view the website

### Production Deployment

For production deployment, simply upload all files to your web server:
- Ensure all files maintain their relative paths
- Configure your server to serve `index.html` as the default page
- Enable GZIP compression for better performance
- Set up SSL certificate for HTTPS

## 🎯 Pages & Sections

### Home Page
- **Hero Section**: Animated background with call-to-action buttons
- **About Summary**: Company overview with animated statistics
- **Services Grid**: 6 service cards with hover effects
- **Client Logos**: Infinite scrolling client showcase
- **Call-to-Action**: Direct contact engagement

### About Us Page
- **Mission & Vision**: Company philosophy and goals
- **Team Profiles**: 6 team members with interactive cards
- **Case Studies**: Client success stories
- **Visual Identity**: Design process showcase

### Portfolio Page
- **Project Gallery**: Interactive portfolio showcase
- **Category Filters**: Filter projects by service type
- **Lightbox View**: Detailed project presentations

### Testimony Page
- **Client Testimonials**: Rotating carousel of client feedback
- **Rating System**: Visual representation of client satisfaction
- **Case Study Links**: Deep dive into successful projects

### Contact Page
- **Contact Form**: Multi-field form with validation
- **Location Map**: Interactive map integration ready
- **Social Media**: Direct links to all platforms
- **Contact Information**: Complete business details

## 🎨 Customization Guide

### Colors
Update the CSS custom properties in `styles.css`:

```css
:root {
    --primary-color: #FFBF00;    /* Brand amber */
    --secondary-color: #FFFFFF;   /* White */
    --accent-color: #000000;      /* Black */
    --text-dark: #333333;         /* Dark text */
    --text-light: #666666;        /* Light text */
}
```

### Typography
The website uses Inter font family. To change fonts, update the Google Fonts import in `index.html` and the CSS font-family declarations.

### Animations
Animation timings and effects can be customized in the CSS animation keyframes and JavaScript intersection observer settings.

## 🔧 Browser Support

- **Chrome**: 60+ ✅
- **Firefox**: 55+ ✅
- **Safari**: 12+ ✅
- **Edge**: 79+ ✅
- **Mobile Browsers**: iOS Safari 12+, Android Chrome 60+ ✅

## 📈 Performance Features

- **Lazy Loading**: Images and content load as needed
- **Optimized Animations**: Hardware-accelerated CSS transforms
- **Efficient JavaScript**: Event delegation and debounced scroll handlers
- **Minimal Dependencies**: Pure vanilla JavaScript for fast loading
- **Compressed Assets**: Optimized file sizes for quick loading

## 🤝 Services Offered

1. **Branding**: Complete brand identity solutions
2. **Graphic Design**: Creative visual designs
3. **Web & Software Development**: Custom digital solutions
4. **Digital Marketing**: Strategic marketing campaigns
5. **Printing & Packaging**: High-quality printing solutions
6. **Architectural Visualization**: 3D visualization services

## 📞 Contact Information

**Zoe Techs Trading PLC**
- **Address**: 22 Near Golagul Building, Addis Ababa, Ethiopia
- **Slogan**: Make life easier
- **Services**: Full-service digital agency

### Social Media
- Facebook
- Instagram  
- Telegram
- LinkedIn

## 🔮 Future Enhancements

- [ ] **CMS Integration**: Content management system
- [ ] **E-commerce Module**: Online service booking
- [ ] **Multi-language Support**: Amharic and English
- [ ] **Advanced Analytics**: User behavior tracking
- [ ] **PWA Features**: Offline functionality
- [ ] **API Integration**: Third-party service connections

## 🐛 Troubleshooting

### Common Issues

**Animations not working:**
- Ensure JavaScript is enabled
- Check browser compatibility
- Verify CSS custom properties support

**Mobile menu not responsive:**
- Clear browser cache
- Check viewport meta tag
- Verify touch event handlers

**Chatbot not responding:**
- Check JavaScript console for errors
- Verify DOM elements are loaded
- Ensure event listeners are attached

## 📄 License

This project is created for **Zoe Techs Trading PLC**. All rights reserved.

## 🙏 Acknowledgments

- **Font Awesome** for icons
- **Google Fonts** for typography
- **Modern CSS** techniques and best practices
- **Vanilla JavaScript** for performance and simplicity

---

**Built with ❤️ for Zoe Techs Trading PLC**

*Making life easier through creative technology*