# Owner App Wireframes
*Mobile-first design for food truck/cottage food/vendor owners*

---

## 1. Home Dashboard

The daily command center. Shows what matters RIGHT NOW.

```
┌─────────────────────────────────────┐
│  ≡  Small Biz Platform    [avatar] │
├─────────────────────────────────────┤
│                                     │
│  Good morning, Maria!               │
│                                     │
│  ┌─────────────────────────────┐   │
│  │  📍 YOU'RE CLOSED            │   │
│  │                              │   │
│  │  [ GO LIVE AT LOCATION ]    │   │
│  │                              │   │
│  └─────────────────────────────┘   │
│                                     │
│  TODAY'S SCHEDULE                   │
│  ┌─────────────────────────────┐   │
│  │  11:00 AM - 2:00 PM         │   │
│  │  📍 Downtown Food Park       │   │
│  │  ────────────────────────── │   │
│  │  5:00 PM - 9:00 PM          │   │
│  │  📍 Riverside Night Market   │   │
│  └─────────────────────────────┘   │
│                                     │
│  ⚠️  NEEDS ATTENTION               │
│  ┌─────────────────────────────┐   │
│  │  🔴 Health Permit            │   │
│  │     Expires in 12 days       │   │
│  │     [ RENEW NOW ]            │   │
│  ├─────────────────────────────┤   │
│  │  🟡 Business License         │   │
│  │     Expires in 45 days       │   │
│  └─────────────────────────────┘   │
│                                     │
│  QUICK ACTIONS                      │
│  ┌──────┐ ┌──────┐ ┌──────┐       │
│  │  📱  │ │  📋  │ │  📊  │       │
│  │ Post │ │Orders│ │ Sales│       │
│  └──────┘ └──────┘ └──────┘       │
│                                     │
├─────────────────────────────────────┤
│  🏠     📍      📱      ⚙️        │
│ Home  Location Social  Settings    │
└─────────────────────────────────────┘
```

### Design Notes:
- **GO LIVE button** is the most prominent element — this is the #1 action
- **Permit warnings** surface automatically when within 90 days of expiration
- **Today's schedule** pulled from weekly planner
- **Quick actions** provide one-tap access to common tasks
- Bottom nav keeps core functions always accessible

---

## 2. Location Broadcast Screen

One tap to tell customers where you are.

```
┌─────────────────────────────────────┐
│  ←  Go Live                         │
├─────────────────────────────────────┤
│                                     │
│  ┌─────────────────────────────┐   │
│  │                             │   │
│  │      [ MAP VIEW ]           │   │
│  │                             │   │
│  │         📍                  │   │
│  │    Current Location         │   │
│  │                             │   │
│  │                             │   │
│  └─────────────────────────────┘   │
│                                     │
│  📍 1847 Main Street               │
│     Downtown Food Park              │
│     [ USE DIFFERENT LOCATION ]      │
│                                     │
│  ─────────────────────────────────  │
│                                     │
│  OPERATING HOURS TODAY              │
│  ┌─────────────────────────────┐   │
│  │  Start    [11:00 AM  ▼]     │   │
│  │  End      [ 2:00 PM  ▼]     │   │
│  └─────────────────────────────┘   │
│                                     │
│  NOTIFY CUSTOMERS                   │
│  ┌─────────────────────────────┐   │
│  │  ☑️  Push notification       │   │
│  │  ☑️  Post to social media    │   │
│  │  ☐  Include today's special  │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │                             │   │
│  │     [ 🟢 GO LIVE NOW ]      │   │
│  │                             │   │
│  └─────────────────────────────┘   │
│                                     │
└─────────────────────────────────────┘
```

### Design Notes:
- **Auto-detects location** via GPS, but allows override
- **One tap** broadcasts to customers AND social media
- **Saved locations** for frequent spots (dropdown)
- Large, satisfying "GO LIVE" button
- Checkboxes let owner control notification channels

---

## 3. Permit Tracker

The compliance command center.

