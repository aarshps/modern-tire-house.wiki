# Development Guidelines

This document outlines the development guidelines and best practices for contributing to the Modern Tire House SPC website.

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, or Edge)
- A code editor (VS Code recommended)
- Basic knowledge of HTML, CSS, and JavaScript

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/aarshps/modern-tire-house.git
   ```

2. Open `home.html` in your browser or editor

3. Make your changes

4. Test locally by opening in browser

## Code Standards

### HTML

- Use semantic HTML5 elements
- Maintain proper document structure
- Use appropriate heading hierarchy (h1, h2, h3, etc.)
- Include alt attributes for all images
- Use descriptive link text

### CSS

- Use CSS variables for consistent theming
- Follow the mobile-first approach with media queries
- Organize styles logically with comments
- Use meaningful class names
- Minimize use of IDs for styling
- Use flexbox and grid for layouts

### JavaScript

- Use vanilla JavaScript without frameworks
- Write clean, readable code with comments
- Follow consistent naming conventions
- Use event delegation where appropriate
- Optimize for performance

## Responsive Design

The website must work on all device sizes:

- Desktop (1024px and above)
- Tablet (768px to 1023px)
- Mobile (767px and below)

Use media queries to adapt layouts:
```css
/* Tablet styles */
@media (max-width: 1024px) {
  /* Styles here */
}

/* Mobile styles */
@media (max-width: 768px) {
  /* Styles here */
}
```

## Performance Guidelines

### Images

- Optimize all images for web use
- Use appropriate file formats (JPEG for photos, PNG for graphics)
- Compress images without sacrificing quality
- Specify dimensions to prevent layout shifts

### Code

- Minimize CSS and JavaScript
- Remove unused code
- Combine files where possible
- Use efficient selectors

### Loading

- Implement lazy loading for images
- Prioritize critical above-the-fold content
- Minimize render-blocking resources

## Accessibility

Ensure the website is accessible to all users:

- Maintain sufficient color contrast
- Use semantic HTML structure
- Provide alternative text for images
- Ensure keyboard navigation works
- Test with screen readers

## Testing

### Browser Testing

Test the website in all supported browsers:
- Chrome (Latest)
- Firefox (Latest)
- Safari (Latest)
- Edge (Latest)

### Device Testing

Test on various devices:
- Desktop computers
- Tablets
- Mobile phones
- Different screen orientations

### Performance Testing

Monitor:
- Page load times
- Core Web Vitals
- Mobile responsiveness
- Cross-browser compatibility

## Git Workflow

### Branching

- Work on the `main` branch for small changes
- Create feature branches for larger changes
- Use descriptive branch names

### Commits

- Write clear, concise commit messages
- Make frequent, small commits
- Reference issues or changes in commit messages

### Pull Requests

- Create pull requests for code reviews
- Include descriptions of changes
- Ensure all tests pass before merging

## Content Guidelines

### Text

- Use clear, professional language
- Keep paragraphs short and scannable
- Use bullet points for lists
- Proofread for grammar and spelling

### Images

- Use high-quality, relevant images
- Ensure images are properly licensed
- Optimize alt text for SEO and accessibility
- Maintain consistent styling

### Links

- Use descriptive anchor text
- Open external links in new tabs
- Regularly check for broken links

## SEO Best Practices

- Use relevant keywords naturally
- Optimize meta descriptions
- Use proper heading structure
- Include alt text for images
- Ensure fast loading times
- Make the site mobile-friendly

## Security

- Use HTTPS for all external resources
- Validate and sanitize user inputs
- Keep dependencies up to date
- Implement Content Security Policy

## Maintenance

Regular maintenance tasks include:

1. Updating outdated content
2. Refreshing images
3. Checking broken links
4. Monitoring website performance
5. Updating dependencies
6. Reviewing analytics data
7. Ensuring security compliance

## Troubleshooting

Common issues and solutions:

### Layout Issues
- Check CSS media queries
- Verify responsive units (%, vw, vh)
- Test on actual devices

### Performance Issues
- Optimize images
- Minimize CSS/JS
- Check hosting performance

### Browser Compatibility
- Test in all supported browsers
- Use vendor prefixes where needed
- Check for deprecated features

## Contributing

To contribute to the project:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request
6. Address feedback from reviewers

All contributions are welcome and will be reviewed promptly.