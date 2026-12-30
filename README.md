# Netlify Test Project

Static website for testing Git-based deployments on Netlify.

## Deployment

### GitHub Pages

In repository **Settings > Pages**, select **GitHub Actions** as the build and deployment source. The workflow in `.github/workflows/pages.yml` then publishes updates automatically.
After deployment completes, the site is available at:
https://dani-covaci.github.io/netlify-test-project/

### Netlify

1. Push the repository to GitHub.
2. Open https://app.netlify.com/
3. Import an existing project.
4. Connect your GitHub repository.
5. Set publish directory to .
6. Leave build command empty.
7. Deploy.

## Features

- HTML
- CSS
- JavaScript
- Git integration
- Automatic GitHub Pages and Netlify deployments
