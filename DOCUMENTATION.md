# 🍕 OneBite Pizza - Complete Project Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Tech Stack](#tech-stack)
3. [Project Structure](#project-structure)
4. [Getting Started](#getting-started)
5. [Component Architecture](#component-architecture)
6. [Styling Guide](#styling-guide)
7. [Routing](#routing)
8. [Development Workflow](#development-workflow)
9. [Build and Deployment](#build-and-deployment)
10. [Best Practices](#best-practices)
11. [Contributing](#contributing)
12. [Troubleshooting](#troubleshooting)

---

## Project Overview

OneBite Pizza is a modern, responsive single-page application (SPA) for a pizza delivery service. Built with React 19 and styled with Tailwind CSS 4, the project showcases best practices in modern web development with a focus on performance, accessibility, and user experience.

### Key Features

- **Responsive Design**: Mobile-first approach supporting all device sizes
- **Animated UI**: Smooth animations using Motion (formerly Framer Motion)
- **Interactive Navigation**: Animated navbar with mobile drawer
- **Hero Section**: Eye-catching landing area with call-to-action
- **Special Combos**: Showcase of promotional pizza deals
- **Pizza Menu**: Animated menu carousel with detailed cards
- **Customer Reviews**: Testimonial section for social proof
- **Newsletter Signup**: Email subscription for marketing
- **Modern Routing**: React Router 7 for navigation
- **Performance Optimized**: Fast loading with Vite bundler

### Target Audience

- Food delivery service customers
- Pizza enthusiasts
- Mobile and desktop users seeking quick ordering

---

## Tech Stack

### Core Technologies

| Technology | Version | Purpose |
|------------|---------|---------|
| React | 19.1.0 | UI library for building component-based interfaces |
| Vite | 6.3.1 | Fast build tool and dev server |
| Tailwind CSS | 4.1.4 | Utility-first CSS framework |
| React Router DOM | 7.5.2 | Client-side routing |
| Motion | 12.9.1 | Animation library (formerly Framer Motion) |
| React Icons | 5.5.0 | Icon library |

### Development Dependencies

- **ESLint**: Code linting and quality checks
- **@vitejs/plugin-react**: React support for Vite
- **@tailwindcss/vite**: Tailwind CSS integration for Vite
- **TypeScript Types**: Type definitions for better IDE support

### Why These Technologies?

- **React 19**: Latest features including improved hooks and concurrent rendering
- **Vite**: Lightning-fast HMR (Hot Module Replacement) for development
- **Tailwind CSS 4**: Modern CSS with the new oxide engine for better performance
- **Motion**: Declarative animations with excellent React integration
- **React Router 7**: File-based routing and improved data loading

---

## Project Structure

```
/home/engine/project/
├── public/                      # Static assets
│   ├── images/                  # Image files
│   │   ├── Ellipse.png         # Decorative circular element
│   │   ├── Le1.png, Le2.png    # Logo elements
│   │   ├── P1.png, p2.png, p3.png  # Pizza product images
│   │   ├── Pizza.png           # Main pizza icon
│   │   ├── Pizza2-4.png        # Additional pizza images
│   │   ├── dotline1-2.png      # Decorative dotted lines
│   │   ├── girl.png, man.png   # Testimonial avatars
│   │   └── image1.png          # Hero/banner image
│   └── vite.svg                # Vite logo
│
├── src/                         # Source code
│   ├── assets/                 # Additional assets (if any)
│   │
│   ├── components/             # React components
│   │   ├── common/            # Reusable components
│   │   │   ├── barelement.jsx      # Bar/divider element
│   │   │   ├── Circle.jsx          # Decorative circle component
│   │   │   ├── Combocard.jsx       # Combo deal card
│   │   │   └── PizzaCard.jsx       # Pizza item card
│   │   │
│   │   ├── layout/            # Layout components
│   │   │   ├── Footer.jsx          # Site footer
│   │   │   ├── Header.jsx          # Hero header
│   │   │   └── NavBar.jsx          # Navigation bar
│   │   │
│   │   └── sections/          # Page sections
│   │       ├── Connect.jsx         # Newsletter subscription
│   │       ├── CustomerReviews.jsx # Customer reviews display
│   │       ├── HeroSection.jsx     # Hero landing section
│   │       ├── PizzaMenu.jsx       # Pizza menu carousel
│   │       ├── SpecialCombo.jsx    # Special offers section
│   │       └── Testimonial.jsx     # Testimonial component
│   │
│   ├── pages/                  # Page components
│   │   ├── auth/              # Authentication pages
│   │   │   ├── LogIn.jsx          # Login page (placeholder)
│   │   │   └── SignUp.jsx         # Signup page (placeholder)
│   │   ├── Foods.jsx              # Foods page (placeholder)
│   │   ├── Home.jsx               # Main homepage
│   │   ├── Offers.jsx             # Offers page (placeholder)
│   │   ├── Restaurant.jsx         # Restaurant page (placeholder)
│   │   └── Services.jsx           # Services page (placeholder)
│   │
│   ├── App.jsx                 # Main app component with router
│   ├── main.jsx                # Application entry point
│   └── index.css               # Global styles (Tailwind imports)
│
├── .gitignore                  # Git ignore rules
├── eslint.config.js            # ESLint configuration
├── index.html                  # HTML entry point
├── package.json                # Project dependencies and scripts
├── vite.config.js              # Vite configuration
├── README.md                   # Basic project info
└── DOCUMENTATION.md            # This file
```

### Directory Explanations

#### `/public/images/`
Contains all static image assets used throughout the application. Images are referenced directly in components using absolute paths (e.g., `/images/P1.png`).

#### `/src/components/common/`
Reusable UI components that can be used across multiple pages:
- **PizzaCard.jsx**: Displays individual pizza items with image, price, rating, and CTA
- **Combocard.jsx**: Shows combo deals with multiple pizza options
- **Circle.jsx**: Decorative circular element for visual interest
- **barelement.jsx**: Simple bar/divider element

#### `/src/components/layout/`
Structural components that define the overall page layout:
- **NavBar.jsx**: Sticky navigation with mobile hamburger menu
- **Header.jsx**: Hero header with main messaging
- **Footer.jsx**: Site footer with links and contact info

#### `/src/components/sections/`
Major sections that compose the homepage:
- **HeroSection.jsx**: Landing area wrapper
- **SpecialCombo.jsx**: Featured combo deals
- **PizzaMenu.jsx**: Main menu with pizza cards
- **Testimonial.jsx**: Customer testimonial component
- **CustomerReviews.jsx**: Reviews section
- **Connect.jsx**: Newsletter signup form

#### `/src/pages/`
Top-level page components corresponding to routes:
- **Home.jsx**: Main homepage (fully implemented)
- Other pages: Placeholder components for future development

---

## Getting Started

### Prerequisites

- **Node.js**: v18.0.0 or higher
- **npm**: v9.0.0 or higher (or yarn/pnpm)
- **Git**: For version control

### Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd project
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start development server**:
   ```bash
   npm run dev
   ```

4. **Open in browser**:
   Navigate to `http://localhost:5173` (or the port shown in terminal)

### Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server with hot reload |
| `npm run build` | Build production-ready bundle |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint to check code quality |

### Environment Setup

The project uses environment variables for configuration:

- **VITE_BASE_PATH**: Base path for deployment (default: `/Pizza-web`)

To customize, create a `.env` file:
```bash
VITE_BASE_PATH=/your-custom-path
```

---

## Component Architecture

### Design Philosophy

The project follows a **component-based architecture** with clear separation of concerns:

1. **Atomic Design**: Components are organized from simple to complex
2. **Composition**: Pages are composed of reusable sections
3. **Single Responsibility**: Each component has one clear purpose
4. **Props-driven**: Components receive data via props for flexibility

### Component Hierarchy

```
App
└── Router
    └── Home
        ├── Navbar (sticky navigation)
        ├── HeroSection
        │   └── Header
        ├── SpecialCombo
        │   └── Combocard (multiple instances)
        ├── Connect (newsletter)
        ├── PizzaMenu
        │   ├── PizzaCard (multiple instances)
        │   └── Testimonial
        └── Footer
```

### Key Components Deep Dive

#### NavBar Component

**Location**: `/src/components/layout/NavBar.jsx`

**Purpose**: Provides site-wide navigation with responsive mobile menu

**Features**:
- Sticky positioning (`position: sticky`)
- Animated mobile drawer using Motion
- Active route highlighting with React Router
- Shopping bag icon for cart
- Login CTA button

**Props**: None (uses internal state)

**State**:
- `isMenuOpen`: Boolean controlling mobile menu visibility

**Key Code Pattern**:
```jsx
const [isMenuOpen, setIsMenuOpen] = useState(false);

<AnimatePresence>
  {isMenuOpen && (
    <motion.div
      initial={{ height: 0, opacity: 0 }}
      animate={{ height: "auto", opacity: 1 }}
      exit={{ height: 0, opacity: 0 }}
    >
      {/* Mobile menu items */}
    </motion.div>
  )}
</AnimatePresence>
```

#### PizzaCard Component

**Location**: `/src/components/common/PizzaCard.jsx`

**Purpose**: Displays individual pizza items in a card format

**Props**:
- `image`: Path to pizza image
- `price`: Price in rupees
- `title`: Pizza name
- `description`: Brief description

**Features**:
- Hover scale effect
- 5-star rating display
- Arrow CTA button
- Responsive image sizing

**Usage Example**:
```jsx
<PizzaCard
  image="/images/P1.png"
  price="200"
  title="Small Pizza"
  description="Delicious pizza with fresh ingredients"
/>
```

#### PizzaMenu Component

**Location**: `/src/components/sections/PizzaMenu.jsx`

**Purpose**: Main menu section with multiple pizza cards

**Features**:
- Decorative background elements
- Responsive grid layout
- Integrated testimonial section
- Absolute positioned decorative pizzas

**Styling Pattern**:
```jsx
<div className="absolute opacity-20 top-[40%] w-24 rotate-[-20deg]">
  <img src="./images/Pizza.png" alt="Pizza Decor" />
</div>
```

#### SpecialCombo Component

**Location**: `/src/components/sections/SpecialCombo.jsx`

**Purpose**: Showcases special combo deals

**Features**:
- Multiple combo cards (S, M, L sizes)
- Promotional pricing
- Visual hierarchy

#### Connect Component

**Location**: `/src/components/sections/Connect.jsx`

**Purpose**: Newsletter subscription section

**Features**:
- Email input field
- Submit button
- Marketing copy

---

## Styling Guide

### Tailwind CSS Setup

The project uses **Tailwind CSS 4** with the new oxide engine via the `@tailwindcss/vite` plugin.

**Configuration**:
```js
// vite.config.js
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
})
```

**Global Styles**:
```css
/* src/index.css */
@import "tailwindcss";
```

### Color Palette

| Color | Tailwind Class | Usage |
|-------|---------------|-------|
| Yellow | `yellow-400`, `yellow-500` | Primary CTA, accents |
| Orange | `orange-500`, `orange-600` | Secondary CTA, highlights |
| Black | `black`, `neutral-950` | Background, text |
| White | `white` | Text on dark backgrounds |
| Gray | `gray-400`, `gray-600`, `zinc-100` | Borders, secondary text |

### Typography

- **Headings**: Large, bold font sizes (4xl-6xl)
- **Body**: Medium sizes (sm-base)
- **Font Weight**: Semibold for emphasis, medium for body

### Responsive Breakpoints

Tailwind's default breakpoints:
- `sm`: 640px (mobile landscape)
- `md`: 768px (tablet)
- `lg`: 1024px (desktop)
- `xl`: 1280px (large desktop)

**Usage Pattern**:
```jsx
className="text-2xl md:text-4xl lg:text-6xl"
```

### Common Styling Patterns

#### Card Hover Effect
```jsx
className="hover:shadow-xl transition duration-300 hover:scale-105"
```

#### Gradient Background
```jsx
className="bg-gradient-to-r from-yellow-400 to-orange-500"
```

#### Centered Content
```jsx
className="flex items-center justify-center"
```

#### Responsive Padding
```jsx
className="px-4 md:px-6 lg:px-10"
```

### Animation with Motion

**Basic Animation**:
```jsx
<motion.div
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.5 }}
>
  Content
</motion.div>
```

**Hover Animation**:
```jsx
<motion.button
  whileHover={{ scale: 1.05 }}
  whileTap={{ scale: 0.95 }}
>
  Click me
</motion.button>
```

**AnimatePresence** (for exit animations):
```jsx
<AnimatePresence>
  {isVisible && (
    <motion.div
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      exit={{ opacity: 0 }}
    >
      Conditional content
    </motion.div>
  )}
</AnimatePresence>
```

---

## Routing

### React Router 7 Setup

**Main Router** (`App.jsx`):
```jsx
import { BrowserRouter as Router, Route, Routes } from 'react-router-dom'

<Router>
  <Routes>
    <Route path="/" element={<Home/>} />
    {/* Additional routes */}
  </Routes>
</Router>
```

### Current Routes

| Path | Component | Status |
|------|-----------|--------|
| `/` | Home | ✅ Fully implemented |
| `/restaurant` | Restaurant | 🚧 Placeholder |
| `/offers` | Offers | 🚧 Placeholder |
| `/foods` | Foods | 🚧 Placeholder |
| `/services` | Services | 🚧 Placeholder |
| `/login` | LogIn | 🚧 Placeholder |
| `/signup` | SignUp | 🚧 Placeholder |
| `/cart` | (Not created) | 🚧 To be implemented |

### Navigation with NavLink

**Active Route Styling**:
```jsx
<NavLink
  to="/offers"
  className={({ isActive }) =>
    `${isActive ? "text-yellow-400 font-bold" : "text-white hover:text-yellow-400"}`
  }
>
  Offers
</NavLink>
```

### Adding New Routes

1. **Create page component** in `/src/pages/`:
   ```jsx
   // src/pages/NewPage.jsx
   const NewPage = () => {
     return <div>New Page Content</div>
   }
   export default NewPage
   ```

2. **Import in App.jsx**:
   ```jsx
   import NewPage from './pages/NewPage'
   ```

3. **Add route**:
   ```jsx
   <Route path="/new-page" element={<NewPage/>} />
   ```

4. **Add navigation link** in NavBar.jsx:
   ```jsx
   { name: "New Page", path: "/new-page" }
   ```

---

## Development Workflow

### Code Organization

1. **Component Naming**: PascalCase (e.g., `PizzaCard.jsx`)
2. **File Structure**: One component per file
3. **Imports Order**:
   - React imports
   - Third-party libraries
   - Local components
   - Assets/styles

**Example**:
```jsx
import React, { useState } from "react";
import { motion } from "motion";
import PizzaCard from "../common/PizzaCard";
```

### Component Creation Template

```jsx
import React from "react";

const ComponentName = ({ prop1, prop2 }) => {
  // State and hooks
  const [state, setState] = useState(null);

  // Event handlers
  const handleClick = () => {
    // Logic
  };

  // Render
  return (
    <div className="container">
      {/* JSX */}
    </div>
  );
};

export default ComponentName;
```

### State Management

Currently uses **React hooks** (useState, useEffect) for local state. For complex state:

**Consider adding**:
- **Context API**: For global state (user auth, cart)
- **Zustand**: Lightweight state management
- **React Query**: Server state management

### Code Quality

**ESLint Configuration**:
- React hooks rules
- React refresh rules
- Modern JavaScript standards

**Running Linter**:
```bash
npm run lint
```

**Auto-fix Issues**:
```bash
npm run lint -- --fix
```

### Git Workflow

1. **Create feature branch**:
   ```bash
   git checkout -b feature/new-feature
   ```

2. **Make changes and commit**:
   ```bash
   git add .
   git commit -m "feat: add new feature"
   ```

3. **Push and create PR**:
   ```bash
   git push origin feature/new-feature
   ```

**Commit Message Convention**:
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `style:` Code style changes
- `refactor:` Code refactoring
- `test:` Test additions
- `chore:` Maintenance tasks

---

## Build and Deployment

### Building for Production

1. **Create production build**:
   ```bash
   npm run build
   ```

2. **Output**: Generated in `/dist` directory

3. **Preview build locally**:
   ```bash
   npm run preview
   ```

### Deployment Options

#### 1. Vercel (Recommended)

**Steps**:
1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel`
3. Follow prompts

**Config** (`vercel.json`):
```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "framework": "vite"
}
```

#### 2. Netlify

**Steps**:
1. Connect repository to Netlify
2. Build command: `npm run build`
3. Publish directory: `dist`

**Config** (`netlify.toml`):
```toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

#### 3. GitHub Pages

**Steps**:
1. Set base path in `vite.config.js`:
   ```js
   base: '/repository-name/'
   ```

2. Install gh-pages: `npm i -D gh-pages`

3. Add scripts to `package.json`:
   ```json
   "predeploy": "npm run build",
   "deploy": "gh-pages -d dist"
   ```

4. Deploy: `npm run deploy`

#### 4. Custom Server (Node.js)

**Serve static files**:
```js
const express = require('express');
const app = express();

app.use(express.static('dist'));
app.get('*', (req, res) => {
  res.sendFile('dist/index.html', { root: '.' });
});

app.listen(3000);
```

### Environment Variables for Production

Create `.env.production`:
```bash
VITE_API_URL=https://api.production.com
VITE_BASE_PATH=/
```

Access in code:
```js
const apiUrl = import.meta.env.VITE_API_URL;
```

### Performance Optimization

**Already Implemented**:
- ✅ Vite's code splitting
- ✅ React 19's concurrent rendering
- ✅ Optimized images in public folder

**Recommendations**:
- Add lazy loading for routes
- Compress images (use WebP format)
- Implement code splitting for large components
- Add service worker for offline support

**Lazy Loading Example**:
```jsx
const LazyComponent = React.lazy(() => import('./Component'));

<Suspense fallback={<div>Loading...</div>}>
  <LazyComponent />
</Suspense>
```

---

## Best Practices

### Component Best Practices

1. **Keep components small**: One responsibility per component
2. **Use destructuring**: Extract props in function signature
3. **Avoid inline functions**: Define handlers outside JSX
4. **Use fragments**: Avoid unnecessary divs
5. **PropTypes or TypeScript**: Add type checking

**Example**:
```jsx
// Good
const Button = ({ onClick, children }) => (
  <button onClick={onClick}>{children}</button>
);

// Avoid
const Button = (props) => (
  <button onClick={() => props.onClick()}>{props.children}</button>
);
```

### State Management Best Practices

1. **Lift state up**: Share state at lowest common ancestor
2. **Avoid prop drilling**: Use Context or state management library
3. **Immutable updates**: Always return new state objects
4. **Use reducers**: For complex state logic

### Performance Best Practices

1. **React.memo**: Prevent unnecessary re-renders
   ```jsx
   export default React.memo(Component);
   ```

2. **useMemo**: Memoize expensive calculations
   ```jsx
   const memoizedValue = useMemo(() => computeExpensiveValue(a, b), [a, b]);
   ```

3. **useCallback**: Memoize functions
   ```jsx
   const memoizedCallback = useCallback(() => {
     doSomething(a, b);
   }, [a, b]);
   ```

4. **Key props**: Always use stable keys in lists

### Accessibility Best Practices

1. **Semantic HTML**: Use proper HTML elements
2. **Alt text**: Describe all images
3. **ARIA labels**: Add labels to interactive elements
4. **Keyboard navigation**: Ensure all features work with keyboard
5. **Color contrast**: Maintain WCAG AA standards

**Example**:
```jsx
<button 
  aria-label="Add to cart"
  onClick={handleAddToCart}
>
  <FaShoppingBag />
</button>
```

### Security Best Practices

1. **Sanitize inputs**: Never trust user input
2. **Avoid dangerouslySetInnerHTML**: Use sparingly
3. **Validate forms**: Client and server-side validation
4. **HTTPS only**: Always use secure connections
5. **Environment variables**: Never commit secrets

---

## Contributing

### Getting Started

1. Fork the repository
2. Clone your fork
3. Create a feature branch
4. Make changes
5. Submit pull request

### Code Standards

- **ES6+**: Use modern JavaScript features
- **Functional components**: No class components
- **Hooks**: Leverage React hooks
- **Consistent formatting**: Follow existing code style
- **Comments**: Add comments for complex logic only

### Pull Request Process

1. **Update documentation**: If adding features
2. **Test thoroughly**: Ensure no regressions
3. **Run linter**: `npm run lint`
4. **Build successfully**: `npm run build`
5. **Write clear PR description**: Explain changes

### Code Review Checklist

- [ ] Code follows project conventions
- [ ] No console.logs left in code
- [ ] Components are properly named
- [ ] Props are documented
- [ ] Responsive design works on all screens
- [ ] Accessibility standards met
- [ ] No unnecessary dependencies added

---

## Troubleshooting

### Common Issues

#### 1. Development Server Not Starting

**Error**: `EADDRINUSE: address already in use`

**Solution**:
```bash
# Find process using port 5173
lsof -i :5173

# Kill process
kill -9 <PID>

# Or use different port
npm run dev -- --port 3000
```

#### 2. Module Not Found Errors

**Error**: `Cannot find module './Component'`

**Solution**:
- Check import path spelling
- Ensure component file exists
- Check file extension (.jsx vs .js)
- Verify export statement

#### 3. Tailwind Styles Not Working

**Solution**:
1. Ensure `@import "tailwindcss"` is in `index.css`
2. Check `@tailwindcss/vite` plugin in `vite.config.js`
3. Restart dev server
4. Clear browser cache

#### 4. Images Not Loading

**Solution**:
- Use absolute paths: `/images/image.png`
- Verify image exists in `public/images/`
- Check file name spelling and case
- Use correct base path in production

#### 5. Router Not Working in Production

**Solution**:
- Add redirect rules for SPA routing
- For Netlify: Add `_redirects` file
  ```
  /*    /index.html   200
  ```
- For Apache: Add `.htaccess`
  ```apache
  RewriteEngine On
  RewriteCond %{DOCUMENT_ROOT}%{REQUEST_URI} -f [OR]
  RewriteCond %{DOCUMENT_ROOT}%{REQUEST_URI} -d
  RewriteRule ^ - [L]
  RewriteRule ^ /index.html [L]
  ```

#### 6. Build Fails

**Error**: `build failed: ...`

**Solution**:
```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install

# Clear Vite cache
rm -rf node_modules/.vite

# Try build again
npm run build
```

### Getting Help

- **GitHub Issues**: Report bugs and feature requests
- **Stack Overflow**: Tag with `reactjs`, `vite`, `tailwindcss`
- **Discord/Slack**: Join React community channels

### Debug Mode

Enable verbose logging:
```bash
# Vite debug mode
DEBUG=vite:* npm run dev

# React DevTools
# Install browser extension: React Developer Tools
```

---

## Additional Resources

### Documentation Links

- [React 19 Docs](https://react.dev)
- [Vite Guide](https://vitejs.dev/guide/)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [React Router](https://reactrouter.com/)
- [Motion Documentation](https://motion.dev/)
- [React Icons](https://react-icons.github.io/react-icons/)

### Learning Resources

- [React Official Tutorial](https://react.dev/learn)
- [Vite Performance Tips](https://vitejs.dev/guide/performance.html)
- [Tailwind Best Practices](https://tailwindcss.com/docs/adding-custom-styles)
- [Web.dev Performance](https://web.dev/performance/)

### Tools

- **VS Code Extensions**:
  - ESLint
  - Prettier
  - Tailwind CSS IntelliSense
  - ES7+ React/Redux/React-Native snippets
  
- **Browser Extensions**:
  - React Developer Tools
  - Redux DevTools (if using Redux)

---

## License

This project is open source and available under the [MIT License](LICENSE).

---

## Contact

**Developer & Designer**  
Email: akashgotur512@gmail.com  
Location: Gadag, India

---

**Last Updated**: 2025  
**Version**: 1.0.0

> Built with ❤️ and attention to detail for an exceptional user experience.
