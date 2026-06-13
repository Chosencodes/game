🎮 ODOSA GAMING — Full Website Generation Prompt


Copy and paste everything below this line to your AI coding tool.




PROJECT OVERVIEW

Build a complete, fully functional full-stack gaming portfolio and e-commerce website called "Odosa Gaming" using Next.js (App Router), TypeScript, Supabase, and TailwindCSS. Use sample/placeholder gaming content throughout. The site must include a public-facing storefront, video carousels, social media links, a shopping cart, and a full admin dashboard.


TECH STACK


Next.js (App Router)
TypeScript
Supabase (Database, Auth, Storage)
TailwindCSS
Framer Motion (for animations)
Server Actions or API Routes
Lucide React (icons)
Embla Carousel or Swiper.js (for video/product carousels)



DESIGN THEME


Color palette:

Background: #0a0a0f (deep space black)
Primary accent: #7c3aed (neon purple)
Secondary accent: #00f5ff (electric cyan)
Card surface: #111118
Text: #f0f0f0 (off-white)



Fonts: Google Fonts — Orbitron for headings (gaming/futuristic), Inter for body text
Style: Dark gaming aesthetic with glowing neon borders, hover glow effects, animated gradients, and subtle scanline textures
The site must look and feel like a premium, professional gaming brand — not a template



DATABASE TABLES (Supabase)

products

ColumnTypeiduuid, primary keynametextdescriptiontextpricenumericstockintegercategory_iduuid, foreign keyimage_urltextis_featuredbooleanplatformtext (e.g. PS5, Xbox, PC)created_attimestamp

categories

ColumnTypeiduuid, primary keynametext (e.g. Consoles, Controllers, Games, Accessories)

users

ColumnTypeiduuidemailtextroletext (admin or user)created_attimestamp

orders

ColumnTypeiduuiduser_iduuidtotalnumericstatustext (pending, processing, shipped, delivered)created_attimestamp

order_items

ColumnTypeiduuidorder_iduuidproduct_iduuidquantityintegerprice_at_purchasenumeric

videos

ColumnTypeiduuidtitletextyoutube_urltextthumbnail_urltextdescriptiontextcreated_attimestamp


SAMPLE DATA (Seed the database with these)

Sample Products


PlayStation 5 Console — $499.99 — Category: Consoles — Platform: PS5 — Stock: 12
Xbox Series X — $499.99 — Category: Consoles — Platform: Xbox — Stock: 8
DualSense Wireless Controller (Midnight Black) — $69.99 — Category: Controllers — Platform: PS5 — Stock: 35
Xbox Elite Series 2 Controller — $179.99 — Category: Controllers — Platform: Xbox — Stock: 20
Call of Duty: Modern Warfare III — $69.99 — Category: Games — Platform: PS5 — Stock: 50
Spider-Man 2 — $69.99 — Category: Games — Platform: PS5 — Stock: 45
SteelSeries Arctis Nova Pro Headset — $149.99 — Category: Accessories — Platform: PC — Stock: 30
Razer DeathAdder V3 Gaming Mouse — $99.99 — Category: Accessories — Platform: PC — Stock: 40


Sample Videos (YouTube embed URLs)


Title: "PS5 Gameplay Showcase" — use: https://www.youtube.com/embed/RkC0l4iekYo
Title: "Top 10 Games of 2024" — use: https://www.youtube.com/embed/dQw4w9WgXcQ
Title: "Xbox Series X Review" — use: https://www.youtube.com/embed/Zi_XLOBDo_Y
Title: "Gaming Setup Tour" — use: https://www.youtube.com/embed/9bZkp7q19f0



PUBLIC PAGES

1. Homepage (/)

Navbar:


Logo: "ODOSA GAMING" in Orbitron font with neon purple glow
Links: Home, Shop, Videos, About, Contact
Cart icon with item count badge (top right)
Login/Account icon
Mobile hamburger menu


Hero Section:


Full-width cinematic background (dark with animated purple/cyan particle effect or gradient)
Big headline: "Level Up Your Game"
Subheadline: "Premium gear. Elite performance. Shop the best in gaming."
Two CTA buttons: "Shop Now" (filled neon purple) and "Watch Videos" (outlined cyan)


Featured Products Carousel:


Section title: "Featured Products"
Horizontal auto-scrolling card carousel using Embla or Swiper
Each card shows: product image, name, platform badge, price, "Add to Cart" button
Cards have glowing neon border on hover


Video Carousel Section:


Section title: "Watch & Play"
Full-width video carousel with YouTube embeds
Each slide shows: video thumbnail, title, play button overlay
Clicking opens the video in a modal or lightbox
Auto-advance with pause on hover


Shop by Category:


Grid of category cards: Consoles, Controllers, Games, Accessories
Each with an icon and glow effect on hover


Latest Products Grid:


4-column grid (2 on mobile) of latest 8 products
Each card: image, name, price, platform, "Add to Cart"


About / Brand Story Section:


Short paragraph about Odosa Gaming
Sample text: "Odosa Gaming is your ultimate destination for premium gaming gear, reviews, and community. Whether you're a casual player or a hardcore competitor, we've got everything you need to dominate."


Footer:


Logo + tagline
Quick links (Home, Shop, Videos, Contact)
Social Media Icons — large, glowing on hover:

YouTube → links to https://youtube.com (replace with real URL)
Instagram → links to https://instagram.com (replace with real URL)
Facebook → links to https://facebook.com (replace with real URL)



Copyright: © 2025 Odosa Gaming. All rights reserved.



