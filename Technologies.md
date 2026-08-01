# Technologies Used

Modern Tire House SPC website is built using modern web technologies without heavy frameworks to ensure fast loading and optimal performance.

## Frontend Technologies

### HTML5
The website is built with semantic HTML5 markup for better accessibility and SEO.

### CSS3
Custom CSS3 styling with:
- CSS Variables for consistent theming
- Flexbox and Grid for layout
- Responsive design with media queries
- Advanced animations and transitions
- Modern CSS features like backdrop-filter

### JavaScript
Vanilla JavaScript for interactive elements:
- Smooth scrolling navigation
- Mobile menu functionality
- Form handling
- Animation triggers
- Performance optimizations

## Libraries and Frameworks

### Font Awesome 6.4.0
Icon library used throughout the website for visual elements and UI components.

### Google Fonts
Typography using:
- **Inter** - For body text and UI elements
- **Space Grotesk** - For headings and titles
- **Playfair Display** - For special headings

### AOS (Animate On Scroll)
Library for scroll-based animations that enhance user experience without impacting performance.

## Hosting and Deployment

### cPanel Shared Hosting
The website is hosted on a cPanel shared hosting environment.

### FTP Deployment
Files are deployed via FTP using GitHub Actions automation.

### SSL (Let's Encrypt)
HTTPS is provided by a free Let's Encrypt certificate, manually renewed and verified roughly every 90 days.

## Performance Optimizations

### Image Optimization
All images are optimized for web use:
- JPEG format for photographs
- PNG format for logos
- SVG format where applicable
- Proper sizing for different screen resolutions

### Code Splitting
CSS and JavaScript are organized for efficient loading.

### Lazy Loading
Images are loaded as needed to improve initial page load time.

### Minification
CSS and JavaScript files are minified to reduce file size.

## Responsive Design

The website is fully responsive and works on:
- Desktop computers
- Tablets
- Mobile phones
- Various screen sizes and orientations

Media queries are used to adapt the layout for different devices:
- Desktop (1024px and above)
- Tablet (768px to 1023px)
- Mobile (767px and below)

## Browser Support

The website supports modern browsers:
- Chrome (Latest)
- Firefox (Latest)
- Safari (Latest)
- Edge (Latest)

Internet Explorer is not supported due to its lack of modern CSS and JavaScript features.

## Accessibility

The website follows accessibility best practices:
- Semantic HTML structure
- Proper heading hierarchy
- ARIA attributes where needed
- Sufficient color contrast
- Keyboard navigation support
- Screen reader compatibility

## Security

Security measures include:
- HTTPS encryption (Let's Encrypt)
- Restricted FTP credentials for deploys
- Secrets kept out of the repository (`.gitignore`)
- Regular SSL renewal and hosting checks
- Client-side contact form (mailto) with no custom server endpoint