# Homberk Research Solutions Website

A professional, simple, and easy-to-maintain static website for Homberk Research Solutions.

## Overview

This is a static website built with vanilla HTML, CSS, and JavaScript. It requires no build tools or complex dependencies, making it easy to maintain and update.

## File Structure

```
/
├── index.html          # Main homepage
├── css/
│   └── style.css       # All styles
├── js/
│   └── main.js         # JavaScript functionality
├── images/
│   ├── logo/           # Company logo (add your logo here)
│   ├── portfolio/      # Portfolio/work snapshots (add images here)
│   └── founder/        # Founder photo (add photo here)
└── README.md           # This file
```

## Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI**: Clean, professional design with smooth animations
- **Easy to Maintain**: All content is in HTML - just edit the files directly
- **No Build Tools**: No compilation or build process required
- **Fast Loading**: Optimized for performance
- **SEO Friendly**: Semantic HTML structure

## Sections

1. **Hero Section**: Welcome message and company introduction
2. **Services**: Six main service areas with detailed descriptions
3. **Portfolio**: Showcase of relevant work and achievements
4. **About**: Information about Dr. Kombaiah P, the founder
5. **Contact**: Contact form and contact information
6. **Footer**: Quick links and additional information

## How to Update Content

### Updating Services

Edit the services section in `index.html`. Each service is in a `.service__card` div. You can:
- Change the icon emoji
- Update the title in `.service__title`
- Modify the description in `.service__description`
- Add or remove items in the `.service__details` list

### Adding Portfolio Items

To add a new portfolio item, copy this structure in the `.portfolio__grid` section:

```html
<div class="portfolio__item">
    <div class="portfolio__image">
        <img src="images/portfolio/your-image.jpg" alt="Project Name">
    </div>
    <div class="portfolio__content">
        <h3 class="portfolio__title">Project Title</h3>
        <p class="portfolio__description">Project description here.</p>
    </div>
</div>
```

### Updating About Section

Edit the `.about__content` section in `index.html` to update:
- Founder name and designation
- Professional summary
- Experience areas
- Core competencies
- Achievements

### Changing Colors

Edit the CSS variables at the top of `css/style.css`:

```css
:root {
    --primary-color: #2563eb;      /* Main brand color */
    --secondary-color: #0f172a;    /* Dark text color */
    --text-light: #64748b;         /* Light text color */
    /* ... other variables */
}
```

### Adding Images

1. **Logo**: Place your logo in `images/logo/` and update the HTML
2. **Portfolio Images**: Add images to `images/portfolio/` and reference them in HTML
3. **Founder Photo**: Add photo to `images/founder/` and update the about section

## Contact Form

The contact form currently shows a success message on submission. To make it functional:

1. **Option 1 - Email Service**: Use a service like Formspree, EmailJS, or Netlify Forms
2. **Option 2 - Backend**: Set up a simple backend to handle form submissions
3. **Option 3 - Email Link**: Change the form to use `mailto:` links

To use EmailJS (free option):
1. Sign up at https://www.emailjs.com/
2. Add EmailJS script to `index.html`
3. Update the form submission handler in `js/main.js`

## Deployment

### GitHub Pages (Free)

1. Create a GitHub repository
2. Push your files to the repository
3. Go to Settings > Pages
4. Select the main branch
5. Your site will be live at `https://yourusername.github.io/repository-name`

### Netlify (Free)

1. Sign up at https://www.netlify.com/
2. Drag and drop your project folder
3. Your site will be live instantly

### Other Options

- **Vercel**: Similar to Netlify
- **Cloudflare Pages**: Free static hosting
- **Traditional Web Hosting**: Upload files via FTP

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Maintenance Tips

1. **Regular Updates**: Keep content fresh by updating portfolio and services regularly
2. **Image Optimization**: Compress images before uploading to improve load times
3. **Backup**: Keep backups of your files
4. **Testing**: Test changes on different devices and browsers
5. **SEO**: Update meta tags in the `<head>` section for better search engine visibility

## Customization

### Changing Fonts

The site uses Google Fonts (Inter). To change:
1. Update the Google Fonts link in `index.html`
2. Update the `--font-primary` variable in `css/style.css`

### Adding New Sections

1. Add HTML structure in `index.html`
2. Add corresponding styles in `css/style.css`
3. Update navigation menu if needed

## Support

For questions or issues, refer to the code comments or contact the development team.

## License

This website is proprietary to Homberk Research Solutions.

