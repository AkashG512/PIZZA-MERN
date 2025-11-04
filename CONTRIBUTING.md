# Contributing to OneBite Pizza

Thank you for your interest in contributing to OneBite Pizza! This document provides guidelines and instructions for contributing to the project.

## Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [Getting Started](#getting-started)
3. [Development Workflow](#development-workflow)
4. [Coding Standards](#coding-standards)
5. [Commit Guidelines](#commit-guidelines)
6. [Pull Request Process](#pull-request-process)
7. [Issue Guidelines](#issue-guidelines)
8. [Testing](#testing)
9. [Documentation](#documentation)

---

## Code of Conduct

### Our Pledge

We pledge to make participation in our project a harassment-free experience for everyone, regardless of age, body size, disability, ethnicity, gender identity, level of experience, nationality, personal appearance, race, religion, or sexual identity and orientation.

### Our Standards

**Positive behavior includes:**
- Using welcoming and inclusive language
- Being respectful of differing viewpoints
- Gracefully accepting constructive criticism
- Focusing on what is best for the community
- Showing empathy towards other community members

**Unacceptable behavior includes:**
- Trolling, insulting/derogatory comments, and personal attacks
- Public or private harassment
- Publishing others' private information without permission
- Other conduct which could reasonably be considered inappropriate

---

## Getting Started

### Prerequisites

- Node.js 18+ and npm 9+
- Git
- Code editor (VS Code recommended)
- Basic knowledge of React, JavaScript, and Tailwind CSS

### Fork and Clone

1. **Fork the repository** on GitHub
2. **Clone your fork**:
   ```bash
   git clone https://github.com/YOUR_USERNAME/pizza-web.git
   cd pizza-web
   ```

3. **Add upstream remote**:
   ```bash
   git remote add upstream https://github.com/ORIGINAL_OWNER/pizza-web.git
   ```

4. **Install dependencies**:
   ```bash
   npm install
   ```

5. **Start development server**:
   ```bash
   npm run dev
   ```

### Recommended VS Code Extensions

- ESLint
- Prettier - Code formatter
- Tailwind CSS IntelliSense
- ES7+ React/Redux/React-Native snippets
- GitLens
- Auto Rename Tag

---

## Development Workflow

### 1. Create a Branch

Always create a new branch for your work:

```bash
# Sync with upstream
git fetch upstream
git checkout main
git merge upstream/main

# Create feature branch
git checkout -b feature/your-feature-name

# Or for bug fixes
git checkout -b fix/bug-description
```

Branch naming conventions:
- `feature/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation changes
- `refactor/` - Code refactoring
- `test/` - Test additions/changes
- `chore/` - Maintenance tasks

### 2. Make Changes

- Write clean, readable code
- Follow existing code style
- Add comments for complex logic
- Test your changes thoroughly

### 3. Test Your Changes

```bash
# Run linter
npm run lint

# Build the project
npm run build

# Preview build
npm run preview
```

### 4. Commit Changes

```bash
git add .
git commit -m "feat: add pizza filter functionality"
```

See [Commit Guidelines](#commit-guidelines) for commit message format.

### 5. Push and Create PR

```bash
git push origin feature/your-feature-name
```

Then create a Pull Request on GitHub.

---

## Coding Standards

### JavaScript/React

#### General Guidelines

- Use **functional components** with hooks (no class components)
- Use **ES6+** syntax (arrow functions, destructuring, spread operator)
- Keep components **small and focused**
- Extract reusable logic into **custom hooks**
- Use **meaningful variable names**

#### Component Structure

```jsx
// 1. Imports
import React, { useState, useEffect } from 'react';
import { motion } from 'motion';
import ComponentName from './ComponentName';

// 2. Component definition
const MyComponent = ({ prop1, prop2 }) => {
  // 3. State declarations
  const [state, setState] = useState(initialValue);

  // 4. Effects
  useEffect(() => {
    // Effect logic
  }, [dependencies]);

  // 5. Event handlers
  const handleClick = () => {
    // Handler logic
  };

  // 6. Helper functions
  const calculateValue = () => {
    // Logic
  };

  // 7. Render
  return (
    <div className="container">
      {/* JSX */}
    </div>
  );
};

// 8. PropTypes or default props (optional)
MyComponent.defaultProps = {
  prop2: 'default value'
};

// 9. Export
export default MyComponent;
```

#### Props Destructuring

```jsx
// Good
const MyComponent = ({ title, price, onAction }) => {
  return <div>{title}</div>;
};

// Avoid
const MyComponent = (props) => {
  return <div>{props.title}</div>;
};
```

#### Conditional Rendering

```jsx
// Good - Ternary for simple conditions
{isLoading ? <Spinner /> : <Content />}

// Good - && for single condition
{error && <ErrorMessage />}

// Good - Early return for complex conditions
if (isLoading) return <Spinner />;
if (error) return <ErrorMessage />;
return <Content />;
```

#### Avoid Inline Functions in JSX

```jsx
// Bad
<button onClick={() => handleClick(id)}>Click</button>

// Good
const handleButtonClick = () => handleClick(id);
<button onClick={handleButtonClick}>Click</button>

// Or use useCallback for optimization
const handleButtonClick = useCallback(
  () => handleClick(id),
  [id]
);
```

### Tailwind CSS

#### Class Order

Follow this order for Tailwind classes:
1. Layout (display, position, float)
2. Box model (width, height, margin, padding)
3. Typography (font, text)
4. Visual (background, border, shadow)
5. Misc (cursor, transition, animation)

```jsx
// Example
className="flex items-center w-full p-4 text-lg font-bold bg-white border rounded-lg shadow-md hover:shadow-xl transition duration-300"
```

#### Responsive Classes

Mobile-first approach:

```jsx
className="text-sm md:text-base lg:text-lg"
```

#### Extract Repeated Patterns

For frequently used class combinations, create reusable components:

```jsx
// components/common/Button.jsx
const Button = ({ variant = 'primary', children, ...props }) => {
  const baseClasses = "px-6 py-2 rounded-full font-medium transition duration-200";
  const variants = {
    primary: "bg-yellow-500 text-black hover:bg-yellow-600",
    secondary: "bg-gray-200 text-gray-800 hover:bg-gray-300",
  };
  
  return (
    <button className={`${baseClasses} ${variants[variant]}`} {...props}>
      {children}
    </button>
  );
};
```

### File Organization

```
src/
├── components/
│   ├── common/         # Reusable components
│   ├── layout/         # Layout components
│   └── sections/       # Page sections
├── pages/              # Page components
├── hooks/              # Custom hooks
├── utils/              # Utility functions
├── services/           # API services
├── constants/          # Constants
└── assets/             # Images, fonts, etc.
```

### Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Components | PascalCase | `PizzaCard.jsx` |
| Hooks | camelCase with 'use' prefix | `useCart.js` |
| Utils | camelCase | `formatPrice.js` |
| Constants | UPPER_SNAKE_CASE | `API_BASE_URL` |
| Variables | camelCase | `pizzaList` |

---

## Commit Guidelines

We follow **Conventional Commits** specification.

### Commit Message Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- **feat**: New feature
- **fix**: Bug fix
- **docs**: Documentation changes
- **style**: Code style changes (formatting, semicolons, etc.)
- **refactor**: Code refactoring
- **test**: Adding or updating tests
- **chore**: Maintenance tasks (dependencies, build config)
- **perf**: Performance improvements

### Examples

```bash
# Simple commit
feat: add pizza filter by category

# With scope
feat(menu): add pizza filter by category

# With body
fix: correct price calculation in cart

The total was not including tax correctly. This fix ensures
the tax is calculated based on subtotal before discount.

# With breaking change
feat!: change API response structure

BREAKING CHANGE: The pizza API now returns data in a nested structure.
Update all components using the old format.

# Multiple changes
feat: add search functionality
- Add search input component
- Implement debounced search
- Add search results page
```

### Commit Best Practices

- Use present tense ("add feature" not "added feature")
- Use imperative mood ("move cursor" not "moves cursor")
- Keep first line under 72 characters
- Reference issues: `fix: resolve cart bug (fixes #123)`
- Group related changes
- Commit often with meaningful messages

---

## Pull Request Process

### Before Submitting

- [ ] Code follows project style guidelines
- [ ] All tests pass
- [ ] Lint checks pass: `npm run lint`
- [ ] Build succeeds: `npm run build`
- [ ] Self-review completed
- [ ] Documentation updated (if needed)
- [ ] No console.logs or debug code left

### PR Title Format

Follow same format as commit messages:

```
feat: add user authentication
fix: resolve mobile menu animation bug
docs: update API documentation
```

### PR Description Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Changes Made
- Change 1
- Change 2
- Change 3

## Screenshots (if applicable)
Before: [image]
After: [image]

## Testing
How did you test this?

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex code
- [ ] Documentation updated
- [ ] No new warnings
- [ ] Tests added/updated

## Related Issues
Closes #123
Related to #456
```

### Review Process

1. **Automated checks** run (linting, build)
2. **Code review** by maintainers
3. **Feedback** addressed
4. **Approval** and merge

### After PR is Merged

```bash
# Switch to main branch
git checkout main

# Pull latest changes
git pull upstream main

# Delete feature branch
git branch -d feature/your-feature-name
git push origin --delete feature/your-feature-name
```

---

## Issue Guidelines

### Creating Issues

#### Bug Report Template

```markdown
**Describe the bug**
A clear description of the bug

**To Reproduce**
Steps to reproduce:
1. Go to '...'
2. Click on '...'
3. See error

**Expected behavior**
What you expected to happen

**Screenshots**
If applicable, add screenshots

**Environment:**
- Browser: [e.g., Chrome 120]
- OS: [e.g., Windows 11]
- Device: [e.g., Desktop]

**Additional context**
Any other information
```

#### Feature Request Template

```markdown
**Is your feature request related to a problem?**
Describe the problem

**Describe the solution you'd like**
Clear description of what you want to happen

**Describe alternatives you've considered**
Alternative solutions or features

**Additional context**
Mockups, examples, etc.
```

### Issue Labels

- `bug` - Something isn't working
- `enhancement` - New feature or request
- `documentation` - Documentation improvements
- `good first issue` - Good for newcomers
- `help wanted` - Extra attention needed
- `question` - Further information requested
- `wontfix` - This will not be worked on

---

## Testing

### Manual Testing

Before submitting PR, test:

1. **Functionality**: Feature works as intended
2. **Edge cases**: Handle empty states, errors, etc.
3. **Responsiveness**: Works on mobile, tablet, desktop
4. **Browser compatibility**: Test on major browsers
5. **Accessibility**: Keyboard navigation, screen readers

### Testing Checklist

- [ ] Feature works on Chrome
- [ ] Feature works on Firefox
- [ ] Feature works on Safari
- [ ] Mobile responsive (375px, 768px, 1024px, 1920px)
- [ ] No console errors
- [ ] Loading states handled
- [ ] Error states handled
- [ ] Empty states handled

### Unit Testing (Future)

When unit tests are added:

```bash
npm run test
npm run test:watch
npm run test:coverage
```

---

## Documentation

### When to Update Documentation

Update docs when:
- Adding new features
- Changing existing functionality
- Adding new components
- Modifying API endpoints
- Changing configuration

### Documentation Files

- **README.md**: Project overview and quick start
- **DOCUMENTATION.md**: Complete project documentation
- **COMPONENTS.md**: Component API reference
- **API.md**: API integration guide
- **DEPLOYMENT.md**: Deployment instructions
- **CONTRIBUTING.md**: This file

### Code Comments

Add comments for:
- Complex algorithms
- Non-obvious logic
- Workarounds or hacks
- TODO items (with issue reference)

```jsx
// Calculate discount with tiered pricing
// TODO: Move this to a utility function (#123)
const discount = price > 1000 ? 0.20 : price > 500 ? 0.10 : 0;

/**
 * Validates pizza customization options
 * @param {Object} options - Customization options
 * @param {string[]} options.toppings - Selected toppings
 * @param {string} options.size - Pizza size
 * @returns {boolean} Whether options are valid
 */
const validateOptions = (options) => {
  // Validation logic
};
```

---

## Recognition

Contributors will be recognized in:
- GitHub contributors page
- Project README (for significant contributions)
- Release notes

---

## Questions?

- **General questions**: Open a GitHub Discussion
- **Bug reports**: Create an Issue
- **Security issues**: Email akashgotur512@gmail.com

---

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

Thank you for contributing to OneBite Pizza! 🍕

Your efforts help make this project better for everyone.
