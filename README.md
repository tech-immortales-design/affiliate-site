# Affiliate Site

A modern, SEO-optimized affiliate marketing website hosted on GitHub Pages.

## Features

- Fast, static site built for performance
- SEO optimized with proper meta tags and structured data
- Responsive design that works on all devices
- Easy to customize and extend
- Free hosting on GitHub Pages

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v16 or higher) - for local development
- [Git](https://git-scm.com/) - for version control

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/affiliate-site.git
   cd affiliate-site
   ```

2. **Install dependencies** (if using a static site generator like Eleventy, Jekyll, etc.)
   ```bash
   npm install
   ```

3. **Start local development server**
   ```bash
   npm run dev
   ```
   Your site will be available at `http://localhost:3000`

4. **Build for production**
   ```bash
   npm run build
   ```

### GitHub Pages Setup

1. **Enable GitHub Pages**
   - Go to your repository on GitHub
   - Click **Settings** → **Pages**
   - Under **Build and deployment**, select **GitHub Actions**
   - Save

2. **Push to main/master**
   - The workflow will automatically deploy your site
   - Visit `https://yourusername.github.io/affiliate-site/`

3. **Custom Domain (Optional)**
   - Create a `CNAME` file in the root with your domain
   - In **Settings** → **Pages**, add your custom domain
   - Configure DNS records with your domain provider

## Project Structure

```
affiliate-site/
├── .github/
│   └── workflows/
│       └── deploy.yml      # GitHub Pages deployment workflow
├── data/                   # Data files (JSON, YAML, etc.)
├── scripts/               # Build and utility scripts
├── src/                   # Source files (templates, pages, layouts)
├── .gitignore            # Git ignore rules
├── index.html           # Homepage (or generated output)
├── README.md            # This file
└── package.json         # Dependencies and scripts (if applicable)
```

## Customization

### Adding Content

- Create new pages in the `src/pages/` directory
- Edit layouts in `src/layouts/`
- Add data files in `data/` for dynamic content
- Update navigation in `src/_data/navigation.js` or similar

### Styling

- Modify CSS in `src/assets/css/`
- Or use the provided utility classes (if using a framework like Tailwind)

### Affiliate Links

- Replace placeholder affiliate links with your actual tracking IDs
- Store affiliate IDs in environment variables (`.env`) for security
- Use partials/components for consistent link formatting

## Configuration

### Environment Variables

Create a `.env` file in the root for local development:

```env
# Google Analytics
GA_ID=your-ga-id

# Affiliate networks
AMAZON_ASSOCIATE_ID=your-id
SHAREASALE_ID=your-id
CLICKBANK_ID=your-id

# Site configuration
SITE_URL=https://yourdomain.com
SITE_TITLE=Your Site Name
```

**Note:** Never commit `.env` to version control (already in `.gitignore`)

## Automations

### GitHub Actions

The workflow (`.github/workflows/deploy.yml`) automatically:
- Deploys to GitHub Pages on push to `main`/`master`
- Supports preview deployments from pull requests

### Scheduled Updates (Optional)

To add scheduled content updates:

1. Create `.github/workflows/update.yml`
2. Use GitHub Actions cron syntax for scheduling
3. Fetch fresh data from APIs or update timestamps

## Performance Optimization

- All images should be optimized and compressed
- Use WebP format where supported
- Lazy load images below the fold
- Minimize JavaScript and CSS
- Enable gzip compression (GitHub Pages does this automatically)

## SEO Best Practices

- Meta descriptions on every page
- Proper heading hierarchy (h1 → h2 → h3)
- Alt text for all images
- Internal linking between related content
- Sitemap.xml (auto-generated if using a static site generator)
- Robots.txt

## Security

- Never expose API keys in client-side code
- Use build-time environment variables for API calls
- Keep dependencies updated
- Review third-party scripts before adding

## License

[Choose your license - MIT, Apache 2.0, or another open-source license]

## Support

For issues or questions:
- Open an issue on GitHub
- Check the documentation
- Contact: your-email@example.com

## Acknowledgments

- Built with [Static Site Generator if applicable]
- Hosted on [GitHub Pages](https://pages.github.com/)
- Inspired by best practices in affiliate marketing

---

**Ready to launch?** Push to `main` and watch your site go live! 🚀