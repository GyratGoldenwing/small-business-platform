# Core Platform Features
*Version 1.0 - January 2026*

## Design Philosophy

> "Give owners everything they need, but make it easy and not overwhelming for them to succeed."

**Guiding Principles:**
1. **Every feature must save time** — If it adds a task, cut it
2. **Compliance should feel automatic** — Reminders, not research
3. **One place, not five apps** — Unified experience
4. **Mobile-first for owners** — They're never at a desk
5. **Desktop power when needed** — Layout control, reporting, planning

---

## Platform Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      CORE PLATFORM                              │
│  (Shared across all business types)                             │
├─────────────────────────────────────────────────────────────────┤
│  Compliance Engine │ Operations Hub │ Social Hub │ Customer App │
└─────────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│  FOOD TRUCK   │   │ COTTAGE FOOD  │   │ MARKET VENDOR │
│    MODULE     │   │    MODULE     │   │    MODULE     │
└───────────────┘   └───────────────┘   └───────────────┘
```

---

## CORE PLATFORM FEATURES

### 1. Compliance Engine

**The #1 underserved need.** Owners are getting fined daily and spending $28K+/year navigating regulations.

| Feature | Description | User Value |
|---------|-------------|------------|
| **Permit Tracker** | Log all permits, licenses, certifications with expiration dates | Never miss a renewal |
| **Smart Reminders** | Automated alerts 90/60/30/7 days before expiration | No more surprise shutdowns |
| **Document Vault** | Store permit copies, inspection reports, certificates | Ready for any inspector |
| **Regulation Database** | State/county/city rules for their business type | Know what's legal where |
| **Renewal Workflows** | Step-by-step guides for each permit renewal | Less time in government offices |
| **Inspection Prep** | Checklists based on local health dept requirements | Pass inspections confidently |

**Key insight:** This isn't sexy, but it's the biggest pain point. No competitor does this well.

---

### 2. Operations Hub

**The daily command center.** Simple, fast, focused on what matters today.

#### 2a. Schedule & Location

| Feature | Description | User Value |
|---------|-------------|------------|
| **Weekly Planner** | Visual calendar for operating schedule | Plan the week at a glance |
| **Location Broadcast** | One-tap "I'm here" with auto-notifications | Customers always know where you are |
| **Route Planning** | For mobile businesses: map out stops, driving times | Optimize the day |
| **Event Booking** | Track events, applications, fees, requirements | Never miss an opportunity |
| **Hours Override** | Quick "closed today" or "open late" updates | Life happens |

#### 2b. Orders & Sales

| Feature | Description | User Value |
|---------|-------------|------------|
| **Order Queue** | Simple list of incoming orders | Focus on making food |
| **Quick Tickets** | One-tap common items for walk-ups | Speed up service |
| **Daily Summary** | Sales, top items, busy times | Know how the day went |
| **Payment Integration** | Connect existing Square/Stripe/etc | Keep your current setup |
| **Cash Tracking** | Log cash sales easily | Complete picture of revenue |

#### 2c. Inventory (Simple)

| Feature | Description | User Value |
|---------|-------------|------------|
| **Stock Alerts** | "Running low on X" notifications | Don't run out mid-service |
| **Shopping List** | Auto-generated from low stock | Faster store runs |
| **Waste Log** | Track spoilage for perishables | Understand true costs |
| **Supplier Contacts** | Quick-dial your regular suppliers | Everything in one place |

**Design note:** Inventory should be optional and lightweight. Many small operators don't need full inventory management — don't force it on them.

---

### 3. Social Hub

**Marketing without the work.** Auto-generate, schedule, post — one place.

| Feature | Description | User Value |
|---------|-------------|------------|
| **One-Click Location Post** | Auto-create "We're at [location] today!" posts | Instant visibility |
| **Menu Spotlight** | Quick post template for daily specials | Promote without designing |
| **Event Announcements** | "Catch us at [event] this weekend" templates | Drive event traffic |
| **Multi-Platform Posting** | Facebook, Instagram, X, TikTok from one screen | No app-switching |
| **Photo Library** | Store food photos for quick reuse | No hunting for images |
| **Customer Shoutouts** | Easy reshare of customer posts/tags | Social proof with one tap |
| **Review Aggregator** | See Google/Yelp/Facebook reviews in one feed | Know your reputation |
| **Response Templates** | Quick replies for common review types | Handle feedback fast |

**Key insight:** Social media should feel like pressing a button, not crafting a campaign.

---

### 4. Customer App

**How customers find, follow, and order from vendors.**

| Feature | Description | User Value (Customer) | User Value (Owner) |
|---------|-------------|----------------------|-------------------|
| **Live Map** | See operating vendors nearby | Find food fast | Get discovered |
| **Vendor Profiles** | Menu, photos, hours, story | Know what to expect | Showcase your brand |
| **Favorites** | Follow preferred vendors | Get notified when they're open | Build loyal base |
| **Location Alerts** | "Your favorite is nearby" push | Never miss them | Automatic marketing |
| **Order Ahead** | Place order, pick up ready | Skip the line | Smoother operations |
| **Wait Times** | Estimated time to order ready | Plan accordingly | Set expectations |
| **Reviews & Ratings** | Leave feedback after purchase | Help others decide | Build reputation |
| **Loyalty Program** | Points/stamps for repeat visits | Rewards for loyalty | Encourage return visits |

---

### 5. Dashboard & Insights

**The desktop power view.** Weekly planning, monthly analysis, big picture.

| Feature | Description | User Value |
|---------|-------------|------------|
| **Weekly Overview** | Schedule, expected sales, permit status | Plan the week |
| **Revenue Tracking** | Daily/weekly/monthly trends | Understand your business |
| **Location Performance** | Which spots generate most sales | Optimize your route |
| **Customer Insights** | Top customers, order patterns | Know your audience |
| **Compliance Status** | All permits at a glance, upcoming renewals | Peace of mind |
| **Seasonal Comparison** | This month vs last year | Plan for cycles |
| **Export Reports** | Download for accountant/taxes | Tax time made easier |

---

## VERTICAL-SPECIFIC MODULES

### Food Truck Module

| Feature | Description |
|---------|-------------|
| **Commissary Check-in** | Log required kitchen visits |
| **Parking Permit Zones** | Which permits cover which areas |
| **Proximity Alerts** | Warn if too close to restricted zones (schools, etc) |
| **Generator/Propane Log** | Track fuel for equipment |
| **Vehicle Maintenance** | Service reminders for the truck itself |
| **Health Score Display** | Easy access to display current rating |

### Cottage Food Module

| Feature | Description |
|---------|-------------|
| **Revenue Cap Tracker** | Monitor sales against state limits with warnings |
| **Allowed Products List** | What you can/can't sell in your state |
| **Label Generator** | Create compliant labels with required info |
| **Sales Channel Rules** | Where you can legally sell (farmers market, online, etc) |
| **Kitchen Inspection Prep** | Home kitchen compliance checklist |
| **Scaling Calculator** | When to consider commercial kitchen |

### Market Vendor Module

| Feature | Description |
|---------|-------------|
| **Market Calendar** | Which markets, which days, booth assignments |
| **Application Tracker** | Market applications, deadlines, fees, status |
| **Booth Inventory** | What to bring to each market |
| **Weather Integration** | Forecast for market days |
| **Setup Checklist** | Never forget the card reader again |
| **Market Performance** | Which markets are worth the fee |

---

## MVP FEATURE SET

**Phase 1: Prove the Core Value**

Focus on the features that address the biggest pain points with minimum complexity.

### MVP Owner Features (Mobile + Desktop)

| Priority | Feature | Rationale |
|----------|---------|-----------|
| **P0** | Permit Tracker + Reminders | #1 pain point, no good solution exists |
| **P0** | Location Broadcast | Customers need to find vendors |
| **P0** | Weekly Schedule | Basic operations |
| **P1** | One-Click Social Posts | Marketing without effort |
| **P1** | Daily Sales Log | Basic revenue tracking |
| **P1** | Document Vault | Store permits/certificates |
| **P2** | Order Queue | If demand exists |
| **P2** | Review Aggregator | Reputation awareness |

### MVP Customer Features (Mobile)

| Priority | Feature | Rationale |
|----------|---------|-----------|
| **P0** | Live Map | Core discovery |
| **P0** | Vendor Profiles | Basic info |
| **P0** | Favorites + Alerts | Retention |
| **P1** | Reviews | Social proof |
| **P2** | Order Ahead | If vendor demand exists |

### MVP Vertical Support

Start with **one vertical** to prove the model:

**Recommended: Food Trucks**
- Largest market
- Most vocal about pain points
- Clearest compliance needs
- Highest visibility for growth

Then expand to cottage food, then market vendors.

---

## FEATURE PRIORITY MATRIX

```
                    HIGH USER VALUE
                          │
         ┌────────────────┼────────────────┐
         │                │                │
         │  PERMIT        │  ONE-CLICK     │
         │  TRACKER       │  SOCIAL        │
         │                │                │
         │  LOCATION      │  ORDER         │
         │  BROADCAST     │  AHEAD         │
         │                │                │