```
┌─────────────────────────────────────┐
│  ←  Permits & Licenses              │
├─────────────────────────────────────┤
│                                     │
│  COMPLIANCE STATUS                  │
│  ┌─────────────────────────────┐   │
│  │  ████████████░░░░  75%      │   │
│  │  3 of 4 permits current     │   │
│  └─────────────────────────────┘   │
│                                     │
│  ⚠️  ACTION REQUIRED               │
│  ┌─────────────────────────────┐   │
│  │  🔴 Health Permit            │   │
│  │     Expires: Jan 29, 2026    │   │
│  │     12 days remaining        │   │
│  │                              │   │
│  │  [ VIEW ] [ START RENEWAL ] │   │
│  └─────────────────────────────┘   │
│                                     │
│  ✓ CURRENT                         │
│  ┌─────────────────────────────┐   │
│  │  🟢 Business License     >  │   │
│  │     Expires: Mar 15, 2026   │   │
│  ├─────────────────────────────┤   │
│  │  🟢 Fire Safety Cert     >  │   │
│  │     Expires: Aug 22, 2026   │   │
│  ├─────────────────────────────┤   │
│  │  🟢 Seller's Permit      >  │   │
│  │     Expires: Dec 31, 2026   │   │
│  └─────────────────────────────┘   │
│                                     │
│  📄 DOCUMENTS                       │
│  ┌─────────────────────────────┐   │
│  │  View all stored documents  │   │
│  │  (12 files)              >  │   │
│  └─────────────────────────────┘   │
│                                     │
│  [ + ADD NEW PERMIT ]              │
│                                     │
└─────────────────────────────────────┘
```

### Design Notes:
- **Visual progress bar** for at-a-glance compliance status
- **Action required** section surfaces urgent items
- **Color coding**: Red (<30 days), Yellow (30-60), Green (60+)
- Tap any permit to see details, documents, renewal steps
- **Document vault** accessible from this screen

---

## 4. Permit Detail View

What you see when you tap a permit.

```
┌─────────────────────────────────────┐
│  ←  Health Permit                   │
├─────────────────────────────────────┤
│                                     │
│  ┌─────────────────────────────┐   │
│  │  🔴 EXPIRES IN 12 DAYS       │   │
│  │     January 29, 2026         │   │
│  └─────────────────────────────┘   │
│                                     │
│  PERMIT DETAILS                     │
│  ─────────────────────────────────  │
│  Permit #:     HP-2025-84723       │
│  Issued:       January 29, 2025    │
│  Issuing Body: County Health Dept  │
│  Fee:          $175/year           │
│                                     │
│  STORED DOCUMENTS                   │
│  ┌─────────────────────────────┐   │
│  │  📄 health_permit_2025.pdf  │   │
│  │  📄 inspection_oct_2025.pdf │   │
│  │  [ + ADD DOCUMENT ]         │   │
│  └─────────────────────────────┘   │
│                                     │
│  RENEWAL STEPS                      │
│  ┌─────────────────────────────┐   │
│  │  ☐ 1. Schedule inspection   │   │
│  │  ☐ 2. Pass inspection       │   │
│  │  ☐ 3. Pay renewal fee       │   │
│  │  ☐ 4. Receive new permit    │   │
│  └─────────────────────────────┘   │
│                                     │
│  CONTACT                            │
│  ┌─────────────────────────────┐   │
│  │  County Health Department   │   │
│  │  📞 (555) 123-4567          │   │
│  │  🌐 health.county.gov       │   │
│  └─────────────────────────────┘   │
│                                     │
│  [ START RENEWAL PROCESS ]         │
│                                     │
└─────────────────────────────────────┘
```

### Design Notes:
- **Renewal checklist** guides owner through process
- **Documents** stored right with the permit
- **Contact info** for issuing body — no hunting for phone numbers
- Fee displayed so owner can budget

---

## 5. Social Hub

One-click posting to all platforms.

