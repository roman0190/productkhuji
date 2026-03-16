# Product Discovery Platform PRD (Bangladesh)

## 1) Product Vision
লোকেরা যাতে 2-3 ঘন্টা ঘাঁটাঘাঁটি না করে 1 মিনিটে nearby vendor খুঁজে পায়।

Platform type: **Product Discovery + Local Vendor Contact**

Not included: direct product checkout and order management.
Included: vendor subscription and boost payments.

## 2) Problem Statement
Current flow:
1. Google search
2. Facebook group post
3. Facebook Marketplace browse

Pain points:
- Product কোন দোকানে আছে জানা যায় না
- Accurate price পাওয়া যায় না
- Nearby shop identify করা কঠিন
- অনেক সময় নষ্ট হয়

## 3) Core Value Proposition
User search করবে: `Straight Pant near me`

System instantly দেখাবে:
- Nearby shops
- Product price
- Vendor phone number
- Facebook page/message link
- Shop location on map

## 4) Primary Personas

### A) Buyer/User (No Login Required)
Goals:
- দ্রুত product + nearby vendor খুঁজে পাওয়া
- সরাসরি call / message / map navigation করা

### B) Vendor
Goals:
- Shop profile তৈরি করা
- Product listing add করা
- Category/sub-category request করা
- বেশি visibility পাওয়া (subscription/boost)

### C) Admin
Goals:
- Vendor verification ও approval
- Category governance
- Fraud/fake vendor control
- Report review & moderation

## 5) Scope (MVP)

### User Features
- Login ছাড়া product search
- Location-aware search (nearby first)
- Vendor listing cards with: name, distance, price, phone, FB, map
- Filter: distance, price range, category
- Quick actions: Call, Message, Open Map

### Vendor Features
- Registration + OTP verification
- Shop profile setup (name, address, map pin, phone, FB link)
- Product create/update/delete
- Category request submission
- Sub-category request submission
- Listing status view (Pending/Approved/Review)

### Admin Features
- Vendor approval queue
- Product moderation (optional MVP-lite)
- Category and sub-category approval queue
- Report management
- Vendor status change: Approved / Suspended / Review

## 6) Trust & Safety (Fake Vendor Prevention)
Vendor onboarding requirements:
1. Phone OTP verification
2. Shop map pin mandatory
3. Facebook/social link mandatory
4. Admin approval before public visibility

Report flow:
- User can report vendor/listing
- Report threshold hit করলে vendor `Review` mode এ যাবে
- Admin decision: restore / suspend

## 7) Category System
Hierarchy:
- Category -> Sub-category -> (Optional) Product tags

Examples:
- Clothing -> Pants -> Straight Pant
- Electronics -> Mouse -> Gaming Mouse

Vendor requests:
- New category request
- New sub-category request under existing category

Admin moderation:
- Approve/Reject with reason

## 8) Smart Category Suggestion (Phase 2)
Search logs analyze করে missing category detect করা:
- High-frequency unknown keyword
- Suggestion queue তৈরি
- Admin approve করলে category create

Example:
- Frequent search: `Oversized Hoodie`
- No existing category match
- Auto suggestion -> Admin approval -> New category

## 9) Business Model
Plans:
- Free: normal visibility
- Basic: slightly boosted ranking
- Premium: top ranking priority

Add-on:
- Product Boost (time-bound top placement)

## 10) Ranking Logic (Initial)
Search result ranking score (simple weighted):
- Relevance match (keyword/category)
- Distance (nearer higher)
- Vendor plan (Premium > Basic > Free)
- Freshness (recently updated listing)
- Vendor trust score (reports/verification quality)

## 11) Non-Functional Requirements
- Fast search response (< 1s target for cached queries)
- Mobile-first UI
- Bangla + English search keyword support
- Basic SEO for public search pages
- Audit logs for moderation actions

## 12) Suggested Tech Plan (Fits Your Next.js Project)
Current project: Next.js App Router

Recommended stack:
- Frontend: Next.js + Tailwind
- Backend API: Next.js Route Handlers
- DB: MongoDB Atlas
- ODM: Mongoose
- Auth/OTP: production SMS OTP provider integration
- Maps: Google Maps or Mapbox
- Search: MongoDB Atlas Search (MVP), then Elastic/Meilisearch later if needed

## 13) Image Storage Strategy (Low Cost / Free to Start)
Recommended production approach:
- Primary: Cloudinary (free tier to start, CDN + optimization built-in)
- Alternative low-cost: Cloudflare R2 + CDN (cheap at scale)