LOW ─────┼────────────────┼────────────────┼───── HIGH
EFFORT   │                │                │      EFFORT
         │  DAILY SALES   │  FULL          │
         │  LOG           │  INVENTORY     │
         │                │                │
         │  FAVORITES     │  ANALYTICS     │
         │  + ALERTS      │  DASHBOARD     │
         │                │                │
         └────────────────┼────────────────┘
                          │
                    LOW USER VALUE
```

**MVP Focus:** Upper-left quadrant (High Value, Low Effort)

---

## WHAT WE'RE NOT BUILDING (YET)

To stay focused and avoid overwhelming users:

| Feature | Why Not Now |
|---------|-------------|
| Full POS system | Integrate with existing (Square, etc) instead |
| Accounting | Export to QuickBooks/Wave instead |
| Payroll | Most are solo operators; integrate later |
| Full inventory management | Too complex for MVP; keep it simple |
| AI menu suggestions | Nice to have, not pain point |
| Delivery integration | Complex; phase 2+ |
| Multi-location management | Grow into this |

---

## SUCCESS METRICS

### Owner Metrics
- Permits renewed on time (goal: 95%+)
- Time spent on compliance (goal: reduce by 50%)
- Social posts per week (goal: 3x increase)
- Daily active usage (goal: 80%+ of active businesses)

### Customer Metrics
- Vendors discovered per user
- Favorite follows
- Return visits to same vendor
- Order ahead adoption

### Business Metrics
- Owner retention (month-over-month)
- Customer app downloads
- Vendor signups
- Net Promoter Score

---

## NEXT STEPS

1. **Wireframes** — Sketch key screens for owner mobile app
2. **User Validation** — Show features to 5-10 food truck owners for feedback
3. **Technical Architecture** — How to build the modular platform
4. **Business Model** — How this makes money sustainably

---

## APPENDIX: Feature-to-Pain-Point Mapping

| User Pain Point | Platform Feature |
|----------------|------------------|
| "$28K/year on permits, constant fines" | Permit Tracker + Reminders |
| "Customers can't find us" | Location Broadcast + Live Map |
| "16-hour days, no time for social media" | One-Click Social Posts |
| "Regulators don't even know their own laws" | Regulation Database |
| "No idea if I'm hitting my sales cap" | Revenue Cap Tracker (Cottage) |
| "Need 5 different apps to run my business" | Unified Platform |
| "Equipment breaks, truck needs service" | Maintenance Reminders |
| "Weather kills my market days" | Weather Integration |
| "Booking events is the key to success" | Event Booking Tracker |