```
┌─────────────────────────────────────┐
│  ←  Social Hub                      │
├─────────────────────────────────────┤
│                                     │
│  QUICK POST                         │
│  ┌──────┐ ┌──────┐ ┌──────┐       │
│  │  📍  │ │  🍔  │ │  🎉  │       │
│  │We're │ │Daily │ │Event │       │
│  │ Here │ │Specl │ │ Ann. │       │
│  └──────┘ └──────┘ └──────┘       │
│                                     │
│  ─────────────────────────────────  │
│                                     │
│  POST TO:                           │
│  ┌─────────────────────────────┐   │
│  │  ☑️  📘 Facebook             │   │
│  │  ☑️  📸 Instagram            │   │
│  │  ☐  🐦 X (Twitter)           │   │
│  │  ☐  🎵 TikTok                │   │
│  └─────────────────────────────┘   │
│                                     │
│  COMPOSE                            │
│  ┌─────────────────────────────┐   │
│  │  We're open at Downtown     │   │
│  │  Food Park until 2pm!       │   │
│  │  Come grab your favorite    │   │
│  │  tacos! 🌮                   │   │
│  │                              │   │
│  │  #foodtruck #tacos #dtla    │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │  [ 📷 Add Photo ]           │   │
│  │  ┌─────┐ ┌─────┐ ┌─────┐   │   │
│  │  │ img │ │ img │ │ img │   │   │
│  │  └─────┘ └─────┘ └─────┘   │   │
│  │   Recent photos              │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │      [ POST NOW ]           │   │
│  └─────────────────────────────┘   │
│                                     │
│  [ Schedule for later ]            │
│                                     │
└─────────────────────────────────────┘
```

### Design Notes:
- **Quick Post templates** — "We're Here" auto-fills with current location
- **Platform checkboxes** — post to multiple at once
- **Recent photos** from camera roll for quick access
- **Auto-generated text** that owner can edit
- Schedule option for planning ahead

---

## 6. Weekly Schedule

Planning view for the week ahead.

```
┌─────────────────────────────────────┐
│  ←  Weekly Schedule                 │
├─────────────────────────────────────┤
│                                     │
│  ◀  Jan 13 - Jan 19, 2026  ▶       │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ MON 13                      │   │
│  │ ░░░░░░░░░░░░░░░░░░░░░░░░░░ │   │
│  │ (no events)                 │   │
│  ├─────────────────────────────┤   │
│  │ TUE 14                      │   │
│  │ ████████░░░░░░░░████████░░ │   │
│  │ 11am-2pm Downtown Park      │   │
│  │ 5pm-9pm Riverside Market    │   │
│  ├─────────────────────────────┤   │
│  │ WED 15                      │   │
│  │ ░░░░░░░░████████░░░░░░░░░░ │   │
│  │ 12pm-3pm Office District    │   │
│  ├─────────────────────────────┤   │
│  │ THU 16                      │   │
│  │ ████████░░░░░░░░░░░░░░░░░░ │   │
│  │ 11am-2pm Downtown Park      │   │
│  ├─────────────────────────────┤   │
│  │ FRI 17                      │   │
│  │ ░░░░░░░░░░░░████████████░░ │   │
│  │ 4pm-10pm Friday Night Mkt   │   │
│  ├─────────────────────────────┤   │
│  │ SAT 18                      │   │
│  │ ████████████████░░░░░░░░░░ │   │
│  │ 8am-4pm Farmers Market      │   │
│  ├─────────────────────────────┤   │
│  │ SUN 19                      │   │
│  │ ░░░░░░░░░░░░░░░░░░░░░░░░░░ │   │
│  │ (closed)                    │   │
│  └─────────────────────────────┘   │
│                                     │
│  [ + ADD TIME SLOT ]               │
│                                     │
└─────────────────────────────────────┘
```

### Design Notes:
- **Visual timeline** shows operating hours at a glance
- **Tap any slot** to edit location, hours, or delete
- **Week navigation** with arrows
- Schedule automatically shows in customer app
- Can copy a week template for recurring schedules

---

## 7. Daily Sales Log

Simple tracking without POS complexity.

