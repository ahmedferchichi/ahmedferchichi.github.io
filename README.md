# Interactive Portfolio - Ahmed Ferchichi

🚀 **A modern, interactive resume and portfolio website built with Angular 21**

This is an interactive, animated resume and portfolio showcase designed to present your professional profile, skills, experience, and projects in an engaging way.

---

## 🌟 Features

- ✅ **Interactive Animations** - Scroll-triggered animations with AOS (Animate On Scroll)
- ✅ **Responsive Design** - Mobile-first, works perfectly on all devices
- ✅ **Component-Based Architecture** - Modular, scalable Angular 21 components
- ✅ **Angular Signals** - Modern state management with Angular Signals
- ✅ **Tailwind CSS** - Utility-first CSS framework for rapid styling
- ✅ **Dynamic Content** - Data-driven sections loaded from JSON (`resume-data.json`)
- ✅ **Contact Form** - Functional contact form with validation
- ✅ **GitHub Pages Ready** - Pre-configured for GitHub Pages deployment
- ✅ **Standalone Components** - Modern Angular architecture (no NgModules)

---

## 📂 Project Structure

```
portfolio/
├── src/
│   ├── app/
│   │   ├── components/          # Feature components
│   │   │   ├── header/          # Navigation & hero section
│   │   │   ├── about/           # Professional summary
│   │   │   ├── skills/          # Technical skills
│   │   │   ├── experience/      # Work experience timeline
│   │   │   ├── projects/        # Project portfolio
│   │   │   ├── contact/         # Contact form
│   │   │   └── footer/          # Footer with social links
│   │   ├── services/            # ResumeService for data
│   │   ├── models/              # TypeScript interfaces
│   │   ├── app.ts               # Root component
│   │   └── app.routes.ts        # Route configuration
│   ├── styles/                  # Global styles
│   │   └── animations.css       # Animation definitions
│   ├── assets/
│   │   ├── resume-data.json     # **YOUR CONTENT GOES HERE** ⭐
│   │   └── images/              # Profile picture & project images
│   └── styles.scss              # Global SCSS
├── angular.json                 # Angular configuration
└── package.json                 # Dependencies & scripts
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v18.10+)
- npm (v9+)
- Angular CLI (`npm install -g @angular/cli`)

### Installation

1. **Navigate to the portfolio directory:**
   ```bash
   cd portfolio
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start development server:**
   ```bash
   npm start
   ```

4. **Open in browser:**
   ```
   http://localhost:4200/
   ```

---

## 📝 Customizing Your Content

### Step 1: Edit `resume-data.json`

The portfolio reads all content from `src/assets/resume-data.json`. This file contains a template with all sections you need to fill in:

**Edit these sections:**
- `personal.fullName` - Your name
- `personal.title` - Your job title
- `personal.bio` - Short biography
- `personal.profileImage` - Path to your profile photo (upload to `src/assets/images/`)
- `personal.socialLinks` - Links to LinkedIn, GitHub, etc.

**Add your data to:**
- `skills` - Technical skills by category
- `experience` - Work experience history
- `projects` - Portfolio projects with descriptions
- `education` - Educational background
- `contact` - Contact information

#### Example JSON Structure:
```json
{
  "personal": {
    "fullName": "Ahmed Ferchichy",
    "title": "Full-Stack Developer",
    "email": "your.email@example.com",
    "socialLinks": [
      {
        "platform": "linkedin",
        "url": "https://www.linkedin.com/in/ferchichyahmed/",
        "icon": "linkedin"
      }
    ]
  },
  "skills": [
    {
      "category": "Frontend",
      "items": [
        { "name": "Angular", "proficiency": 5 }
      ]
    }
  ]
  // ... more sections
}
```

### Step 2: Add Images

1. **Profile Image:**
   - Add your profile photo to `src/assets/images/profile.jpg`
   - Update `resume-data.json` - change `personal.profileImage` to reference your image

2. **Project Images:**
   - Add project screenshots to `src/assets/images/`
   - Update project items in `resume-data.json` with image paths

### Step 3: Customize Colors (Optional)

Edit `src/styles.scss` to change the theme colors:

```scss
:root {
  --primary: #3b82f6;        // Main blue
  --secondary: #8b5cf6;      // Purple
  --accent: #ec4899;         // Pink
  --text-dark: #1e293b;      // Dark text
  --text-gray: #64748b;      // Gray text
}
```

---

## 🏗️ Build for Production

### Create Optimized Build

```bash
npm run build:prod
```

