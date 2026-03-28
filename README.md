# Static Site Starter Kit

A modern, fast, and accessible static site starter kit with build tools and deployment workflows.

## Features

- ✅ Modern CSS with custom properties
- ✅ Mobile-first responsive design
- ✅ Accessible navigation and forms
- ✅ Smooth scroll animations
- ✅ Lazy loading images
- ✅ Build optimization
- ✅ GitHub Actions deployment
- ✅ SEO ready

## Quick Start

```bash
# Clone or copy this directory
cd static-site-kit

# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

## Project Structure

```
static-site-kit/
├── src/
│   ├── index.html          # Main HTML template
│   ├── css/
│   │   └── main.css        # Styles
│   ├── js/
│   │   └── main.js         # Scripts
│   └── assets/             # Images, fonts, etc.
├── dist/                   # Build output (generated)
├── .github/
│   └── workflows/
│       └── deploy.yml      # Auto-deploy to Pages
├── package.json            # Dependencies and scripts
└── README.md               # This file
```

## Customization

1. Update `src/index.html` with your content
2. Modify colors in `src/css/main.css` (CSS variables)
3. Add your images to `src/assets/`
4. Customize JavaScript in `src/js/main.js`

## Deployment

### GitHub Pages (Automatic)

1. Push to GitHub
2. Go to Settings → Pages
3. Select "GitHub Actions" as source
4. On every push to main, your site deploys automatically

### Manual

```bash
npm run build
# Upload dist/ folder to your web host
```

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers

## License

MIT