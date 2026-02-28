# ETS2 Mod Marketplace - TODO

## Database & Schema
- [x] Create mods table (title, description, category, price, status, ratings)
- [x] Create mod_files table (file storage references, versions)
- [x] Create mod_images table (screenshots and preview images)
- [x] Create cart_items table (user shopping cart)
- [x] Create purchases table (transaction history and payment records)
- [x] Create mod_reviews table (user ratings and reviews)
- [x] Create mod_submissions table (pending mod reviews for admin)

## Authentication & Authorization
- [x] User authentication system (already in template)
- [x] Role-based access control (admin/user/seller)
- [x] Admin dashboard access control
- [x] Seller profile and verification

## UI Foundation & Design
- [x] Set up elegant color palette and typography
- [x] Create responsive layout components
- [x] Build navigation header with user menu
- [x] Create footer component
- [x] Implement theme consistency across all pages

## Free Mods Section
- [x] Browse free mods with grid layout
- [x] Search functionality for mods
- [x] Filter by category
- [x] Sort by date, popularity, downloads
- [ ] Direct download functionality
- [x] Download counter and statistics

## Premium Mods Marketplace
- [x] Browse premium mods with pricing display
- [x] Shopping cart functionality
- [x] Add/remove items from cart
- [x] Cart summary and checkout page
- [ ] Stripe payment integration (awaiting user Stripe keys)
- [ ] Purchase history page

## Mod Detail Pages
- [x] Mod detail page with full information
- [ ] Screenshot gallery/carousel
- [ ] Version history display
- [x] Download statistics
- [x] User ratings and reviews section
- [ ] Related mods suggestions

## Mod Upload Interface
- [x] Upload form for sellers
- [x] Title, description, category input
- [ ] Image upload for screenshots
- [ ] File upload for mod packages
- [x] Price setting for premium mods
- [ ] LLM-powered description enhancement (placeholder)
- [ ] Auto-generated tags from LLM

## Admin Dashboard
- [x] Mod review queue display
- [x] Approve/reject mod submissions
- [ ] Edit mod details
- [ ] View all mods and statistics
- [ ] User management
- [ ] Sales analytics
- [ ] Notification settings

## File Storage & S3 Integration
- [ ] S3 integration for mod files
- [ ] S3 integration for images
- [ ] Presigned URLs for downloads
- [ ] File deletion and cleanup

## Stripe Payment Processing
- [ ] Stripe account integration
- [ ] Checkout session creation
- [ ] Payment webhook handling
- [ ] Order confirmation
- [ ] Refund handling

## User Profiles & Seller Dashboard
- [x] User profile page with purchase history
- [x] Seller dashboard with mod management
- [x] Upload history and status tracking
- [ ] Sales analytics
- [ ] Earnings tracking

## Email Notifications
- [ ] Email on new mod submission (to owner)
- [ ] Email on mod approval (to seller)
- [ ] Email on purchase (to buyer and owner)
- [ ] Email templates
## Telegram Notifications
- [x] Telegram bot connection
- [x] Notification on new mod submission
- [x] Notification on mod approval
- [x] Notification on mod rejection
- [ ] Notification on purchase (pending payment setup)

## LLM Integration
- [ ] Description enhancement endpoint
- [ ] Tag generation endpoint
- [ ] Integration in upload form

## Testing & Deployment
- [ ] Unit tests for backend procedures
- [ ] Integration tests for critical flows
- [ ] UI testing and validation
- [ ] Performance optimization
- [ ] Final checkpoint and delivery
