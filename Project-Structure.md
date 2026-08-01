# Project Structure

This document provides a detailed overview of the Modern Tire House SPC website structure and organization.

## Root Directory

```
modern-tire-house/
├── home.html          # Main HTML file containing all website content
├── favicon.ico        # Website favicon
├── README.md          # Project documentation
├── .git-ftp-ignore    # Files to ignore during FTP deployment
├── .gitignore         # Git ignore file
├── .github/
│   └── workflows/     # GitHub Actions workflows
├── images/            # Background and content images
├── logos/             # Logo files
├── products/          # Product category images
└── services/          # Service images
```

## Home.html Structure

The `home.html` file is a single-page application that contains all website sections:

1. **Header** - Navigation menu with logo and contact buttons
2. **Hero Section** - Main banner with company introduction
3. **Stats Section** - Key metrics and achievements
4. **Brands Section** - Trusted brand partners
5. **Services Section** - Detailed service offerings
6. **Products Section** - Product categories
7. **About Section** - Company information
8. **Contact Section** - Contact form and information
9. **Location Section** - Map and location details
10. **Footer** - Copyright and additional information

## Images Directory

The `images/` directory contains background images for each section:

- `hero.jpeg` - Main hero background
- `services.jpg` - Services section background
- `products.jpg` - Products section background
- `brands.jpg` - Brands section background
- `stats.jpg` - Statistics section background
- `about.jpg` - About section background
- `contact.jpg` - Contact section background
- `maps.jpg` - Location section background
- `about-service.jpg` - About section visual element

## Brands Images

The `images/brands/` directory contains partner brand logos:

- `fullrun-tyres.png` - Fullrun Tires logo
- `rema-tip-top.svg` - Rema Tip Top logo
- `veltour.png` - Veltour logo
- `hilo.png` - Hilo logo
- `rock-pillar.png` - Rock Pillar logo

## Products Images

The `products/` directory contains images for each product category:

- `truck-and-bus-tyres.jpeg` - Truck and Bus Tires
- `industrial-tyres.jpeg` - Industrial Tires
- `otr-tyres.jpeg` - OTR and Earthmoving Tires
- `agri-tyres.jpeg` - Agricultural Tires
- `forklift-solid-tyres.jpeg` - Forklift and Solid Tires
- `specialized-rubber-parts.jpeg` - Specialised Rubber Parts
- `accessories.jpeg` - Tire Accessories and Parts
- `vane-pumps.jpeg` - Vane Pumps

## Services Images

The `services/` directory contains images for each service:

- `truck-bus-tyres.jpeg` - Truck & Bus Tires
- `industrial-otr-tyres.jpeg` - Industrial & OTR Tires
- `tyre-repair-service.jpeg` - Tire Repair Services
- `agriculture-tyres.jpeg` - Agricultural Tires
- `express-service.jpeg` - Express Delivery
- `expert-consultation.jpeg` - Expert Consultation

## Logos Directory

The `logos/` directory contains company logos:

- `logo.png` - Main company logo
- `logo.svg` - SVG version of the logo
- `logo-bg.png` - Logo with background

## GitHub Workflows

The `.github/workflows/` directory contains automation workflows:

- `deploy.yml` - FTP deployment workflow
- `release.yml` - GitHub release creation workflow