Output will be in `dist/portfolio/`

---

## 📤 Deployment to GitHub Pages

### Option 1: Manual Deployment

1. **Build the project:**
   ```bash
   npm run build:prod
   ```

2. **Copy dist files to parent directory:**
   ```bash
   cd ..
   cp -r portfolio/dist/portfolio/* ./
   ```

3. **Commit and push to GitHub:**
   ```bash
   git add .
   git commit -m "Deploy portfolio site"
   git push origin main
   ```

4. **Verify in GitHub:**
   - Go to your repository settings
   - Under "Pages" section, ensure it's publishing from `main` branch
   - Your site will be live at: `https://ahmedferchichi.github.io/`

### Option 2: GitHub Actions (Automated)

1. **Create `.github/workflows/deploy.yml`:**
   ```yaml
   name: Deploy Portfolio

   on:
     push:
       branches: [main]

   jobs:
     build-and-deploy:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v3
         - uses: actions/setup-node@v3
           with:
             node-version: '18'
         - run: cd portfolio && npm ci && npm run build:prod
         - name: Deploy to GitHub Pages
           uses: peaceiris/actions-gh-pages@v3
           with:
             github_token: ${{ secrets.GITHUB_TOKEN }}
             publish_dir: ./portfolio/dist/portfolio
   ```

2. **Commit and push** - GitHub Actions will automatically deploy!

---

## 🎨 Customizing Styles

### Component-Level Styles

Each component has its own `.scss` file. Edit these to customize the look:
- Individual component styles are scoped to that component
- Edit `src/app/components/[component-name]/[component-name].scss`

### Global Styles

Edit `src/styles.scss` for:
- Color scheme (CSS variables)
- Typography
- Utility classes
- Responsive breakpoints

### Animations

Animations are defined in `src/styles/animations.css`. You can:
- Modify animation constants speeds (duration, delay)
- Add custom animations
- Enable/disable animations per element using `data-aos` attributes

---

## 🔄 Development Workflow

### Run Development Server
```bash
npm start
```
Open http://localhost:4200/ - changes reload automatically

### Build for Testing
```bash
npm run build
```

### Watch Mode (Auto-rebuild)
```bash
npm run watch
```

### Update Dependencies
```bash
npm update
```

---

## 📱 Responsive Design

The portfolio is fully responsive:
- **Mobile (< 768px)** - Single column, stacked layout
- **Tablet (768px - 1024px)** - Two-column grid
- **Desktop (> 1024px)** - Full multi-column grid

Test responsiveness:
1. Open DevTools (F12)
2. Click Device Toolbar
3. Select different devices to preview

---

## ⚡ Performance Tips

1. **Optimize Images:**
   - Use modern formats (WebP, AVIF)
   - Compress images before uploading
   - Size images appropriately for web

2. **Lazy Loading:**
   - Images are lazy-loaded by default
   - AOS provides scroll-triggered animations

3. **Bundle Size:**
   - Production build is optimized (tree-shaking, minification)
   - AOS is lazy-loaded on demand

---

## 🐛 Troubleshooting

### Build fails with "Can't resolve"
```bash
npm install
ng build
```

###Animation not showing
- Ensure `data-aos="fade-up"` is on elements
- Check browser console for errors
- Verify AOS library loaded in Network tab

### Images not displaying
- Check `resume-data.json` paths
- Verify images exist in `src/assets/images/`
- Use relative paths: `assets/images/filename.jpg`

### GitHub Pages site not updating
- Wait 1-2 minutes for Pages to process
- Hard refresh browser (Ctrl+Shift+R or Cmd+Shift+R)
- Check GitHub Actions for deploy errors

---

## 🛠️ Technology Stack

- **Framework:** Angular 21
- **Language:** TypeScript
- **Styling:** SCSS + Tailwind CSS v4
- **Animations:** AOS (Animate On Scroll)
- **Forms:** Angular Reactive Forms
- **State:** Angular Signals
- **Hosting:** GitHub Pages
- **Build Tool:** Angular CLI

---

## 📚 Resources

- [Angular Documentation](https://angular.dev)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [AOS Library](https://michalsnik.github.io/aos/)
- [GitHub Pages Setup](https://docs.github.com/en/pages)

---

## 📄 License

This project is open source and available under the MIT License.

---

## 🤝 Contributing

Feel free to fork this project and customize it for your own portfolio!

---

**Happy coding! 🚀**

For questions or issues, reach out via the contact form on your portfolio or email!
