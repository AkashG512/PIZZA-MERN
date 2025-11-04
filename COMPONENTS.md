# Component Documentation

Complete reference for all components in the OneBite Pizza project.

## Table of Contents

- [Common Components](#common-components)
  - [PizzaCard](#pizzacard)
  - [Combocard](#combocard)
  - [Circle](#circle)
  - [Barelement](#barelement)
- [Layout Components](#layout-components)
  - [NavBar](#navbar)
  - [Header](#header)
  - [Footer](#footer)
- [Section Components](#section-components)
  - [HeroSection](#herosection)
  - [SpecialCombo](#specialcombo)
  - [PizzaMenu](#pizzamenu)
  - [Testimonial](#testimonial)
  - [CustomerReviews](#customerreviews)
  - [Connect](#connect)
- [Page Components](#page-components)
  - [Home](#home)
  - [Placeholder Pages](#placeholder-pages)

---

## Common Components

### PizzaCard

**File**: `/src/components/common/PizzaCard.jsx`

**Purpose**: Displays an individual pizza item with image, price, rating, description, and call-to-action.

#### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `image` | string | Yes | Path to pizza image (e.g., "/images/P1.png") |
| `price` | string/number | Yes | Price in rupees |
| `title` | string | Yes | Pizza name/title |
| `description` | string | Yes | Brief description of the pizza |

#### Features

- Hover scale animation (1.05x)
- Shadow effect on hover
- 5-star rating display (currently hardcoded)
- Rounded card design
- Arrow icon CTA button
- Responsive image sizing

#### Usage Example

```jsx
import PizzaCard from './components/common/PizzaCard';

<PizzaCard
  image="/images/P1.png"
  price="200"
  title="Margherita Pizza"
  description="Classic pizza with fresh mozzarella, tomato sauce, and basil"
/>
```

#### Styling Classes

- Container: `max-w-sm bg-white rounded-2xl shadow-lg hover:shadow-xl hover:scale-105`
- Image: `w-full h-80 object-cover`
- Price: `text-orange-500`
- Title: `text-xl font-semibold text-black`
- Description: `text-sm text-gray-600`

#### Future Enhancements

- [ ] Make rating dynamic (pass as prop)
- [ ] Add "Add to Cart" functionality
- [ ] Implement skeleton loading state
- [ ] Add favorite/wishlist button

---

### Combocard

**File**: `/src/components/common/Combocard.jsx`

**Purpose**: Displays special combo deals with multiple pizzas or meal options.

#### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `size` | string | Yes | Combo size (S, M, L) |
| `originalPrice` | string/number | Yes | Original price before discount |
| `discountPrice` | string/number | Yes | Discounted price |
| `items` | array | Yes | List of items included in combo |
| `image` | string | Yes | Featured combo image |

#### Features

- Highlighted discount badge
- Size indicator
- Item list display
- Call-to-action button
- Promotional styling

#### Usage Example

```jsx
import Combocard from './components/common/Combocard';

<Combocard
  size="M"
  originalPrice="800"
  discountPrice="600"
  items={['Medium Pizza', 'Garlic Bread', 'Coke']}
  image="/images/combo.png"
/>
```

---

### Circle

**File**: `/src/components/common/Circle.jsx`

**Purpose**: Decorative circular element used for visual interest and layout enhancement.

#### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `size` | string | No | Size class (default: "w-32 h-32") |
| `color` | string | No | Background color class |
| `opacity` | string | No | Opacity class (e.g., "opacity-20") |
| `position` | object | No | Positioning styles |

#### Features

- Customizable size and color
- Absolute positioning support
- Opacity control
- Used for background decoration

#### Usage Example

```jsx
import Circle from './components/common/Circle';

<Circle
  size="w-64 h-64"
  color="bg-yellow-400"
  opacity="opacity-10"
  position={{ top: '10%', left: '20%' }}
/>
```

---

### Barelement

**File**: `/src/components/common/barelement.jsx`

**Purpose**: Simple horizontal divider or bar element for visual separation.

#### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `width` | string | No | Width class (default: "w-full") |
| `height` | string | No | Height class (default: "h-1") |
| `color` | string | No | Background color class |

#### Usage Example

```jsx
import Barelement from './components/common/barelement';

<Barelement
  width="w-48"
  height="h-0.5"
  color="bg-gray-400"
/>
```

---

## Layout Components

### NavBar

**File**: `/src/components/layout/NavBar.jsx`

**Purpose**: Main navigation bar with responsive mobile menu, branding, and user actions.

#### State

| State | Type | Default | Description |
|-------|------|---------|-------------|
| `isMenuOpen` | boolean | false | Controls mobile menu visibility |

#### Features

- **Sticky positioning**: Stays at top while scrolling
- **Responsive design**: Hamburger menu on mobile, full menu on desktop
- **Animated mobile drawer**: Smooth slide animation using Motion
- **Active route highlighting**: Yellow highlight for current page
- **Shopping cart icon**: Quick access to cart
- **Login button**: Call-to-action for authentication

#### Menu Items

Defined in `menuItems` array:
```jsx
[
  { name: "Home", path: "/" },
  { name: "Restaurant", path: "/restaurant" },
  { name: "Offers", path: "/offers" },
  { name: "Foods", path: "/foods" },
  { name: "Services", path: "/services" },
]
```

#### Key Methods

- `setIsMenuOpen(boolean)`: Toggle mobile menu visibility

#### Styling

- Background: `bg-neutral-950/98 backdrop-blur-none`
- Height: `h-16`
- Active link: `text-yellow-400 font-bold`
- Inactive link: `text-white hover:text-yellow-400`

#### Animations

Mobile menu animation:
```jsx
<motion.div
  initial={{ height: 0, opacity: 0 }}
  animate={{ height: "auto", opacity: 1 }}
  exit={{ height: 0, opacity: 0 }}
  transition={{ duration: 0.3 }}
>
```

Individual menu items:
```jsx
<motion.div
  initial={{ x: -20, opacity: 0 }}
  animate={{ x: 0, opacity: 1 }}
  transition={{ delay: 0.1 }}
>
```

#### Customization

To add a new menu item:
1. Add to `menuItems` array
2. Create corresponding page component
3. Add route in `App.jsx`

#### Usage

```jsx
import Navbar from './components/layout/NavBar';

<Navbar />
```

No props required - all configuration is internal.

---

### Header

**File**: `/src/components/layout/Header.jsx`

**Purpose**: Hero header section with main messaging, images, and call-to-action.

#### Features

- Large hero image
- Headline and subheadline
- Search functionality
- Location input
- Primary CTA button
- Background decorative elements

#### Typical Structure

```jsx
<header className="relative">
  <div className="hero-image">
    <img src="/images/image1.png" alt="Hero Pizza" />
  </div>
  <div className="hero-content">
    <h1>Welcome to OneBite Pizza</h1>
    <p>Fresh, hot, and delivered to your door</p>
    <button>Order Now</button>
  </div>
</header>
```

#### Styling

- Full-width background
- Centered content
- Responsive text sizing
- Overlay for readability

---

### Footer

**File**: `/src/components/layout/Footer.jsx`

**Purpose**: Site footer with links, contact information, and additional resources.

#### Sections

1. **Brand/Logo**: Company logo and tagline
2. **Quick Links**: Navigation shortcuts
3. **Contact Info**: Address, phone, email
4. **Social Media**: Social platform links
5. **Legal**: Privacy policy, terms of service
6. **Newsletter**: Email signup (optional)

#### Typical Structure

```jsx
<footer className="bg-neutral-950 text-white">
  <div className="container mx-auto">
    <div className="grid grid-cols-1 md:grid-cols-4 gap-8">
      {/* Logo section */}
      {/* Links section */}
      {/* Contact section */}
      {/* Social section */}
    </div>
    <div className="copyright">
      © 2025 OneBite Pizza. All rights reserved.
    </div>
  </div>
</footer>
```

#### Usage

```jsx
import Footer from './components/layout/Footer';

<Footer />
```

---

## Section Components

### HeroSection

**File**: `/src/components/sections/HeroSection.jsx`

**Purpose**: Wrapper component for the hero/landing section of the homepage.

#### Composition

Wraps the `Header` component:
```jsx
import Header from '../layout/Header';

const HeroSection = () => {
  return (
    <div>
      <Header />
    </div>
  );
}
```

#### Usage

```jsx
import HeroSection from './components/sections/HeroSection';

<HeroSection />
```

#### Design Pattern

This is a **composition pattern** - separating the header layout (Header.jsx) from the hero section logic (HeroSection.jsx) for better reusability.

---

### SpecialCombo

**File**: `/src/components/sections/SpecialCombo.jsx`

**Purpose**: Showcases special combo deals and promotional offers.

#### Features

- Grid layout of combo cards
- Size-based pricing (S, M, L)
- Discount badges
- Responsive grid (1 col mobile, 2-3 cols desktop)

#### Typical Structure

```jsx
<section className="special-combos">
  <h2>Special Combo Deals</h2>
  <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
    <Combocard size="S" {...} />
    <Combocard size="M" {...} />
    <Combocard size="L" {...} />
  </div>
</section>
```

#### Usage

```jsx
import SpecialCombo from './components/sections/SpecialCombo';

<SpecialCombo />
```

---

### PizzaMenu

**File**: `/src/components/sections/PizzaMenu.jsx`

**Purpose**: Main pizza menu section displaying available pizzas with decorative elements.

#### Features

- Multiple pizza cards
- Decorative background elements
- Ellipse/circle decorations
- Floating pizza images for visual interest
- Integrated testimonial section
- Responsive layout

#### Structure

```jsx
<div className="relative overflow-hidden">
  <div className="bg-zinc-100 min-h-[800px]">
    {/* Decorative ellipses */}
    <div className="absolute">
      <img src="/images/Ellipse.png" alt="ellipse" />
    </div>
    
    {/* Decorative pizzas */}
    <div className="absolute inset-0">
      <img src="./images/Pizza.png" className="absolute top-[5%]" />
      {/* More decorative pizzas */}
    </div>
    
    {/* Section title */}
    <div className="text-center">
      <h1>PIZZA MENU</h1>
      <h1>THIS IS ALL ABOUT PIZZA</h1>
    </div>
    
    {/* Pizza cards */}
    <div className="flex gap-10">
      <PizzaCard image="/images/P1.png" price="200" title="Small Pizza" />
      <PizzaCard image="/images/p2.png" price="400" title="Medium Pizza" />
      <PizzaCard image="/images/p3.png" price="600" title="Large Pizza" />
    </div>
    
    {/* Testimonial */}
    <Testimonial />
  </div>
</div>
```

#### Pizza Data

Currently hardcoded with 3 pizzas:
- Small Pizza: Rs. 200
- Medium Pizza: Rs. 400
- Large Pizza: Rs. 600

#### Decorative Elements

Multiple pizza images positioned absolutely with:
- Varying opacity (10% - 50%)
- Different rotations
- Strategic positioning for visual balance

#### Responsive Behavior

- Min heights adjust by breakpoint: 800px (mobile), 1000px (tablet), 1400px (desktop)
- Pizza decorations adjust size: `w-16 md:w-20 lg:w-24`
- Grid changes: Single column (mobile) → Row (desktop)

#### Usage

```jsx
import PizzaMenu from './components/sections/PizzaMenu';

<PizzaMenu />
```

---

### Testimonial

**File**: `/src/components/sections/Testimonial.jsx`

**Purpose**: Displays customer testimonials and reviews.

#### Features

- Customer avatar/photo
- Name and location
- Star rating
- Testimonial text
- Quote styling

#### Typical Structure

```jsx
<div className="testimonial">
  <div className="avatar">
    <img src="/images/girl.png" alt="Customer" />
  </div>
  <div className="content">
    <div className="rating">★★★★★</div>
    <p className="quote">"Best pizza in town!"</p>
    <p className="author">- Sarah Johnson</p>
  </div>
</div>
```

#### Usage

```jsx
import Testimonial from './components/sections/Testimonial';

<Testimonial />
```

#### Customization

To add multiple testimonials, consider creating a testimonial data array:
```jsx
const testimonials = [
  {
    name: "Sarah Johnson",
    location: "New York",
    rating: 5,
    text: "Best pizza ever!",
    avatar: "/images/girl.png"
  },
  // More testimonials...
];
```

---

### CustomerReviews

**File**: `/src/components/sections/CustomerReviews.jsx`

**Purpose**: Section for displaying multiple customer reviews.

#### Features

- Grid/carousel of reviews
- Aggregate rating display
- Review count
- Filter/sort options (potential)

#### Usage

```jsx
import CustomerReviews from './components/sections/CustomerReviews';

<CustomerReviews />
```

---

### Connect

**File**: `/src/components/sections/Connect.jsx`

**Purpose**: Newsletter subscription and contact section.

#### Features

- Email input field
- Subscribe button
- Marketing copy
- Privacy notice
- Social media links (optional)

#### Typical Structure

```jsx
<section className="connect bg-yellow-400 py-16">
  <div className="container mx-auto text-center">
    <h2>Stay Connected</h2>
    <p>Subscribe to our newsletter for exclusive deals</p>
    <form className="flex gap-4">
      <input 
        type="email" 
        placeholder="Enter your email"
        className="flex-1"
      />
      <button type="submit">Subscribe</button>
    </form>
  </div>
</section>
```

#### Usage

```jsx
import Connect from './components/sections/Connect';

<Connect />
```

#### Form Handling

To add functionality:
```jsx
const [email, setEmail] = useState('');

const handleSubmit = async (e) => {
  e.preventDefault();
  // API call to subscribe endpoint
  await fetch('/api/subscribe', {
    method: 'POST',
    body: JSON.stringify({ email })
  });
};
```

---

## Page Components

### Home

**File**: `/src/pages/Home.jsx`

**Purpose**: Main landing page composing all sections into a cohesive experience.

#### Composition

```jsx
<div>
  <Navbar />
  <HeroSection />
  <SpecialCombo />
  <Connect />
  <PizzaMenu />
  <Footer />
</div>
```

#### Layout Flow

1. **Navbar**: Sticky navigation
2. **HeroSection**: Hero banner with CTA
3. **SpecialCombo**: Featured deals
4. **Connect**: Newsletter signup
5. **PizzaMenu**: Full menu with testimonial
6. **Footer**: Site footer

#### Usage

```jsx
import Home from './pages/Home';

<Route path="/" element={<Home/>} />
```

#### Customization

To reorder sections, simply rearrange components:
```jsx
<div>
  <Navbar />
  <HeroSection />
  <PizzaMenu />        {/* Moved up */}
  <SpecialCombo />     {/* Moved down */}
  <Connect />
  <Footer />
</div>
```

---

### Placeholder Pages

Currently, these pages contain minimal placeholder content and await implementation:

#### Foods

**File**: `/src/pages/Foods.jsx`

**Route**: `/foods`

**Status**: 🚧 Placeholder

**Planned Features**:
- Food category filters
- Menu items grid
- Search functionality
- Sorting options

#### Offers

**File**: `/src/pages/Offers.jsx`

**Route**: `/offers`

**Status**: 🚧 Placeholder

**Planned Features**:
- Current promotions
- Coupon codes
- Limited-time deals
- Discount calculator

#### Restaurant

**File**: `/src/pages/Restaurant.jsx`

**Route**: `/restaurant`

**Status**: 🚧 Placeholder

**Planned Features**:
- Restaurant locations
- Opening hours
- Facilities info
- Map integration

#### Services

**File**: `/src/pages/Services.jsx`

**Route**: `/services`

**Status**: 🚧 Placeholder

**Planned Features**:
- Delivery options
- Catering services
- Party packages
- Corporate orders

#### LogIn

**File**: `/src/pages/auth/LogIn.jsx`

**Route**: `/login`

**Status**: 🚧 Placeholder

**Planned Features**:
- Email/password login
- Social login (Google, Facebook)
- Remember me option
- Forgot password link

#### SignUp

**File**: `/src/pages/auth/SignUp.jsx`

**Route**: `/signup`

**Status**: 🚧 Placeholder

**Planned Features**:
- Registration form
- Email verification
- Password strength indicator
- Terms acceptance

---

## Component Communication Patterns

### Props Drilling

**Current**: Direct prop passing from parent to child

**Example**:
```jsx
// Parent
<PizzaCard title="Margherita" price="200" />

// Child
const PizzaCard = ({ title, price }) => { ... }
```

### State Lifting

**Pattern**: State managed at lowest common ancestor

**Example**:
```jsx
// Parent component manages cart state
const [cart, setCart] = useState([]);

// Passes down to children
<PizzaCard onAddToCart={(item) => setCart([...cart, item])} />
```

### Context API (Recommended for Future)

For global state like user authentication, cart:

```jsx
// Create context
const CartContext = React.createContext();

// Provider in App.jsx
<CartContext.Provider value={{ cart, addToCart }}>
  <Home />
</CartContext.Provider>

// Consume in any component
const { cart, addToCart } = useContext(CartContext);
```

---

## Component Testing Guide

### Unit Testing Setup

Install testing libraries:
```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom
```

### Example Test: PizzaCard

```jsx
import { render, screen } from '@testing-library/react';
import PizzaCard from './PizzaCard';

describe('PizzaCard', () => {
  it('renders pizza title', () => {
    render(
      <PizzaCard 
        title="Margherita" 
        price="200" 
        image="/test.png"
        description="Test description"
      />
    );
    expect(screen.getByText('Margherita')).toBeInTheDocument();
  });

  it('displays correct price', () => {
    render(<PizzaCard price="200" {...otherProps} />);
    expect(screen.getByText(/Rs. 200/)).toBeInTheDocument();
  });

  it('shows 5 stars', () => {
    const { container } = render(<PizzaCard {...props} />);
    const stars = container.querySelectorAll('.text-yellow-400');
    expect(stars).toHaveLength(5);
  });
});
```

---

## Accessibility Guidelines

### Component Checklist

- [ ] **Semantic HTML**: Use proper elements (button, nav, header)
- [ ] **Alt text**: All images have descriptive alt attributes
- [ ] **ARIA labels**: Interactive elements labeled
- [ ] **Keyboard navigation**: All features accessible via keyboard
- [ ] **Focus indicators**: Visible focus states
- [ ] **Color contrast**: WCAG AA compliance (4.5:1 for text)
- [ ] **Screen reader testing**: Works with NVDA/JAWS

### Example: Accessible Button

```jsx
<button
  aria-label="Add Margherita pizza to cart"
  onClick={handleAddToCart}
  className="focus:ring-2 focus:ring-yellow-400"
>
  <FaShoppingBag aria-hidden="true" />
  <span className="sr-only">Add to cart</span>
</button>
```

---

## Performance Optimization

### Component-Level Optimizations

1. **React.memo** - Prevent re-renders:
```jsx
export default React.memo(PizzaCard);
```

2. **Lazy loading** - Load components on demand:
```jsx
const PizzaMenu = React.lazy(() => import('./sections/PizzaMenu'));
```

3. **Image optimization** - Use WebP format, lazy loading:
```jsx
<img src="/images/pizza.webp" loading="lazy" alt="Pizza" />
```

4. **useMemo** - Memoize calculations:
```jsx
const expensiveValue = useMemo(() => 
  calculateDiscount(price), 
  [price]
);
```

---

## Styling Reference

### Common Tailwind Patterns

```jsx
// Card container
className="bg-white rounded-2xl shadow-lg hover:shadow-xl transition duration-300"

// Button
className="bg-yellow-500 text-black px-6 py-2 rounded-full hover:bg-yellow-600"

// Responsive text
className="text-2xl md:text-4xl lg:text-6xl"

// Flexbox centering
className="flex items-center justify-center"

// Grid layout
className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8"

// Absolute positioning
className="absolute top-0 left-0 w-full h-full"
```

---

**Last Updated**: 2025  
**Maintainer**: OneBite Pizza Development Team

> For questions or contributions, please refer to the main [DOCUMENTATION.md](./DOCUMENTATION.md)