Storage rules:
- Store images in cloud storage only
- Store only image URL + metadata in MongoDB
- Upload max size and format validation (JPEG/PNG/WebP)
- Auto-compress and generate thumbnail for listing cards
- Keep vendor KYC/shop images in separate secure folder/bucket path

## 14) Production OTP Verification Design
Goal: fake vendor কমানো + reliable onboarding

Recommended flow:
1. Vendor enters phone number
2. System sends OTP via SMS provider
3. Vendor submits OTP
4. Verify OTP and mark `phoneVerified = true`
5. Apply rate-limit and retry limit

Production controls:
- OTP expiry: 2-5 minutes
- Retry limit: max 3 attempts per session
- Resend cooldown: 30-60 seconds
- Per-number daily cap to prevent abuse
- Store hashed OTP token (not plain OTP)
- Log attempts with IP/device fingerprint

Suggested OTP providers (choose by cost and delivery quality in Bangladesh):
- Local SMS gateway (often cheaper locally)
- Twilio/MessageBird (high reliability, usually higher cost)
- Firebase Phone Auth (fast to launch, check SMS cost by region)

## 15) bKash Payment API Integration (Subscription + Boost)
Use bKash for vendor payments only (not buyer checkout).

Use cases:
- Vendor buys Basic/Premium subscription
- Vendor purchases Boost campaign for product visibility

Integration flow:
1. Vendor selects plan/boost
2. System creates payment intent/order in DB
3. Redirect to bKash payment page/API flow
4. bKash callback/webhook hits your verification endpoint
5. Server verifies payment status with bKash execute/query API
6. On success: activate subscription/boost + store transaction reference
7. On failure/cancel: mark transaction failed/canceled

Data to store for reconciliation:
- vendorId
- planId or boostId
- amount, currency
- bKash paymentID, trxID
- status timeline (created/pending/success/failed/refunded)
- callback payload logs

Security checklist:
- Always verify payment server-to-server
- Idempotent callback handling (same callback twice safe)
- Signature/checksum validation where applicable
- Never trust frontend payment success alone

## 16) MVP Data Model (High-Level)
Core entities:
- User (optional for future auth)
- Vendor
- Shop
- Product
- ImageAsset
- Category
- SubCategory
- CategoryRequest
- VendorReport
- OTPAttempt
- SubscriptionPlan
- VendorSubscription
- BoostCampaign
- PaymentTransaction
- SearchLog

Key relationships:
- Vendor has one or many shops
- Shop has many products
- Product belongs to category + sub-category
- Vendor has many reports
- Vendor can submit many category requests
- Vendor has many payment transactions
- Shop/Product can have multiple image assets

## 17) Key Workflows

### Workflow 1: User Search
1. User enters product keyword
2. System detects location (or manual area input)
3. Results sorted by relevance + distance + plan
4. User taps Call/Message/Map

### Workflow 2: Vendor Onboarding
1. Vendor signup
2. OTP verify phone
3. Add shop details + map pin + FB link
4. Status set to Pending
5. Admin approves
6. Listings become public

### Workflow 3: Category Request
1. Vendor cannot find category
2. Submits request
3. Admin reviews request
4. Approved হলে category/sub-category published

### Workflow 4: Vendor Subscription Payment (bKash)
1. Vendor selects subscription or boost
2. System creates pending transaction
3. Vendor completes bKash payment
4. Callback verification succeeds
5. Subscription/boost activated instantly

## 18) Rollout Roadmap
- Phase 1: Dhaka launch (MVP)
- Phase 2: Bangladesh expansion
- Phase 3: Global vendor discovery

## 19) MVP Success Metrics
- Search-to-contact conversion rate
- Avg time to find vendor
- Weekly active search users
- Vendor approval turnaround time
- Fake vendor rate and suspension rate
- OTP success rate
- Payment success rate (bKash)

## 20) Clear One-Line Positioning
A platform where users search products and instantly find nearby vendors with phone, Facebook, and map location, while vendors can list products and request new categories to grow the marketplace.

## 21) Next Build Steps (Execution Order)
1. Define Mongoose models for core entities
2. Build public search API + search results page
3. Build vendor onboarding + OTP + pending workflow
4. Build admin approval dashboard
5. Add category request module
6. Add report and moderation system
7. Add bKash subscription and boost logic
8. Add image upload pipeline (Cloudinary or R2)
