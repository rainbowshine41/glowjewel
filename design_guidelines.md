# GlowJewel Design Guidelines

## Design Approach
**Reference-Based Neon E-commerce**: Drawing inspiration from modern neon-themed storefronts with a dark, high-contrast aesthetic. Think cyberpunk meets jewelry boutique - bold, glowing elements against deep black backgrounds with electric color accents.

## Core Visual Identity

### Color Palette
- **Primary Background**: Pure black (#000000) for maximum glow contrast
- **Neon Accents**: 
  - Electric Blue (#00aaff) - navigation bar and primary accents
  - Hot Pink (#ff66cc) - logo glow and secondary highlights  
  - Cyan (#00ffff) - interactive elements and hover states
  - Purple (#9933ff) - tertiary accents for product cards
- **Text**: Pure white (#ffffff) for maximum readability

### Glow Effects Strategy
- Logo: Multiple-layer pink text-shadow creating intense neon glow radiating outward
- Navigation bar: Blue glow (box-shadow) creating floating effect
- Product cards: Subtle colored glows on hover, intensifying on interaction
- Buttons: Bright neon borders with pulsing glow effects
- All glows: Use multiple shadow layers for depth (0 0 10px, 0 0 20px, 0 0 40px progression)

## Typography

**Logo Font**: Cursive/script font (Pacifico or Dancing Script from Google Fonts)
- Size: 60-72px desktop, 40px mobile
- White base color with neon pink glow shadow effect

**Body/Navigation**: Clean sans-serif (Poppins or Montserrat)
- Navigation links: 18px, bold weight
- Product names: 20-24px, semi-bold
- Body text: 16px, regular weight
- All text in white with subtle glows on interactive elements

## Layout System

### Navigation Bar (Fixed Top)
- Full-width bright blue background (#00aaff) with intense glow shadow
- Height: 60-70px with 10-20px padding
- **Left**: Search bar (40% width on desktop)
- **Right**: Navigation links (Glow Backs, Glow Charms) with 20px spacing
- Mobile: Stacks to search full-width, hamburger menu for links

### Logo Placement
- Centered horizontally
- 30-40px margin from top of navigation bar
- Standalone element with massive pink glow effect

### Content Structure
- **Product Grid**: 3-4 columns desktop, 2 tablet, 1 mobile
- Grid gap: 24-32px
- Cards: Dark semi-transparent backgrounds (#111 or #1a1a1a) with neon borders

## Component Library

### Search Bar
- Dark input with light placeholder text
- Border-radius: 4-6px
- Padding: 8-12px
- Focus state: Cyan glow border effect
- Real-time filtering on Enter key

### Navigation Links
- White text, bold weight
- Hover: Intense white glow (text-shadow)
- Active state: Underline with neon pink glow
- Smooth 0.2s transitions

### Product Cards
- Background: Dark gray (#1a1a1a) with 1-2px neon border
- Border colors rotate: blue, pink, cyan, purple per card
- Hover: Border glow intensifies, card lifts slightly (transform: translateY(-4px))
- Padding: 16-24px
- Border-radius: 8-12px
- Image placeholder: Dark gradient with neon outline
- Text: Product name, brief description, price (when added)

### Buttons (Future CTA)
- Neon border (2px) with matching glow
- Transparent or semi-transparent background
- Padding: 12px 32px
- Border-radius: 6px
- Hover: Background fills with neon color at 30% opacity, glow intensifies

## Page-Specific Layouts

### Home/Landing
- Logo prominent at top center
- Welcome message (24px) with subtle glow
- Featured products grid preview (6-8 items)
- CTA section: "Explore Glow Backs" and "Discover Glow Charms" with neon buttons

### Glow Backs Page
- Page title with pink glow (40px)
- Product grid showcasing earring backings
- Filter options (when products added): Sort by color, brightness, style

### Glow Charms Page  
- Page title with cyan glow (40px)
- Product grid for bracelet charms
- Similar filtering system

## Spacing System
Tailwind units: **2, 4, 6, 8, 12, 16, 24** (p-4, m-8, gap-6, etc.)
- Section padding: py-12 to py-16
- Component spacing: mb-6 to mb-8
- Grid gaps: gap-6 to gap-8

## Images
**Product Images**: Will be added by user - design expects:
- Square or slightly rectangular format
- High contrast against dark backgrounds
- Cards accommodate 300x300px to 400x400px images
- Image corners: 6-8px border-radius matching card style

**No hero image** - Logo serves as primary visual anchor

## Animations
- Glow intensity transitions on hover (0.3s ease)
- Smooth page content swaps when navigating categories
- Subtle pulsing effect on CTA buttons (optional 2s animation)
- Card lift on hover with shadow enhancement

## Accessibility
- High contrast (white on black) for readability
- Glows enhance but don't replace clear text
- Focus states with visible cyan outlines
- Search functional via keyboard (Enter to search)

**Result**: A striking, cohesive neon-themed jewelry catalog that feels modern, energetic, and perfectly aligned with glow-in-the-dark products.