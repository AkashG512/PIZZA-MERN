# 🍕 OneBite Pizza

<div align="center">

A modern, responsive single-page application for a pizza delivery service built with **React 19**, **Vite**, and **Tailwind CSS 4**.

[![React](https://img.shields.io/badge/React-19.1.0-61DAFB?style=flat&logo=react)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-6.3.1-646CFF?style=flat&logo=vite)](https://vitejs.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.1.4-38B2AC?style=flat&logo=tailwind-css)](https://tailwindcss.com)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[Live Demo](#) • [Documentation](./DOCUMENTATION.md) • [Contributing](./CONTRIBUTING.md)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Quick Start](#-quick-start)
- [Project Structure](#-project-structure)
- [Documentation](#-documentation)
- [Scripts](#-scripts)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)

---

## 🎯 Overview

OneBite Pizza is a feature-rich, production-ready web application showcasing best practices in modern frontend development. Built with the latest technologies, it delivers a smooth, responsive user experience with animated components, intuitive navigation, and a beautiful design.

### Key Highlights

- 🚀 **Lightning Fast**: Built with Vite for instant HMR and optimized builds
- 📱 **Fully Responsive**: Mobile-first design that works on all devices
- 🎨 **Modern UI**: Smooth animations with Motion (Framer Motion)
- ♿ **Accessible**: WCAG compliant with semantic HTML and ARIA labels
- 🧩 **Component-Based**: Modular, reusable components
- 🎭 **Type-Safe**: ESLint configured for code quality
- 📦 **Production Ready**: Optimized bundle with code splitting

---

## ✨ Features

### 🏠 Homepage Sections

- **Hero Section**: Eye-catching landing area with compelling CTAs
- **Special Combos**: Promotional deals with size variations (S, M, L)
- **Pizza Menu**: Animated menu with detailed pizza cards
- **Newsletter**: Email subscription for marketing campaigns
- **Testimonials**: Customer reviews for social proof
- **Footer**: Comprehensive site links and contact information

### 🎯 User Experience

- **Animated Navigation**: Sticky navbar with smooth mobile drawer
- **Interactive Cards**: Hover effects and scale animations
- **Loading States**: Smooth transitions between views
- **Responsive Images**: Optimized for all screen sizes
- **Icon Library**: React Icons for consistent iconography

### 🛠️ Developer Features

- **Hot Module Replacement**: Instant updates during development
- **ESLint Integration**: Code quality enforcement
- **Modern JavaScript**: ES6+ syntax with React 19 features
- **CSS Framework**: Tailwind CSS 4 with the new oxide engine
- **Routing**: React Router 7 for seamless navigation

---

## 🛠️ Tech Stack

### Core Technologies

| Technology | Version | Purpose |
|------------|---------|---------|
| [React](https://react.dev) | 19.1.0 | UI library with latest features |
| [Vite](https://vitejs.dev) | 6.3.1 | Build tool and dev server |
| [Tailwind CSS](https://tailwindcss.com) | 4.1.4 | Utility-first CSS framework |
| [React Router](https://reactrouter.com) | 7.5.2 | Client-side routing |
| [Motion](https://motion.dev) | 12.9.1 | Animation library |
| [React Icons](https://react-icons.github.io) | 5.5.0 | Icon components |

### Development Tools

- **ESLint**: Code linting and quality checks
- **@vitejs/plugin-react**: React Fast Refresh support
- **@tailwindcss/vite**: Tailwind CSS integration

---

## 🚀 Quick Start

### Prerequisites

- **Node.js**: v18.0.0 or higher
- **npm**: v9.0.0 or higher (or yarn/pnpm)

### Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd pizza-web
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
   ```
   http://localhost:5173
   ```

### Build for Production

```bash
# Create production build
npm run build

# Preview production build
npm run preview
```

---

## 📁 Project Structure

```
pizza-web/
├── public/                    # Static assets
│   ├── images/               # Image files
│   └── vite.svg              # Favicon
├── src/
│   ├── components/
│   │   ├── common/           # Reusable components
│   │   │   ├── PizzaCard.jsx
│   │   │   ├── Combocard.jsx
│   │   │   ├── Circle.jsx
│   │   │   └── barelement.jsx
│   │   ├── layout/           # Layout components
│   │   │   ├── NavBar.jsx
│   │   │   ├── Header.jsx
│   │   │   └── Footer.jsx
│   │   └── sections/         # Page sections
│   │       ├── HeroSection.jsx
│   │       ├── SpecialCombo.jsx
│   │       ├── PizzaMenu.jsx
│   │       ├── Connect.jsx
│   │       ├── Testimonial.jsx
│   │       └── CustomerReviews.jsx
│   ├── pages/                # Page components
│   │   ├── Home.jsx
│   │   ├── auth/             # Auth pages
│   │   └── ...               # Other pages
│   ├── App.jsx               # Main app component
│   ├── main.jsx              # Entry point
│   └── index.css             # Global styles
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
├── vite.config.js
└── Documentation files        # See below
```

---

## 📚 Documentation

Comprehensive documentation is available in the following files:

| Document | Description |
|----------|-------------|
| [**DOCUMENTATION.md**](./DOCUMENTATION.md) | Complete project documentation including setup, architecture, and best practices |
| [**COMPONENTS.md**](./COMPONENTS.md) | Detailed component API reference with props, usage examples, and patterns |
| [**API.md**](./API.md) | API integration guide with endpoints, data models, and implementation examples |
| [**DEPLOYMENT.md**](./DEPLOYMENT.md) | Step-by-step deployment instructions for various platforms (Vercel, Netlify, AWS, etc.) |
| [**CONTRIBUTING.md**](./CONTRIBUTING.md) | Guidelines for contributing to the project |

### Quick Links

- **Getting Started**: [DOCUMENTATION.md#getting-started](./DOCUMENTATION.md#getting-started)
- **Component Guide**: [COMPONENTS.md](./COMPONENTS.md)
- **API Integration**: [API.md#implementation-guide](./API.md#implementation-guide)
- **Deploy to Vercel**: [DEPLOYMENT.md#vercel](./DEPLOYMENT.md#vercel)
- **Contributing**: [CONTRIBUTING.md](./CONTRIBUTING.md)

---

## 📜 Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server with HMR |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint to check code quality |

---

## 🎨 Design Principles

### Layout & Structure

- **Mobile-First**: Designed for mobile, enhanced for desktop
- **Consistent Spacing**: Using Tailwind's spacing scale
- **Grid & Flexbox**: Modern layout techniques
- **Semantic HTML**: Proper HTML5 elements for accessibility

### Color Palette

| Color | Usage | Tailwind Class |
|-------|-------|---------------|
| Yellow | Primary CTA, accents | `yellow-400`, `yellow-500` |
| Orange | Secondary CTA | `orange-500`, `orange-600` |
| Black | Background, text | `black`, `neutral-950` |
| White | Text, cards | `white` |
| Gray | Secondary text, borders | `gray-400`, `gray-600` |

### Typography

- **Headings**: Large, bold (4xl-6xl)
- **Body**: Readable sizes (sm-base)
- **Hierarchy**: Clear visual hierarchy

### Responsive Breakpoints

- **Mobile**: < 640px
- **Tablet**: 640px - 1024px
- **Desktop**: > 1024px

---

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](./CONTRIBUTING.md) for details.

### Quick Contribution Steps

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'feat: add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

### Development Guidelines

- Follow existing code style
- Write meaningful commit messages (Conventional Commits)
- Test on multiple devices/browsers
- Update documentation as needed
- Add comments for complex logic

---

## 🔮 Future Enhancements

- [ ] **Backend Integration**: Connect to REST API for dynamic content
- [ ] **Authentication**: User login/signup with JWT
- [ ] **Shopping Cart**: Add to cart functionality with state management
- [ ] **Payment Integration**: Stripe/PayPal checkout
- [ ] **Order Tracking**: Real-time order status updates
- [ ] **User Dashboard**: Order history, favorites, profile management
- [ ] **Dark Mode**: Theme toggle with persistent preference
- [ ] **Multi-language**: i18n support
- [ ] **Progressive Web App**: Offline support with service workers
- [ ] **Admin Panel**: Content management system
- [ ] **Analytics**: Google Analytics integration
- [ ] **Testing**: Unit and integration tests with Vitest

---

## 🚀 Deployment

The app is ready to deploy to various platforms:

- **[Vercel](https://vercel.com)** (Recommended) - See [DEPLOYMENT.md#vercel](./DEPLOYMENT.md#vercel)
- **[Netlify](https://netlify.com)** - See [DEPLOYMENT.md#netlify](./DEPLOYMENT.md#netlify)
- **[GitHub Pages](https://pages.github.com)** - See [DEPLOYMENT.md#github-pages](./DEPLOYMENT.md#github-pages)
- **[AWS S3 + CloudFront](https://aws.amazon.com)** - See [DEPLOYMENT.md#aws-s3--cloudfront](./DEPLOYMENT.md#aws-s3--cloudfront)
- **[Docker](https://www.docker.com)** - See [DEPLOYMENT.md#docker](./DEPLOYMENT.md#docker)

For detailed deployment instructions, see [DEPLOYMENT.md](./DEPLOYMENT.md).

---

## 📊 Performance

### Lighthouse Scores (Target)

- **Performance**: 90+
- **Accessibility**: 90+
- **Best Practices**: 90+
- **SEO**: 90+

### Optimizations

- Code splitting with Vite
- Lazy loading for routes
- Optimized images
- Minified CSS and JS
- Tree shaking for unused code

---

## 🔒 Security

- No hardcoded secrets
- Environment variables for sensitive data
- Input validation
- Secure headers configured
- Regular dependency updates

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

### MIT License Summary

- ✅ Commercial use
- ✅ Modification
- ✅ Distribution
- ✅ Private use

---

## 👤 Contact

**Developer & Designer**  
Akash Gotur

- **Email**: akashgotur512@gmail.com
- **Location**: Gadag, India
- **GitHub**: [@yourusername](https://github.com/yourusername)

---

## 🙏 Acknowledgments

- [React Team](https://react.dev) - For the amazing library
- [Vite Team](https://vitejs.dev) - For the blazing fast build tool
- [Tailwind Labs](https://tailwindcss.com) - For the utility-first CSS framework
- [Motion](https://motion.dev) - For smooth animations
- [React Icons](https://react-icons.github.io) - For beautiful icons

---

## 📈 Project Stats

![GitHub stars](https://img.shields.io/github/stars/yourusername/pizza-web?style=social)
![GitHub forks](https://img.shields.io/github/forks/yourusername/pizza-web?style=social)
![GitHub issues](https://img.shields.io/github/issues/yourusername/pizza-web)
![GitHub pull requests](https://img.shields.io/github/issues-pr/yourusername/pizza-web)

---

<div align="center">

**[⬆ Back to Top](#-onebite-pizza)**

Made with ❤️ and React

---

*If you found this project helpful, please consider giving it a ⭐!*

</div>
