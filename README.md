# PowerFit Gym - Static Website

A modern, energetic fitness website built for gyms, fitness centers, and trainers. Features a bold dark design with glowing red/orange neon highlights, smooth animations, and a motivational vibe.

## Features

- **Multi-page static website** (Home, About, Classes, Membership, Contact)
- **Dark theme** with neon red/orange highlights
- **Responsive design** for all devices
- **Smooth scroll animations** using AOS library
- **Netlify Forms** for contact form handling
- **No build process** - pure HTML, CSS, and JavaScript

## Pages

1. **Home** - Hero banner with CTA buttons and facilities highlights
2. **About Us** - Mission statement, animated stats counters, and team section
3. **Classes** - Grid layout of fitness categories (Strength, Cardio, Yoga, CrossFit, Zumba, HIIT)
4. **Membership** - Three-tier pricing table (Basic, Pro, Elite)
5. **Contact** - Contact form with map embed and social links

## Tech Stack

- HTML5
- CSS3 (Custom dark theme with neon accents)
- Vanilla JavaScript
- AOS (Animate on Scroll) library
- Google Fonts (Poppins & Inter)
- Font Awesome icons
- Netlify Forms

## Deployment to Netlify

### Option 1: Deploy via Netlify CLI

1. Install Netlify CLI:
   ```bash
   npm install -g netlify-cli
   ```

2. Login to Netlify:
   ```bash
   netlify login
   ```

3. Deploy the site:
   ```bash
   netlify deploy --prod
   ```

### Option 2: Deploy via Git

1. Push your code to a Git repository (GitHub, GitLab, or Bitbucket)
2. Log in to [Netlify](https://www.netlify.com/)
3. Click "New site from Git"
4. Connect your repository
5. Configure build settings:
   - **Build command:** Leave empty (static site)
   - **Publish directory:** `.` (root directory)
6. Click "Deploy site"

### Option 3: Manual Deploy

1. Create a ZIP file of all project files
2. Log in to [Netlify](https://www.netlify.com/)
3. Drag and drop the ZIP file to the Netlify dashboard

## Local Development

To run the site locally, use Python's built-in HTTP server:

```bash
python -m http.server 5000
```

Then open `http://localhost:5000` in your browser.

## Project Structure

```
powerfit-gym/
├── index.html
├── about.html
├── classes.html
├── membership.html
├── contact.html
├── css/
│   └── styles.css
├── js/
│   └── main.js
├── images/
├── netlify.toml
├── _redirects
└── README.md
```

## Customization

### Colors
Edit the CSS variables in `css/styles.css`:
```css
:root {
    --primary-color: #ff4d4d;
    --secondary-color: #ff8c42;
    --dark-bg: #0a0a0a;
    /* ... */
}
```

### Content
Edit the HTML files directly to update text, images, and information.

### Contact Form
The contact form uses Netlify Forms. Make sure the form has:
- `name="contact"` attribute
- `method="POST"` attribute
- `data-netlify="true"` attribute
- Hidden input: `<input type="hidden" name="form-name" value="contact">`

## License

© 2024 PowerFit Gym. All rights reserved.
