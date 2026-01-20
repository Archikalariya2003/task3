# Responsive Layout Using Flexbox - Documentation

## Overview
This project demonstrates a complete responsive layout built with Flexbox. It includes a navigation bar, hero section, about section with statistics, skills section, project cards, and a footer—all using modern CSS Flexbox techniques.

---

## Table of Contents
1. [Flexbox Basics](#flexbox-basics)
2. [Component Breakdown](#component-breakdown)
3. [Media Queries](#media-queries)
4. [Testing Responsiveness](#testing-responsiveness)
5. [Key Flexbox Properties Explained](#key-flexbox-properties-explained)

---

## Flexbox Basics

### What is Flexbox?
Flexbox is a CSS layout module that provides an efficient way to arrange, distribute, and align elements in a container, even when their sizes are unknown or dynamic. It's perfect for creating responsive layouts.

### When to Use Flexbox
- Creating navigation bars
- Building card layouts
- Aligning items horizontally or vertically
- Creating flexible, responsive designs
- Building component layouts

---

## Component Breakdown

### 1. Navigation Bar
**File:** `index.html` (lines 13-24) | `styles.css` (lines 51-80)

```css
.navbar {
    display: flex;              /* Creates a flex container */
    justify-content: space-between;  /* Logo on left, links on right */
    align-items: center;        /* Vertically centers items */
    padding: var(--spacing-sm) var(--spacing-lg);
}

.nav-links {
    display: flex;              /* Creates horizontal layout */
    gap: var(--spacing-md);     /* Space between links */
    list-style: none;
}
```

**Key Properties:**
- `display: flex` - Enables flexbox layout
- `justify-content: space-between` - Distributes items with space between them
- `align-items: center` - Vertically centers all items
- `gap` - Creates space between items

**Responsive Behavior:**
- On tablets (768px and below): Changes to vertical layout
- On mobile (480px and below): Wraps navigation items

---

### 2. Hero Section
**File:** `index.html` (lines 26-32) | `styles.css` (lines 112-149)

```css
.hero {
    display: flex;              /* Creates flex container */
    justify-content: center;    /* Centers horizontally */
    align-items: center;        /* Centers vertically */
    min-height: 100vh;          /* Full viewport height */
}
```

**Key Properties:**
- `justify-content: center` - Horizontally centers content
- `align-items: center` - Vertically centers content
- `min-height: 100vh` - Takes full viewport height

**Use Case:** Perfect for creating centered hero sections that work on all screen sizes.

---

### 3. About Section
**File:** `index.html` (lines 34-56) | `styles.css` (lines 165-205)

```css
.about-container {
    display: flex;              /* Creates flex container */
    gap: var(--spacing-lg);     /* Space between sections */
    align-items: center;        /* Centers vertically */
}

.about-text {
    flex: 1;                    /* Takes equal space */
}

.about-stats {
    display: flex;              /* Creates flex container */
    gap: var(--spacing-lg);
    flex: 1;                    /* Takes equal space */
    justify-content: space-around;  /* Distributes stats evenly */
}
```

**Key Properties:**
- `flex: 1` - Each child takes equal width
- `justify-content: space-around` - Distributes items with space around them
- Nested flex containers for complex layouts

**Responsive Behavior:**
- Desktop: Two columns (text and stats side by side)
- Tablet/Mobile: Stacks vertically using `flex-direction: column`

---

### 4. Skills Section
**File:** `index.html` (lines 58-91) | `styles.css` (lines 207-281)

```css
.skills-container {
    display: flex;              /* Creates flex container */
    flex-wrap: wrap;            /* Allows wrapping to next line */
    gap: var(--spacing-lg);     /* Space between items */
    justify-content: center;    /* Centers items horizontally */
}

.skill-category {
    flex: 0 1 300px;            /* Flexible sizing:
                                   - flex-grow: 0 (don't grow)
                                   - flex-shrink: 1 (can shrink)
                                   - flex-basis: 300px (base width)
                                */
}

.skill-list {
    display: flex;              /* Creates flex container */
    flex-wrap: wrap;            /* Skills wrap on smaller screens */
    gap: var(--spacing-xs);
}

.skill-list li {
    flex: 0 0 auto;             /* Doesn't grow or shrink */
}
```

**Key Properties:**
- `flex-wrap: wrap` - Allows items to wrap to next line
- `flex: 0 1 300px` - Sets min-width while allowing shrink
- Nested flex for skill tags

**Responsive Behavior:**
- Desktop: 3 columns of 300px width
- Tablet: 2-3 columns
- Mobile: Full width single column

---

### 5. Projects (Card Grid)
**File:** `index.html` (lines 93-189) | `styles.css` (lines 283-385)

```css
.projects-container {
    display: flex;              /* Creates flex container */
    flex-wrap: wrap;            /* Cards wrap to next line */
    gap: var(--spacing-lg);     /* Space between cards */
    justify-content: center;    /* Centers cards */
}

.project-card {
    flex: 0 1 350px;            /* 350px base width, wraps on smaller screens */
    display: flex;
    flex-direction: column;     /* Stacks content vertically */
}

.card-content {
    display: flex;
    flex-direction: column;     /* Stacks content vertically */
    flex: 1;                    /* Grows to fill space */
}

.card-tags {
    display: flex;              /* Creates flex container */
    flex-wrap: wrap;            /* Tags wrap if needed */
    gap: var(--spacing-xs);
}
```

**Key Properties:**
- `flex: 0 1 350px` - Each card is 350px base, can shrink, won't grow
- `flex-direction: column` - Stacks content vertically within cards
- `flex: 1` on card-content - Fills available space to push link to bottom

**Responsive Behavior:**
- Desktop: 3-4 cards per row
- Tablet: 2 cards per row
- Mobile: 1 card per row (full width)

---

### 6. Footer
**File:** `index.html` (lines 191-217) | `styles.css` (lines 387-422)

```css
.footer-content {
    display: flex;              /* Creates flex container */
    flex-wrap: wrap;            /* Sections wrap on smaller screens */
    gap: var(--spacing-lg);
    justify-content: space-around;  /* Distributes sections evenly */
}

.footer-section {
    flex: 1 1 200px;            /* Base 200px, grows and shrinks equally */
}

.footer-section ul {
    display: flex;
    flex-direction: column;     /* Lists stack vertically */
}
```

**Key Properties:**
- `flex: 1 1 200px` - All sections grow equally to fill space
- `flex-direction: column` - Lists stack vertically

**Responsive Behavior:**
- Desktop: 3 columns
- Mobile: Single column with `flex-direction: column`

---

## Key Flexbox Properties Explained

### 1. `display: flex`
**Purpose:** Enables flexbox layout for a container and its children

```css
.container {
    display: flex;  /* Makes this a flex container */
}
```

---

### 2. `justify-content`
**Purpose:** Aligns flex items along the main axis (horizontally by default)

**Values:**
- `flex-start` - Items align to the start
- `flex-end` - Items align to the end
- `center` - Items center along the axis
- `space-between` - Items spread with space between
- `space-around` - Items spread with space around
- `space-evenly` - Items spread evenly

```css
.navbar {
    display: flex;
    justify-content: space-between;  /* Logo left, links right */
}

.centered {
    display: flex;
    justify-content: center;  /* Centers horizontally */
}
```

---

### 3. `align-items`
**Purpose:** Aligns flex items along the cross axis (vertically by default)

**Values:**
- `flex-start` - Items align to start
- `flex-end` - Items align to end
- `center` - Items center
- `stretch` - Items stretch to fill
- `baseline` - Items align to baseline

```css
.navbar {
    display: flex;
    align-items: center;  /* Vertically centers all items */
}
```

---

### 4. `flex-direction`
**Purpose:** Sets the direction of flex items

**Values:**
- `row` (default) - Items in a row (left to right)
- `column` - Items in a column (top to bottom)
- `row-reverse` - Items in reverse row
- `column-reverse` - Items in reverse column

```css
.vertical-layout {
    display: flex;
    flex-direction: column;  /* Stacks items vertically */
}
```

---

### 5. `flex-wrap`
**Purpose:** Controls whether items wrap to next line

**Values:**
- `nowrap` (default) - All items on one line
- `wrap` - Items wrap to next line
- `wrap-reverse` - Items wrap in reverse

```css
.projects-container {
    display: flex;
    flex-wrap: wrap;  /* Cards wrap to next row on smaller screens */
}
```

---

### 6. `gap`
**Purpose:** Creates space between flex items

```css
.nav-links {
    display: flex;
    gap: 2rem;  /* 2rem space between each nav link */
}
```

---

### 7. `flex` (shorthand)
**Purpose:** Sets flex-grow, flex-shrink, and flex-basis in one property

**Syntax:** `flex: grow shrink basis`

```css
.skill-category {
    flex: 0 1 300px;
    /* 
       - flex-grow: 0 (don't grow larger than flex-basis)
       - flex-shrink: 1 (can shrink if container is smaller)
       - flex-basis: 300px (starting width)
    */
}

.about-text {
    flex: 1;
    /* 
       Shorthand for flex: 1 1 0;
       Grows and shrinks equally, sharing available space
    */
}
```

---

### 8. `flex-grow`, `flex-shrink`, `flex-basis`
**Purpose:** Individual control of flex item sizing

```css
.item {
    flex-grow: 1;        /* Grows to fill available space */
    flex-shrink: 1;      /* Can shrink if container is smaller */
    flex-basis: 200px;   /* Base width/height */
}
```

---

## Media Queries

### Tablet Breakpoint (max-width: 768px)
**File:** `styles.css` (lines 481-530)

Changes for medium screens:
- Navigation changes to vertical layout
- About section stacks vertically
- Skills show in fewer columns
- Project cards become larger

---

### Mobile Breakpoint (max-width: 480px)
**File:** `styles.css` (lines 532-618)

Changes for small screens:
- Smaller fonts and padding
- Single column layouts
- Full-width cards
- Reduced gaps and spacing
- Simplified navigation

---

## Testing Responsiveness

### Method 1: Browser Window Resizing
1. Open `index.html` in a web browser
2. Grab the right edge of the browser window
3. Drag left to shrink the width
4. Observe how layout changes at breakpoints

### Method 2: Device Simulation (DevTools)
1. Open DevTools (F12 or Right-click → Inspect)
2. Click Device Toggle (Ctrl+Shift+M or ⌘+Shift+M)
3. Select different devices from dropdown
4. Toggle device orientation

### Key Breakpoints to Test
- **1400px+** - Desktop (3-4 columns)
- **769-1200px** - Tablet (2-3 columns)
- **481-768px** - Landscape Phone (2 columns)
- **480px or less** - Mobile (1 column)

### Devices to Test
- iPhone 12/13/14
- iPad
- Samsung Galaxy
- Desktop (1920x1080)
- Desktop (1366x768)

---

## Flexbox Best Practices

### 1. Use Flexbox for One-Dimensional Layouts
- Navigation menus
- Button groups
- Simple rows/columns

### 2. Use CSS Grid for Two-Dimensional Layouts
- Page layouts
- Complex grids
- Cards with fixed rows and columns

### 3. Combine Flexbox and Grid
- Use Grid for overall layout
- Use Flexbox within Grid cells

### 4. Keep Nesting Simple
- Avoid deeply nested flex containers
- Use CSS custom properties for consistency

### 5. Test on Real Devices
- Browser resizing isn't always accurate
- Different browsers behave differently
- Mobile devices have different pixel ratios

---

## Common Flexbox Patterns

### Centered Content
```css
.center-box {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}
```

### Space Between Layout
```css
.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
}
```

### Wrapping Cards
```css
.cards-container {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
}

.card {
    flex: 0 1 300px;
}
```

### Vertical Stack
```css
.sidebar {
    display: flex;
    flex-direction: column;
    gap: 1rem;
}
```

### Equal Width Columns
```css
.columns {
    display: flex;
}

.column {
    flex: 1;  /* Each column takes equal width */
}
```

---

## Files Included

1. **index.html** - HTML structure with semantic markup
2. **styles.css** - Comprehensive CSS with flexbox layouts and comments
3. **README.md** - This documentation file

---

## Browser Support

Flexbox is supported in all modern browsers:
- Chrome 29+
- Firefox 28+
- Safari 9+
- Edge 12+
- Opera 17+

---

## Resources

- [MDN: CSS Flexbox](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Flexbox)
- [CSS Tricks: A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [W3C Flexbox Specification](https://www.w3.org/TR/css-flexbox-1/)

---

## Notes

- All measurements use CSS custom properties (variables) for easy maintenance
- Comments in CSS explain each flexbox property and its role
- Mobile-first approach with progressive enhancement
- Smooth animations on hover for better UX
- Consistent color scheme and spacing

---

**Created:** January 2026
**Language:** HTML5 + CSS3
**Responsive:** Yes (Mobile, Tablet, Desktop)