```
┌─────────────────────────────────────┐
│  ←  Today's Sales                   │
├─────────────────────────────────────┤
│                                     │
│  TUESDAY, JAN 14                    │
│  ┌─────────────────────────────┐   │
│  │      $ 847.50               │   │
│  │      Total Sales            │   │
│  └─────────────────────────────┘   │
│                                     │
│  BY PAYMENT TYPE                    │
│  ┌─────────────────────────────┐   │
│  │  💳 Card (Square)   $623.50 │   │
│  │  💵 Cash            $224.00 │   │
│  └─────────────────────────────┘   │
│                                     │
│  TRANSACTIONS                       │
│  ┌─────────────────────────────┐   │
│  │  2:34 PM  💳  $18.50       │   │
│  │  2:22 PM  💵  $12.00       │   │
│  │  2:15 PM  💳  $24.00       │   │
│  │  2:01 PM  💳  $15.50       │   │
│  │  1:48 PM  💵  $22.00       │   │
│  │  ...                        │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │  [ + LOG CASH SALE ]        │   │
│  └─────────────────────────────┘   │
│                                     │
│  Card sales auto-sync from Square  │
│                                     │
└─────────────────────────────────────┘
```

### Design Notes:
- **Auto-sync** with Square/Stripe for card transactions
- **Manual entry** for cash sales only
- Simple log, not full POS
- Daily/weekly/monthly views available

---

## 8. Settings & Profile

Business info and app configuration.

```
┌─────────────────────────────────────┐
│  ←  Settings                        │
├─────────────────────────────────────┤
│                                     │
│  ┌─────────────────────────────┐   │
│  │  [  LOGO  ]  Maria's Tacos  │   │
│  │             Food Truck      │   │
│  │             [ Edit Profile ]│   │
│  └─────────────────────────────┘   │
│                                     │
│  BUSINESS                           │
│  ┌─────────────────────────────┐   │
│  │  Business Info           >  │   │
│  │  Menu & Pricing          >  │   │
│  │  Saved Locations         >  │   │
│  │  Operating Hours         >  │   │
│  └─────────────────────────────┘   │
│                                     │
│  INTEGRATIONS                       │
│  ┌─────────────────────────────┐   │
│  │  Square POS         ✓ Connected│
│  │  Facebook           ✓ Connected│
│  │  Instagram          ✓ Connected│
│  │  X (Twitter)        Connect >│
│  └─────────────────────────────┘   │
│                                     │
│  NOTIFICATIONS                      │
│  ┌─────────────────────────────┐   │
│  │  Permit Reminders        ✓  │   │
│  │  Order Notifications     ✓  │   │
│  │  Customer Messages       ✓  │   │
│  │  Weekly Summary          ✓  │   │
│  └─────────────────────────────┘   │
│                                     │
│  COMPLIANCE                         │
│  ┌─────────────────────────────┐   │
│  │  My State: California    >  │   │
│  │  Business Type: Food Truck> │   │
│  └─────────────────────────────┘   │
│                                     │
│  [ Log Out ]                       │
│                                     │
└─────────────────────────────────────┘
```

### Design Notes:
- **Profile** visible to customers
- **Integrations** connect POS and social accounts
- **State/business type** determines compliance rules
- Notification preferences customizable

---

## Navigation Structure

```
HOME (Dashboard)
├── Go Live → Location Broadcast
├── Today's Schedule → Schedule Detail
├── Permit Warning → Permit Detail
└── Quick Actions
    ├── Post → Social Hub
    ├── Orders → Order Queue
    └── Sales → Daily Sales

LOCATION (Tab)
├── Go Live
├── Current Status
└── Saved Locations

SOCIAL (Tab)
├── Quick Post
├── Compose Custom
├── Scheduled Posts
└── Review Feed

SETTINGS (Tab)
├── Profile
├── Business Info
├── Integrations
├── Notifications
└── Compliance Settings
```

---

## Interaction Patterns

### Primary Actions
- Large, colored buttons for primary actions (Go Live, Post, Renew)
- Always visible, never buried

### Warnings & Alerts
- Red badges for urgent (permit expiring <30 days)
- Yellow badges for attention needed (30-60 days)
- Displayed on home dashboard prominently

### One-Tap Flows
- "Go Live" → confirms location → broadcasts to all channels
- "Quick Post" → auto-fills template → one tap to publish
- "Renew" → opens checklist → guides through process

### Data Entry
- Minimize typing — use dropdowns, templates, auto-fill
- Camera for document capture
- GPS for location detection
