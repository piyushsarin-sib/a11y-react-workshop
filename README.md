# ♿ Accessible React Workshop

**Author:** Piyush Sarin · [piyushsarin.pages.dev](https://piyushsarin.pages.dev/) · Workshop at React India 2025

A comprehensive workshop and learning platform focused on building accessible React applications. This project demonstrates common accessibility issues and provides step-by-step solutions for developers to learn and practice accessibility best practices.

## 🎯 Overview

This repository serves as a **basic example of how to structure and architect React applications while considering accessibility from day one**. Rather than retrofitting accessibility features, this project demonstrates how to embed accessibility considerations into your development workflow from the very beginning.

This workshop is designed to teach developers how to build truly accessible web applications using React. Through hands-on examples, interactive demos, and real-world scenarios, participants learn to identify and fix accessibility barriers that prevent users with disabilities from effectively using web applications.

## 📺 Reference Video

Learn more about accessibility-first development in this comprehensive video tutorial:
**[Accessibility from Day One: React Development Done Right](https://www.youtube.com/watch?v=oAhUoBAtgxM)**

### Key Features

- **Interactive Learning**: Hands-on exercises with before/after comparisons
- **Real-world Scenarios**: E-commerce example with intentional accessibility issues
- **Comprehensive Coverage**: From basic ARIA attributes to complex focus management
- **Modern Tooling**: Built with React 19, Vite, and Tailwind CSS
- **Strict Linting**: Zero-tolerance accessibility linting with jsx-a11y
- **Production Ready**: Error boundaries, performance optimization, and SEO
- **Advanced Focus Management**: Improved focus traps with dynamic element detection
- **Accessible Grid Patterns**: Adobe spec-compliant card grids with dual navigation (Tab + Arrow keys)
- **Enhanced Modal UX**: Streamlined checkout and cart interactions

## 🚀 Quick Start

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/piyushsarin-sib/a11y-react-workshop.git
cd a11y-react-workshop

# Install dependencies
npm install
# or
yarn install

# Start the development server
npm start
# or
yarn start
```

The application will be available at `http://localhost:3009`

## 🏗️ Architecture Philosophy: Accessibility from Day One

This project demonstrates a **fundamental architectural approach**: building accessibility into your React application from the ground up, rather than adding it as an afterthought. Here's how this philosophy is implemented:

### Core Architectural Principles

1. **Accessibility-First Components**: Every component in `/src/components/common/` is built with ARIA attributes, proper semantic HTML, and keyboard navigation as primary concerns.

2. **Structured Navigation Patterns**: The `/src/lib/interactions/` directory contains reusable patterns for keyboard navigation, focus management, and selection states that can be applied consistently across your application.

3. **Semantic Information Architecture**: Components are organized by function and accessibility patterns, making it easy for developers to find and reuse accessible implementations.

4. **Progressive Enhancement**: Basic functionality works without JavaScript, with enhanced interactions layered on top using proper ARIA live regions and state management.

5. **Consistent Design System**: All components use design tokens and consistent styling approaches that maintain accessibility standards across color contrast, spacing, and typography.

### Why This Matters

Building accessibility into your architecture from day one means:
- **Lower Technical Debt**: No need to retrofit accessibility features later
- **Consistent User Experience**: All users get the same quality of interaction
- **Faster Development**: Reusable accessible patterns speed up feature development
- **Compliance by Design**: WCAG guidelines are met naturally, not forced

## 📁 Project Structure

```
accessible-react-workshop/
├── 📁 docs/                          # Documentation
│   └── ACCESSIBILITY_LINTING.md      # Accessibility linting guide
├── 📁 public/                        # Static assets
│   ├── accessibility.png             # App icon
│   ├── *.jpeg                        # Workshop images
│   └── _redirects                    # Vercel redirects
├── 📁 src/                           # Source code
│   ├── 📁 assets/                    # Static assets
│   │   └── react.svg                 # React logo
│   ├── 📁 components/                # React components
│   │   ├── 📁 common/                # Reusable UI components
│   │   │   ├── 📁 Badge/             # Badge component
│   │   │   ├── 📁 Breadcrumbs/       # Navigation breadcrumbs
│   │   │   ├── 📁 Button/            # Accessible button component
│   │   │   ├── 📁 Card/              # Card layout component
│   │   │   ├── 📁 Carousel/          # Accessible carousel
│   │   │   ├── 📁 Checkbox/          # Form checkbox component
│   │   │   ├── 📁 FormGroup/         # Form wrapper with accessibility
│   │   │   ├── 📁 Icon/              # Icon component
│   │   │   ├── 📁 Input/             # Accessible input component
│   │   │   ├── 📁 Link/              # Accessible link component
│   │   │   ├── 📁 Modal/             # Accessible modal with focus management
│   │   │   ├── 📁 Panel/             # Content panel component
│   │   │   ├── 📁 QuantitySelector/  # Quantity input component
│   │   │   ├── 📁 Radio/             # Radio button component
│   │   │   ├── 📁 RadioGroup/        # Radio group component
│   │   │   ├── 📁 Rating/            # Star rating component
│   │   │   ├── 📁 Select/            # Dropdown select component
│   │   │   └── 📁 Toast/             # Notification toast component
│   │   ├── 📁 features/              # Feature-specific components
│   │   │   ├── 📁 AccessibilityBanner/ # Accessibility info banner
│   │   │   ├── 📁 AccessibilityCarousel/ # Accessibility info carousel
│   │   │   ├── 📁 AddToCart/         # Add to cart functionality
│   │   │   ├── 📁 Cart/              # Shopping cart components
│   │   │   ├── 📁 OrderConfirmation/ # Order confirmation flow
│   │   │   ├── 📁 Product/           # Product display components
│   │   │   ├── 📁 ProductList/       # Product listing with accessible grid
│   │   │   └── 📁 SearchAndFilter/   # Search and filtering
│   │   ├── 📁 layout/                # Layout components
│   │   │   ├── 📁 Footer/            # Site footer
│   │   │   ├── 📁 Header/            # Site header with navigation
│   │   │   └── 📁 Layout/            # Main layout wrapper
│   │   ├── Footer.jsx                # Legacy footer (deprecated)
│   │   ├── Header.css                # Header styles
│   │   ├── Header.jsx                # Legacy header (deprecated)
│   │   └── Layout.jsx                # Legacy layout (deprecated)
│   ├── 📁 context/                   # React Context providers
│   │   ├── CartContext.js            # Legacy cart context
│   │   ├── CartContext.jsx           # Main cart context
│   │   ├── CartContextCore.js        # Core cart logic
│   │   └── CartContextCore.jsx       # Core cart context
│   ├── 📁 demos/                     # Interactive demonstrations
│   │   ├── 📁 Overlay/               # Dialog and overlay examples
│   │   │   ├── DialogExample.jsx
│   │   │   └── PopoverDialogExample.jsx
│   │   └── index.js                  # Demo exports
│   ├── 📁 lib/                       # Reusable libraries and utilities
│   │   ├── 📁 Collections/           # Collection management system
│   │   │   ├── 📁 components/        # Modern collection components
│   │   │   │   ├── Item.jsx          # Modern item (metadata only)
│   │   │   │   ├── Section.jsx       # Modern section (metadata only)
│   │   │   │   └── ItemRenderer.jsx  # Component for rendering items/sections
│   │   │   ├── 📁 constants/         # ARIA configuration constants
│   │   │   │   └── aria-config.js    # Grid, menu, tree ARIA patterns
│   │   │   ├── 📁 hooks/
│   │   │   │   └── useCollectionState.js  # Collection state management
│   │   │   ├── 📁 utils/             # Collection utility functions
│   │   │   │   ├── buildCollection.js
│   │   │   │   ├── buildCollectionAriaProps.js
│   │   │   │   ├── buildNodeAriaProps.js
│   │   │   │   └── collectionNavigation.js
│   │   │   └── index.js              # Collection exports
│   │   ├── 📁 interactions/          # Interaction pattern libraries
│   │   │   ├── 📁 expansion/         # Expansion/collapse patterns
│   │   │   │   └── useExpansion.js   # Expansion state management
│   │   │   ├── 📁 keyboard/          # Keyboard navigation patterns
│   │   │   │   ├── 📁 delegates/     # Navigation delegates
│   │   │   │   │   ├── grid2DDelegate.js      # 2D grid navigation
│   │   │   │   │   ├── horizontalDelegate.js  # Horizontal navigation
│   │   │   │   │   ├── linear1DDelegate.js    # Linear navigation
│   │   │   │   │   └── index.js
│   │   │   │   ├── 📁 hooks/
│   │   │   │   │   ├── helpers.js
│   │   │   │   │   ├── useFocusActiveElement.js
│   │   │   │   │   ├── useGridLayout.js
│   │   │   │   │   ├── useKeyboardNavigation.js  # Unified keyboard navigation
│   │   │   │   │   └── useRovingTabIndex.js
│   │   │   │   └── 📁 utils/
│   │   │   │       └── keyboardPrimitives.js
│   │   │   └── 📁 selection/         # Selection patterns
│   │   │       └── useSelection.js   # Selection state management
│   │   ├── 📁 Tree/                  # Tree component library
│   │   │   ├── index.js
│   │   │   ├── Tree.css
│   │   │   └── Tree.jsx
│   │   ├── 📁 utils/                 # Shared utility functions
│   │   │   ├── chain.js              # Function chaining utility
│   │   │   ├── mergeProps.js         # Props merging utility
│   │   │   └── index.js              # Utility exports
│   │   └── 📁 Overlay/               # Overlay management system
│   │       ├── 📁 components/        # Overlay components
│   │       │   ├── Backdrop.jsx      # Backdrop component
│   │       │   ├── BaseOverlay.jsx   # Base overlay component
│   │       │   ├── DialogHeader.jsx  # Dialog header component
│   │       │   ├── DialogOverlay.jsx # Modal dialog overlay
│   │       │   └── PopupOverlay.jsx  # Non-modal popup overlay
│   │       ├── 📁 helpers/           # Overlay helper functions
│   │       │   ├── flattenProps.js   # Props flattening utility
│   │       │   ├── focusUtils.js     # Focus management utilities
│   │       │   ├── keyHandlers.js    # Keyboard event handlers
│   │       │   ├── keyUtils.js       # Key detection utilities
│   │       │   └── positionHelpers.js # Positioning calculations
│   │       ├── 📁 hooks/             # Overlay hooks
│   │       │   ├── useBaseOverlay.js # Base overlay hook
│   │       │   ├── useClickOutside.js # Click outside detection
│   │       │   ├── useDialog.js      # Dialog overlay hook
│   │       │   ├── useEscapeKey.js   # Escape key handler
│   │       │   ├── useFocusTrap.js   # Focus trap implementation
│   │       │   ├── useInert.js       # Inert background elements
│   │       │   ├── usePopup.js       # Popup overlay hook
│   │       │   ├── usePosition.js    # Position calculation hook
│   │       │   ├── useScrollLock.js  # Scroll lock for modals
│   │       │   └── 📁 useFocusManagement/
│   │       │       ├── index.js
│   │       │       ├── useAutoFocus.js # Auto-focus on open
│   │       │       └── useRestoreFocus.js # Restore focus on close
│   │       ├── constants.js          # Overlay constants
│   │       ├── index.js              # Overlay exports
│   │       └── Overlay.css           # Overlay styles
│   ├── 📁 pages/                     # Main application pages
│   │   ├── 📁 BestPracticesPage/     # Best practices page
│   │   ├── 📁 DemoPage/              # Demo showcase page
│   │   ├── 📁 ECommercePage/         # E-commerce workshop page
│   │   ├── 📁 LandingPage/           # Home page
│   │   └── 📁 ReferencesPage/        # References page
│   ├── 📁 playground/                # Interactive playground components
│   │   ├── 📁 ECommIssues/           # E-commerce accessibility issues
│   │   │   ├── ECommIssues.jsx       # Main issues demonstration
│   │   │   ├── index.js              # Export
│   │   │   └── 📁 Layout/            # E-commerce layout
│   │   ├── 📁 Ex1-CardWrapper/       # Exercise 1: Card wrapper accessibility
│   │   │   ├── CardWrapper.jsx       # Issues demonstration
│   │   │   ├── Step-0.jsx            # Starting point with issues
│   │   │   ├── Step-1.jsx            # Fix semantic HTML
│   │   │   ├── Step-2.jsx            # Add proper ARIA
│   │   │   ├── Step-3.jsx            # Implement keyboard navigation
│   │   │   ├── Step-4.jsx            # Complete solution
│   │   │   ├── solved.jsx            # Final solved version
│   │   │   └── index.js              # Export
│   │   ├── 📁 Ex2-TreeList/          # Exercise 2: Tree navigation
│   │   │   ├── TreeList.jsx          # Issues demonstration
│   │   │   ├── Tree.jsx              # Tree component
│   │   │   ├── Step-0.jsx            # Starting point
│   │   │   ├── Step-1.jsx            # Fix ARIA roles
│   │   │   ├── Step-2.jsx            # Add keyboard navigation
│   │   │   ├── Step-3.jsx            # Implement expansion/collapse
│   │   │   ├── 📁 solved/            # Solved components
│   │   │   ├── Checkpoints.jsx       # Progress checkpoints
│   │   │   ├── withErrorBoundary.jsx # Error boundary HOC
│   │   │   └── index.js              # Export
│   │   ├── 📁 Ex3-FilterMenu/        # Exercise 3: Filter menu accessibility
│   │   │   ├── FilterMenu.jsx        # Issues demonstration
│   │   │   ├── FilterTrigger.jsx     # Menu trigger component
│   │   │   ├── Step-0.jsx            # Starting point
│   │   │   ├── Step-1.jsx            # Fix menu semantics
│   │   │   ├── Step-2.jsx            # Add keyboard navigation
│   │   │   ├── Step-3.jsx            # Implement focus management
│   │   │   ├── Step-4.jsx            # Complete solution
│   │   │   ├── solved.jsx            # Final solved version
│   │   │   ├── Checkpoints.jsx       # Progress checkpoints
│   │   │   └── index.js              # Export
│   │   ├── 📁 Ex4-AddToCartModal/    # Exercise 4: Modal accessibility
│   │   │   ├── AddToCartModal.jsx    # Issues demonstration
│   │   │   ├── Step-0.jsx            # Starting point
│   │   │   ├── Step-1.jsx            # Fix focus trap
│   │   │   ├── solved.jsx            # Final solved version
│   │   │   ├── Checkpoints.jsx       # Progress checkpoints
│   │   │   └── index.js              # Export
│   │   ├── 📁 Ex5-PageLevelCases/    # Exercise 5: PageLevelCases
│   │   │   ├── PageLevelCases.jsx    # Issues demonstration
│   │   │   ├── Step-0.jsx            # Starting point with issues
│   │   │   ├── Step-1.jsx            # Fix heading hierarchy
│   │   │   ├── Step-2.jsx            # Add skip links
│   │   │   ├── Step-3.jsx            # Add live regions
│   │   │   ├── solved.jsx            # Complete solution
│   │   │   └── index.js              # Export
│   │   └── index.js                  # Playground exports
│   ├── 📁 styles/                    # Global styles and CSS
│   │   ├── accessibility.css         # Accessibility-specific styles
│   │   ├── index.css                 # Main stylesheet
│   │   └── tokens.css                # Design tokens and CSS variables
│   ├── App.jsx                       # Main application component
│   └── main.jsx                      # Application entry point
├── 📄 .gitignore                     # Git ignore rules
├── 📄 eslint.config.js               # ESLint configuration
├── 📄 index.html                     # HTML template
├── 📄 jsconfig.json                  # JavaScript configuration
├── 📄 LICENSE                        # MIT License
├── 📄 package.json                   # Dependencies and scripts
├── 📄 package-lock.json              # Dependency lock file
├── 📄 postcss.config.js              # PostCSS configuration
├── 📄 README.md                      # This file
├── 📄 setup-git-aliases.sh           # Git alias setup script
├── 📄 tailwind.config.js             # Tailwind CSS configuration
├── 📄 vercel.json                    # Vercel deployment configuration
├── 📄 vite.config.js                 # Vite build configuration
├── 📄 WORKSHOP_GUIDE.md              # Detailed workshop instructions
└── 📄 yarn.lock                      # Yarn lock file
```

## 🎓 Workshop Structure

### **Phase 1: Identify Issues**

- Navigate the e-commerce page with mouse (seems fine)
- Try keyboard-only navigation (exposes problems)
- Use screen reader to understand the experience
- Document accessibility barriers

### **Phase 2: Progressive Fixes**

1. **Skip Links** - Quick navigation to main content
2. **Heading Hierarchy** - Proper h1 → h2 → h3 structure
3. **Button Semantics** - Proper interactive element markup
4. **Form Labels** - Clear input descriptions
5. **Keyboard Navigation** - Full keyboard support with Tab and Arrow keys
6. **ARIA Live Regions** - Dynamic content announcements for cart updates
7. **Focus Management** - Advanced focus trapping with disabled element handling
8. **Focus Restoration** - Automatic return to previously focused element
9. **Modal Accessibility** - Screen reader support with proper ARIA attributes
10. **Grid Patterns** - Adobe spec-compliant card grids with row/rowheader pattern

### **Phase 3: Testing & Validation**

- **Keyboard testing** - Tab navigation, Enter/Space activation
- **Screen reader testing** - NVDA, VoiceOver, JAWS
- **Focus testing** - Visible indicators and logical order
- **WCAG compliance** - Meeting accessibility standards

## 🛠️ Available Scripts

```bash
# Development
npm start          # Start development server
npm run dev        # Alternative dev command

# Building
npm run build      # Build for production
npm run preview    # Preview production build

# Linting
npm run lint       # Run ESLint
npm run lint:fix   # Fix ESLint issues
npm run lint:a11y  # Run accessibility-specific linting

# Git hooks
npm run prepare    # Setup Husky git hooks
```

## 🎨 Key Components

### **Common Components** (`src/components/common/`)

Reusable UI components with built-in accessibility features:

- **Button** - Accessible button with loading states and variants
- **Input** - Form input with proper labeling and error handling
- **Modal** - Accessible modal with advanced focus management and restoration
- **DialogOverlay** - Dialog with backdrop click handling and Escape key support
- **FormGroup** - Form wrapper with accessibility enhancements
- **Carousel** - Accessible image/content carousel
- **Checkbox/Radio** - Accessible form controls with proper ARIA
- **QuantitySelector** - Increment/decrement controls with keyboard support

### **Feature Components** (`src/components/features/`)

Business logic components for the e-commerce workshop:

- **Product** - Product display and interaction
- **ProductList** - Accessible product grid with Adobe card spec (role="grid", row/rowheader pattern)
- **Cart** - Shopping cart with live region announcements
- **AddToCart** - Modal with dynamic button states and keyboard-inaccessible "Go to Cart" link
- **Checkout** - Streamlined checkout with immediate order placement
- **AccessibilityBanner** - Informational banner about accessibility features
- **SearchAndFilter** - Product search and filtering
- **OrderConfirmation** - Checkout completion flow

### **Demo Components** (`src/demos/`)

Interactive examples demonstrating accessibility patterns:

- **Keyboard Navigation** - Roving tabindex, arrow key navigation, dual navigation (Tab + Arrows)
- **Selection Patterns** - Single/multi-select with proper ARIA
- **Overlay Components** - Modals, tooltips, dropdowns with focus traps
- **List Components** - Accessible lists and grids with proper ARIA attributes
- **Grid Navigation** - 2D grid navigation with aria-rowindex and aria-colindex

## 🔧 Development Guidelines

### **Accessibility Standards**

- **WCAG 2.1 AA** compliance
- **ARIA 1.1** implementation
- **Adobe Accessibility Specifications** for card grids
- **Keyboard navigation** support (Tab, Arrow keys, Enter, Space, Escape)
- **Screen reader** compatibility (NVDA, JAWS, VoiceOver)
- **Color contrast** requirements (4.5:1 for normal text)
- **Focus indicators** visible on all interactive elements

### **Code Quality**

- **ESLint** with jsx-a11y plugin
- **PropTypes** for type checking
- **Consistent naming** conventions
- **Component composition** patterns
- **Error boundaries** for resilience

### **Testing Approach**

- **Keyboard-only** navigation testing (Tab, Shift+Tab, Arrow keys, Enter, Space, Escape)
- **Screen reader** testing (NVDA, VoiceOver, JAWS)
- **Color contrast** validation (WebAIM Contrast Checker)
- **Focus management** verification (focus traps, restoration, visible indicators)
- **ARIA implementation** testing (role, aria-label, aria-labelledby, aria-describedby)
- **Disabled state** handling (excluding disabled elements from focus traps)
- **Grid patterns** validation (aria-rowcount, aria-colcount, aria-rowindex, aria-colindex)

## 📚 Learning Resources

### **Accessibility Guidelines**

- [WCAG 2.1 Quick Reference](https://www.w3.org/WAI/WCAG21/quickref/)
- [ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)
- [Adobe Accessibility Specifications](https://opensource.adobe.com/spectrum-web-components/components/)
- [WebAIM Keyboard Accessibility](https://webaim.org/techniques/keyboard/)
- [Focus Management Best Practices](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)
- [Grid Pattern ARIA Specification](https://www.w3.org/WAI/ARIA/apg/patterns/grid/)

### **React Accessibility**

- [React Accessibility Documentation](https://reactjs.org/docs/accessibility.html)
- [Inclusive Components](https://inclusive-components.design/)
- [A11y Project](https://www.a11yproject.com/)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🌐 Live Demo

Visit the live workshop at: [https://accessible-react-workshop-99af.vercel.app](https://accessible-react-workshop-99af.vercel.app)

**Happy accessibility learning! 🎯♿**

_Remember: Accessibility isn't just about compliance - it's about creating inclusive experiences for all users._
