# Star Valley Tours - Premium Travel Website

A modern, responsive website for Star Valley Tours - a premium travel agency based in Jaipur, Rajasthan, specializing in luxury cab services, tour packages, and spiritual pilgrimages.

## 🌟 Features

- **Responsive Design**: Optimized for all devices (mobile, tablet, desktop)
- **Modern UI/UX**: Clean, professional design with smooth animations
- **SEO Optimized**: Proper meta tags, structured content, and semantic HTML
- **Fast Loading**: Optimized images and efficient CSS
- **Accessibility**: WCAG compliant with proper ARIA labels
- **Contact Integration**: WhatsApp, phone, and email integration
- **Interactive Elements**: Contact forms, smooth scrolling, mobile menu
- **Content Management**: Easy-to-update blog and tour information

## 🚀 Live Website

Visit the live website: [Star Valley Tours](https://starvalleytours.github.io)

## 📁 Project Structure

```
starvalley-tours/
├── index.html              # Homepage
├── cabs.html               # Cab services and pricing
├── tours.html              # Tour packages
├── contact.html            # Contact information and form
├── css/
│   └── style.css           # Main stylesheet
├── images/                 # All images and assets
│   ├── hero.jpg
│   ├── jaipur.jpg
│   ├── yamunotri.jpg
│   ├── gangotri.jpg
│   ├── kedarnath.jpg
│   ├── badrinath.jpg
│   ├── car1.jpg
│   ├── car2.jpg
│   ├── car3.jpg
│   ├── traveller.jpg
│   ├── icon-driver.png
│   ├── icon-pricing.png
│   ├── icon-comfort.png
│   └── icon-24x7.png
└── README.md
```

## 🛠️ Technologies Used

- **HTML5**: Semantic markup with proper structure
- **CSS3**: Modern styling with CSS Grid, Flexbox, and custom properties
- **JavaScript**: Interactive features and mobile menu
- **Google Fonts**: Inter and Poppins for typography
- **Responsive Design**: Mobile-first approach

## 🎨 Design System

### Color Palette
- **Primary**: #2C3E50 (Dark Blue)
- **Secondary**: #E74C3C (Red)
- **Accent**: #3498DB (Blue)
- **Success**: #27AE60 (Green)
- **Warning**: #F39C12 (Orange)
- **Light**: #F8F9FA (Light Gray)
- **Dark**: #2C3E50 (Dark Gray)

### Typography
- **Primary Font**: Inter (body text)
- **Heading Font**: Poppins (headings)

### Spacing System
- **XS**: 0.25rem
- **SM**: 0.5rem
- **MD**: 1rem
- **LG**: 1.5rem
- **XL**: 2rem
- **2XL**: 3rem
- **3XL**: 4rem

## 📱 Responsive Breakpoints

- **Mobile**: < 768px
- **Tablet**: 768px - 1024px
- **Desktop**: > 1024px

## 🚀 Getting Started

### Prerequisites
- A web server or hosting service
- Modern web browser
- Text editor (VS Code, Sublime Text, etc.)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/starvalleytours/starvalley-tours.git
   cd starvalley-tours
   ```

2. **Open in browser**
   - Simply open `index.html` in your web browser
   - Or use a local server like Live Server in VS Code

3. **Customize content**
   - Update contact information in all HTML files
   - Replace placeholder images with your actual photos
   - Modify pricing and tour details as needed

## 📝 Content Management

### Updating Contact Information
Search and replace the following across all HTML files:
- Phone: `+919540807347`
- Email: `starvalleytours@gmail.com`
- Address: Update the full address as needed
- GSTIN: `08HIEPK2318N1ZX`


### Updating Tour Packages
1. Edit `tours.html` to add/modify tour information
2. Update pricing in `cabs.html`
3. Add new images to the `images/` folder

## 🌐 Deployment Options

### GitHub Pages (Recommended)
1. Create a new GitHub repository
2. Upload all files to the repository
3. Go to Settings → Pages
4. Select source as "Deploy from a branch"
5. Choose "main" branch and "/ (root)" folder
6. Your site will be live at `https://yourusername.github.io/repository-name`

### Netlify
1. Drag and drop the project folder to Netlify
2. Your site will be automatically deployed
3. Custom domain can be added in site settings

### Vercel
1. Connect your GitHub repository to Vercel
2. Deploy automatically on every push
3. Custom domain support included

### Traditional Web Hosting
1. Upload all files via FTP to your web server
2. Ensure all file paths are correct
3. Test the website functionality

## 🔧 Customization Guide

### Changing Colors
Update CSS custom properties in `css/style.css`:
```css
:root {
  --primary: #2C3E50;
  --secondary: #E74C3C;
  --accent: #3498DB;
  /* ... other colors */
}
```

### Adding New Sections
1. Create HTML structure with semantic elements
2. Add appropriate CSS classes
3. Ensure mobile responsiveness
4. Test across different devices

### Modifying Navigation
Update the navigation in all HTML files:
```html
<ul class="nav-links">
  <li><a href="index.html">Home</a></li>
  <li><a href="cabs.html">Cab Services</a></li>
  <!-- Add new pages here -->
</ul>
```

## 📊 SEO Optimization

### Meta Tags
Each page includes:
- Title tag optimized for search engines
- Meta description (150-160 characters)
- Keywords meta tag
- Open Graph tags for social sharing

### Structured Data
- Semantic HTML5 elements
- Proper heading hierarchy (H1, H2, H3)
- Alt tags for all images
- Schema markup ready

### Performance
- Optimized images (WebP format recommended)
- Minified CSS (can be further optimized)
- Efficient JavaScript
- Fast loading times

## 🔒 Security Considerations

- No sensitive data in client-side code
- HTTPS recommended for production
- Regular security updates for dependencies
- Input validation for contact forms

## 🧪 Testing

### Browser Compatibility
Tested on:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

### Device Testing
- iPhone (various sizes)
- Android devices
- Tablets (iPad, Android tablets)
- Desktop (various resolutions)

## 📈 Analytics Setup

To add Google Analytics:
1. Add tracking code to all HTML files before closing `</head>` tag
2. Update tracking ID in the code
3. Set up goals and conversions in Google Analytics

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_TRACKING_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_TRACKING_ID');
</script>
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For technical support or questions:
- Email: starvalleytours@gmail.com
- Phone: +91 95408 07347
- WhatsApp: [Chat with us](https://wa.me/919540807347)

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Google Fonts for typography
- Unsplash for placeholder images
- Modern CSS techniques and best practices
- Responsive design principles

## 🔄 Updates and Maintenance

### Regular Updates Needed
- [ ] Update pricing information
- [ ] Add new tour packages
- [ ] Update contact information if changed
- [ ] Update images and galleries
- [ ] Check and update external links

### Monthly Tasks
- [ ] Review and update content
- [ ] Check for broken links
- [ ] Update testimonials
- [ ] Review analytics data

### Quarterly Tasks
- [ ] Security updates
- [ ] Performance optimization
- [ ] SEO review and improvements
- [ ] Design updates if needed

---

**Star Valley Tours** - Your trusted partner for premium travel experiences in India.

*Last updated: January 2025*