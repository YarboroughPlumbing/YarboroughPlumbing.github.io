# Yarborough Plumbing Website

A professional, responsive website for Yarborough Plumbing services.

## Live Website

Your website is now live at: **https://yarboroughplumbing.github.io**

## Features

- ✅ **Responsive Design** - Works on desktop, tablet, and mobile devices
- ✅ **Professional Layout** - Modern and clean design
- ✅ **Navigation** - Smooth scrolling between sections
- ✅ **Services Showcase** - Display all plumbing services offered
- ✅ **About Section** - Company information and credentials
- ✅ **Customer Testimonials** - Social proof from satisfied customers
- ✅ **Contact Form** - Easy way for customers to request quotes
- ✅ **24/7 Emergency Service** - Highlighted availability

## Sections

1. **Hero Section** - Eye-catching banner with call-to-action
2. **Services** - Grid of services (Emergency Repairs, Drain Cleaning, etc.)
3. **About** - Company background and key features
4. **Testimonials** - Customer reviews and ratings
5. **Contact** - Contact information and message form
6. **Footer** - Copyright and key information

## Files

- `index.html` - Main website structure
- `styles.css` - Professional styling and responsive design
- `script.js` - Interactive functionality and smooth scrolling
- `README.md` - This file

## How to Customize

### Update Business Information

Edit `index.html` and change these values:

```html
<p><strong>Phone:</strong> (555) 123-4567</p>
<p><strong>Email:</strong> info@yarboroughplumbing.com</p>
<p><strong>Address:</strong> 123 Main Street, Your City, State 12345</p>
```

### Change Colors

Edit the CSS variables in `styles.css`:

```css
:root {
    --primary-color: #0066cc;      /* Main blue */
    --secondary-color: #004499;    /* Darker blue */
    --accent-color: #ff6600;       /* Orange accent */
}
```

### Add Company Photo

Replace the placeholder image in the About section. Update this line in `index.html`:

```html
<img src="https://via.placeholder.com/400x300?text=Professional+Plumbing+Team" alt="Yarborough Plumbing Team">
```

Replace with your actual image URL or add an image file to the repository.

### Update Testimonials

Edit the testimonials in `index.html` to include real customer reviews.

## How to Connect a Free Domain

### Step 1: Get a Free Domain
Visit **Freenom.com** and register a free domain:
- .tk (most popular)
- .ga
- .ml

### Step 2: Add Domain to GitHub Pages
1. Go to your repository settings
2. Scroll to "Pages" section
3. Under "Custom domain", enter your domain (e.g., `www.yourplumbing.tk`)
4. Check "Enforce HTTPS"

### Step 3: Update DNS Records
In Freenom dashboard:
1. Go to "My Domains"
2. Click "Manage Domain"
3. Go to "Management Tools" → "Nameservers"
4. Select "Use custom nameservers"
5. Add GitHub's nameservers:
   - `ns1.github.io`
   - `ns2.github.io`
   - `ns3.github.io`
   - `ns4.github.io`

**Note:** DNS changes can take 24-48 hours to propagate.

## Making Updates

To update your website:

1. Edit any of the files (index.html, styles.css, script.js)
2. Commit and push changes to GitHub
3. Changes will automatically appear on your live website within seconds

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Need Help?

- GitHub Pages Documentation: https://docs.github.com/en/pages
- HTML/CSS Reference: https://developer.mozilla.org/

## License

© 2024 Yarborough Plumbing. All rights reserved.