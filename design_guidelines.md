# ARK OneCall Design Guidelines

## Design Approach: Indian Service Marketplace

**Reference Inspiration**: Urban Company (UrbanClap), Swiggy, Zomato - successful Indian service platforms that balance professionalism with approachable, vibrant design that resonates with Indian users.

**Core Principles**:
- Build trust through clean, professional layouts with prominent social proof
- Embrace vibrant, culturally resonant color palette without overwhelming users
- Mobile-first responsive design (India's mobile-dominant market)
- Clear visual hierarchy for quick service discovery
- Warm, welcoming aesthetic that makes hiring services feel safe and easy

---

## Typography System

**Primary Font**: Inter or DM Sans (Google Fonts) - modern, highly readable, works well in Hindi/English

**Hierarchy**:
- **Hero Headlines**: 3xl to 5xl, font-semibold to font-bold
- **Section Titles**: 2xl to 3xl, font-semibold
- **Service Cards Titles**: lg to xl, font-medium
- **Body Text**: base, font-normal
- **Pricing/CTAs**: lg to xl, font-semibold
- **Captions/Metadata**: sm to base, font-normal

**Secondary Font**: Poppins (Google Fonts) for accent text, category badges, and pricing - adds personality while maintaining professionalism

---

## Layout System

**Spacing Units**: Use Tailwind spacing with primary units of **4, 6, 8, 12, 16, 20** (p-4, m-8, gap-6, etc.)
- Component padding: p-6 to p-8
- Section spacing: py-12 to py-20 (desktop), py-8 to py-12 (mobile)
- Card gaps: gap-6 to gap-8
- Internal element spacing: space-y-4 to space-y-6

**Grid System**:
- Service listings: grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Featured services: grid-cols-1 md:grid-cols-2 xl:grid-cols-4
- Category cards: grid-cols-2 md:grid-cols-3 lg:grid-cols-6
- Worker profiles: grid-cols-1 md:grid-cols-2 lg:grid-cols-3

**Container Max-widths**:
- Full sections: max-w-7xl mx-auto
- Content blocks: max-w-6xl mx-auto
- Forms/narrow content: max-w-2xl mx-auto

---

## Component Library

### Navigation
- **Sticky header** with logo, category links, search bar, and user account/login
- **Mobile hamburger menu** with slide-out drawer
- **Category pills** below header for quick filtering (Home Services, Transport, Digital)
- Prominent "Book a Service" or "Find Workers" CTA in header

### Hero Section
- **Full-width banner** (not full viewport - approximately 60-70vh) with large hero image showing Indian workers/services in action
- **Overlay text** with semi-transparent background blur for readability
- **Dual CTA buttons**: Primary "Explore Services" + Secondary "Become a Worker"
- **Trust indicators**: "5000+ Happy Customers" or "Trusted by 10,000+ users" badges
- Background: Authentic image of Indian service workers (electrician, plumber, delivery person) in professional setting

### Service Cards
- **Elevated cards** with subtle shadow and rounded-xl corners
- Service icon/image at top (use Font Awesome or Heroicons)
- Service name (font-semibold, lg)
- Brief description (text-sm)
- **Prominent pricing** with rupee symbol (₹) - font-bold, xl
- **"Book Now" button** - full-width or prominent
- **Category badge** in top-right corner with distinct background

### Category Sections
- Large icon-based category cards (Home Services, Transport, Digital)
- Icon + category name + service count
- Hover effect with subtle scale/shadow transition

### Worker Profiles
- **Circular profile photo** with verified badge overlay
- Name, rating (stars), completed jobs count
- Skill tags/categories
- "View Profile" or "Book Worker" CTA

### Booking Flow
- **Multi-step form** with progress indicator
- Step 1: Service selection (searchable dropdown or grid)
- Step 2: Date/time picker with calendar view
- Step 3: Worker selection (show top-rated workers)
- Step 4: Payment confirmation with Razorpay integration
- Clear pricing breakdown at each step

### Dashboard (User/Worker/Admin)
- **Sidebar navigation** (desktop) with collapsible mobile menu
- **Stats cards** at top showing key metrics (Total Bookings, Wallet Balance, etc.)
- **Data tables** for bookings/workers with sortable columns
- **Status badges** for booking states (Pending, Completed, Cancelled)
- Quick action buttons for common tasks

### Testimonials/Feedback
- **Card-based layout** with user photo, name, rating, and feedback text
- 2-column on tablet, 3-column on desktop
- Star rating prominently displayed

### Footer
- **Multi-column footer**: Company info, Services, Support, Download App
- Social media icons (use Font Awesome)
- Newsletter signup with email input and subscribe button
- Payment partner logos (Razorpay, etc.) for trust
- "Made in India" or regional badge

### Forms
- **Floating labels** or clear label-above-input design
- Input fields with border and focus states
- Inline validation messages
- Primary button for submit with loading state
- Clear error states with helpful messages

---

## Images Strategy

**Large Hero Image**: Yes - full-width hero showing Indian service workers in professional, authentic setting (electrician with toolkit, delivery person on bike, etc.)

**Service Category Images**:
- Icon-based illustrations for each major category
- Consider using illustrations from unDraw or similar (customizable to brand colors)

**Worker Profile Photos**: Placeholder avatars initially, real photos when available

**Trust Building Images**:
- Payment partner logos (Razorpay)
- "As Seen On" media logos if applicable
- Customer testimonial photos

**Placement**:
- Hero: Large background image with text overlay
- About/How It Works: Side-by-side image-text layouts
- Services: Icon-based, not photo-heavy (keeps cards uniform)
- Testimonials: Small circular user photos
- Footer: Partner/payment logos

---

## Special Considerations

**Indian Market Design**:
- Rupee symbol (₹) consistently used for pricing
- Support for both English and Hindi (prepare for bilingual)
- Trust elements prominent (verified badges, ratings, secure payment logos)
- Mobile-optimized checkout (UPI/Razorpay integration)

**Accessibility**:
- High contrast ratios for text
- Touch targets minimum 44x44px for mobile
- Keyboard navigation support
- Screen reader friendly form labels

**Performance**:
- Lazy load images beyond first viewport
- Optimize hero image for fast LCP
- Progressive enhancement for slower connections (common in India)

---

## Page-Specific Layouts

**Homepage**: Hero → Category Cards → Featured Services Grid → How It Works (3-step visual) → Testimonials → Download App CTA → Footer

**Services Listing**: Search/Filter Bar → Category Pills → Services Grid (3-column) → Load More/Pagination

**Service Detail**: Service Header (image, title, price) → Description → Worker Availability → Book Now CTA → Related Services

**Worker Dashboard**: Stats Cards → Active Bookings Table → Earnings Chart → Profile Completion Prompt

**Admin Panel**: Sidebar Navigation → Overview Dashboard → Management Tables (Services, Workers, Bookings) with CRUD actions