2. Shop Page (/shop)


Sticky filter sidebar: filter by category, platform, price range
Search bar at the top
Product grid (responsive: 4 cols desktop, 2 cols mobile)
Each product card: image, name, platform badge, price, stock status, "Add to Cart" button
Out-of-stock products show "Sold Out" badge and disabled button
Sort by: Newest, Price Low-High, Price High-Low


3. Product Detail Page (/shop/[id])


Large product image (left)
Right side: name, platform, price, stock count, description
"Add to Cart" button (large, neon purple, animated)
Quantity selector
Related products carousel at the bottom


4. Cart Page (/cart)


List of cart items with: image, name, quantity controls (+/-), price, remove button
Order summary sidebar: subtotal, estimated shipping, total
"Proceed to Checkout" button
"Continue Shopping" link


5. Videos Page (/videos)


Grid of all video cards with thumbnails
Clicking any card opens a video player modal with YouTube embed
Each card: thumbnail, title, short description


6. Login/Register Page (/login)


Toggle between Login and Register tabs
Supabase Auth (email + password)
After login, redirect to previous page or homepage



SHOPPING CART


Use React Context + localStorage for cart state (no login required to add to cart)
Cart persists across page refreshes
Cart icon in navbar shows live item count
Drawer/slide-out cart panel (opens from right side) that can be toggled without leaving the page
Support: add item, remove item, update quantity, clear cart



ADMIN DASHBOARD (/admin)

Protected route — only accessible to users with role = 'admin' in Supabase.

Admin Layout:


Dark sidebar with: Dashboard, Products, Orders, Videos, Categories, Users, Settings
Top bar with admin name and logout button


Admin Dashboard Home (/admin):


Stats cards: Total Products, Total Orders, Revenue, Active Users
Recent orders table
Low stock alerts


Products Management (/admin/products):

Table columns: Image | Name | Platform | Category | Price | Stock | Status | Actions (Edit/Delete)


"Add Product" button opens a form/modal with:

Name, Description, Price, Stock, Category (dropdown), Platform (dropdown)
Image upload → stored in Supabase Storage
Is Featured toggle (shows on homepage carousel)
Submit / Cancel



Edit: pre-fills form with existing data
Delete: confirmation dialog before deleting


Orders Management (/admin/orders):

Table: Order ID | Customer | Total | Status | Date | Actions


Click order to see full details and items
Update status (dropdown): Pending → Processing → Shipped → Delivered


Videos Management (/admin/videos):

Table: Thumbnail | Title | YouTube URL | Actions (Edit/Delete)


"Add Video" form: Title, YouTube URL (auto-extract thumbnail), Description
Edit and Delete support


Categories Management (/admin/categories):


Add, rename, delete categories
Show product count per category


Users Management (/admin/users):


View all registered users
Change role: user ↔ admin



SOCIAL MEDIA LINKS

Add social media icon buttons in BOTH the navbar (mobile menu) and the footer. Use icons from lucide-react or SVG icons for YouTube, Instagram, Facebook. Style them to glow on hover in their brand color:


YouTube → red glow (#ff0000)
Instagram → pink/purple glow (#e1306c)
Facebook → blue glow (#1877f2)


Link them to placeholder URLs that can easily be replaced:

YOUTUBE_URL = "https://youtube.com/@odosagaming"
INSTAGRAM_URL = "https://instagram.com/odosagaming"
FACEBOOK_URL = "https://facebook.com/odosagaming"


FOLDER STRUCTURE

/app
  /admin
    /page.tsx               ← dashboard home
    /products/page.tsx
    /orders/page.tsx
    /videos/page.tsx
    /categories/page.tsx
    /users/page.tsx
    /layout.tsx             ← admin layout with sidebar
  /shop
    /page.tsx               ← all products
    /[id]/page.tsx          ← single product
  /cart
    /page.tsx
  /videos
    /page.tsx
  /login
    /page.tsx
  /page.tsx                 ← homepage
  /layout.tsx               ← global layout

/components
  /ui
    Navbar.tsx
    Footer.tsx
    CartDrawer.tsx
    VideoModal.tsx
  /home
    HeroSection.tsx
    FeaturedCarousel.tsx
    VideoCarousel.tsx
    CategoryGrid.tsx
    ProductGrid.tsx
  /shop
    ProductCard.tsx
    ProductFilters.tsx
    SearchBar.tsx
  /admin
    AdminSidebar.tsx
    ProductForm.tsx
    OrderTable.tsx
    StatsCard.tsx

/context
  CartContext.tsx

/lib
  supabaseClient.ts
  supabaseAdmin.ts

/types
  product.ts
  order.ts
  video.ts
  user.ts


OUTPUT REQUIRED

Provide ALL of the following:


Complete Supabase SQL schema (all tables, RLS policies)
Seed SQL with sample data
All Next.js pages and components (complete, working code)
Cart context provider
Admin layout and all admin pages
Supabase Storage bucket setup instructions
Environment variables template (.env.local.example)
middleware.ts for route protection
Fully responsive design (mobile + desktop)
All animations and hover effects implemented



IMPORTANT NOTES


All pages must be fully functional, not placeholder skeletons
Use next/image for all product and video thumbnail images
All forms must have validation and error handling
Admin routes must redirect non-admin users to homepage
The cart must work without logging in
Use Supabase Row Level Security (RLS) policies appropriately
The video carousel on homepage should auto-play and pause on hover
Product images should use placeholder gaming images from https://placehold.co if no real images are available
Make the site feel like a real, live gaming store — not a demo
