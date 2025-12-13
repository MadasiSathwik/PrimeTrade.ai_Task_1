# Task Management Application - Design Guidelines

## Design Approach

**Selected Framework**: Design System Approach with Linear/Notion-inspired aesthetics

**Justification**: This is a utility-focused productivity application where efficiency, clarity, and learnability are paramount. The interface should minimize cognitive load while maintaining visual polish.

**References**: Linear (clean, focused task UI), Notion (intuitive forms), Todoist (effective task organization)

## Core Design Elements

### Typography
- **Primary Font**: Inter or SF Pro Display via Google Fonts CDN
- **Headers**: Font weight 600-700, sizes: text-3xl (page titles), text-xl (section headers), text-lg (card headers)
- **Body Text**: Font weight 400, text-base for primary content, text-sm for secondary info
- **Input Labels**: Font weight 500, text-sm, uppercase tracking for form labels

### Layout System
**Spacing Units**: Use Tailwind units of 2, 4, 6, and 8 consistently
- Component padding: p-4 to p-8
- Section margins: mb-6 to mb-8
- Card spacing: space-y-4
- Form field gaps: gap-6

**Grid Structure**:
- Authentication pages: Centered container with max-w-md
- Dashboard: Sidebar layout (w-64 fixed) + main content area
- Task list: Single column on mobile, remains single column on desktop for focus
- Task cards: Full width with internal grid for metadata

### Component Library

**Authentication Pages** (Login/Register):
- Centered card with shadow-lg and rounded-lg borders
- Full-height centered layout (min-h-screen flex items-center justify-center)
- Logo/app name at top of card
- Form fields with floating labels or clear top labels
- Primary CTA button spans full width
- Secondary link below (e.g., "Don't have an account? Register")
- Error messages display above form with alert styling

**Dashboard Layout**:
- Fixed sidebar navigation (64 width units) with user profile at top
- Sidebar contains: User avatar/name, navigation links, logout button at bottom
- Main content area with header bar showing page title and action buttons
- Content container with max-w-6xl and px-8 for reading comfort

**Task Components**:
- Task creation: Sticky top bar with "+ New Task" button (prominent, rounded-lg)
- Task list: Cards with hover:shadow-md transition
- Each task card includes:
  - Title (text-lg font-semibold)
  - Description (text-sm text-gray-600)
  - Status badge (rounded-full px-3 py-1 text-xs)
  - Action buttons (edit/delete) aligned right
  - Metadata row: Created date, last updated (text-xs)

**Search & Filter Bar**:
- Horizontal bar with rounded-lg border
- Search input with icon (left-aligned)
- Filter dropdown buttons (right-aligned)
- Sticky positioning below header (top-20)

**Forms** (Task Creation/Edit):
- Modal overlay (fixed inset-0 with backdrop blur)
- Form container: max-w-lg centered with rounded-xl
- Input fields: p-3, rounded-lg borders, focus:ring-2
- Textarea for descriptions: min-h-32
- Button group at bottom: Cancel (secondary) + Save (primary)

**Navigation**:
- Sidebar nav items: py-3 px-4, rounded-lg on hover
- Active state: Different background with left border accent
- Icons from Heroicons (outline for inactive, solid for active)

**Loading States**:
- Skeleton screens for task list (3-4 placeholder cards with animate-pulse)
- Spinner component for button loading (inline with text)
- Page-level loader: Centered spinner with "Loading..." text

**Error Handling**:
- Toast notifications: Fixed top-right, slide-in animation
- Inline form errors: text-sm below input fields
- Empty states: Centered with icon, heading, and CTA

### Animations
**Minimal, Purposeful Motion**:
- Modal/drawer entry: Fade + slight scale (duration-200)
- Task card hover: Shadow transition (transition-shadow)
- Button interactions: Built-in Tailwind active states only
- List item removal: Fade out (duration-150)
- NO scroll animations, parallax, or continuous motion

## Icons
**Library**: Heroicons via CDN (outline style primary, solid for emphasis)
- Navigation: Home, List, User, Logout icons
- Actions: Plus, Pencil, Trash, Search, Filter
- Status indicators: Check, Clock, AlertCircle

## Images
**No hero images required** - This is a utility application focused on functionality

**User Avatars**: 
- Placeholder initials in rounded-full containers (h-10 w-10 in sidebar, h-8 w-8 in cards)
- Use gradient backgrounds for avatar placeholders

## Accessibility
- All forms use proper label associations
- Focus indicators on all interactive elements (ring-2)
- Error messages linked to inputs via aria-describedby
- Keyboard navigation support for modals (Esc to close)
- Consistent tab order throughout application

## Responsive Behavior
- **Mobile (< 768px)**: Hide sidebar, add hamburger menu, stack all content
- **Tablet (768-1024px)**: Collapsible sidebar, maintain core layout
- **Desktop (> 1024px)**: Full sidebar visible, optimal spacing