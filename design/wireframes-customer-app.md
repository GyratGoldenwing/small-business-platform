# Customer App Wireframes
*Mobile app for discovering and ordering from food trucks, cottage food vendors, and market sellers*

---

## 1. Map View (Home)

The primary discovery experience.

```
┌─────────────────────────────────────┐
│  🔍 Search food, vendors...    [≡] │
├─────────────────────────────────────┤
│                                     │
│  ┌─────────────────────────────┐   │
│  │                             │   │
│  │         [ MAP ]             │   │
│  │                             │   │
│  │    🚚        🚚             │   │
│  │                             │   │
│  │         📍                  │   │
│  │        YOU                  │   │
│  │              🚚             │   │
│  │                             │   │
│  │    🚚                       │   │
│  │                             │   │
│  │                      🚚     │   │
│  │                             │   │
│  └─────────────────────────────┘   │
│                                     │
│  OPEN NOW NEAR YOU                  │
│  ┌─────────────────────────────┐   │
│  │ ┌─────┐                     │   │
│  │ │[img]│  Maria's Tacos      │   │
│  │ │     │  ⭐ 4.8 (234)       │   │
│  │ └─────┘  0.3 mi · Open til 2pm │
│  ├─────────────────────────────┤   │
│  │ ┌─────┐                     │   │
│  │ │[img]│  Seoul Kitchen      │   │
│  │ │     │  ⭐ 4.6 (189)       │   │
│  │ └─────┘  0.5 mi · Open til 3pm │
│  ├─────────────────────────────┤   │
│  │ ┌─────┐                     │   │
│  │ │[img]│  Sweet Bee Bakery   │   │
│  │ │     │  ⭐ 4.9 (156)       │   │
│  │ └─────┘  0.8 mi · Open til 4pm │
│  └─────────────────────────────┘   │
│                                     │
├─────────────────────────────────────┤
│  🗺️     ❤️      🔔      👤        │
│ Explore Favorites Alerts  Profile  │
└─────────────────────────────────────┘
```

### Design Notes:
- **Map dominates** — visual discovery is primary
- **Truck icons** show real-time locations
- **List below** shows nearest open vendors
- **Search** filters by food type, name, cuisine
- Tap truck icon or list item → Vendor Profile

---

## 2. Vendor Profile

What customers see when they tap a vendor.

```
┌─────────────────────────────────────┐
│  ←                          ❤️  ⋮  │
├─────────────────────────────────────┤
│  ┌─────────────────────────────┐   │
│  │                             │   │
│  │      [ HERO IMAGE ]         │   │
│  │                             │   │
│  │                             │   │
│  └─────────────────────────────┘   │
│                                     │
│  Maria's Tacos                      │
│  🚚 Food Truck · Mexican            │
│  ⭐ 4.8 (234 reviews)               │
│                                     │
│  ┌─────────────────────────────┐   │
│  │  🟢 OPEN NOW                 │   │
│  │  📍 Downtown Food Park       │   │
│  │  ⏰ Until 2:00 PM            │   │
│  │  📏 0.3 miles away           │   │
│  │                              │   │
│  │  [ GET DIRECTIONS ]         │   │
│  └─────────────────────────────┘   │
│                                     │
│  ─────────────────────────────────  │
│  MENU    PHOTOS    REVIEWS    INFO  │
│  ─────────────────────────────────  │
│                                     │
│  POPULAR ITEMS                      │
│  ┌─────────────────────────────┐   │
│  │  Carne Asada Taco      $4.50│   │
│  │  Street corn, cilantro      │   │
│  ├─────────────────────────────┤   │
│  │  Al Pastor Burrito    $12.00│   │
│  │  Rice, beans, guac          │   │
│  ├─────────────────────────────┤   │
│  │  Chips & Guac          $6.00│   │
│  │  Fresh made daily           │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │     [ ORDER AHEAD ]         │   │
│  └─────────────────────────────┘   │
│                                     │
└─────────────────────────────────────┘
```

### Design Notes:
- **Status prominent** — is it open, where, until when
- **Distance** helps customer decide if it's reachable
- **Menu preview** with prices
- **Order ahead** button if enabled by vendor
- **Favorite heart** to follow this vendor

---

## 3. Vendor Profile - Schedule Tab

See when and where the vendor will be.

```
┌─────────────────────────────────────┐
│  ←  Maria's Tacos           ❤️  ⋮  │
├─────────────────────────────────────┤
│                                     │
│  ─────────────────────────────────  │
│  MENU    PHOTOS    REVIEWS    INFO  │
│  ═══════════════════════════════════│
│  ─────────────────────────────────  │
│                                     │
│  THIS WEEK'S SCHEDULE               │
│                                     │
│  ┌─────────────────────────────┐   │
│  │  TODAY · Tue, Jan 14        │   │
│  │  ├─ 11am-2pm                │   │
│  │  │  📍 Downtown Food Park   │   │
│  │  │     [ Get Directions ]   │   │
│  │  │                          │   │
│  │  └─ 5pm-9pm                 │   │
│  │     📍 Riverside Market     │   │
│  │        [ Get Directions ]   │   │
│  ├─────────────────────────────┤   │
│  │  Wed, Jan 15                │   │
│  │  └─ 12pm-3pm                │   │
│  │     📍 Office District      │   │
│  ├─────────────────────────────┤   │
│  │  Thu, Jan 16                │   │
│  │  └─ 11am-2pm                │   │
│  │     📍 Downtown Food Park   │   │
│  ├─────────────────────────────┤   │
│  │  Fri, Jan 17                │   │
│  │  └─ 4pm-10pm                │   │
│  │     📍 Friday Night Market  │   │
│  ├─────────────────────────────┤   │
│  │  Sat, Jan 18                │   │
│  │  └─ 8am-4pm                 │   │
│  │     📍 Farmers Market       │   │
│  └─────────────────────────────┘   │
│                                     │
│  🔔 Get notified when they're near │
│                                     │
└─────────────────────────────────────┘
```

### Design Notes:
- **Weekly view** so customers can plan
- **Directions link** for each location
- **Today highlighted** at top
- Notification prompt to encourage following

---

## 4. Favorites

Vendors you follow.

```
┌─────────────────────────────────────┐
│  Favorites                     [≡]  │
├─────────────────────────────────────┤
│                                     │
│  🔔 OPEN NOW                        │
│  ┌─────────────────────────────┐   │
│  │ ┌─────┐                     │   │
│  │ │[img]│  Maria's Tacos      │   │
│  │ │ 🟢  │  📍 Downtown Park    │   │
│  │ └─────┘  0.3 mi · til 2pm   │   │
│  └─────────────────────────────┘   │
│                                     │
│  📅 COMING UP TODAY                 │
│  ┌─────────────────────────────┐   │
│  │ ┌─────┐                     │   │
│  │ │[img]│  Seoul Kitchen      │   │
│  │ │ ⏰  │  Opens 5pm          │   │
│  │ └─────┘  Riverside Market   │   │
│  └─────────────────────────────┘   │
│                                     │
│  😴 CLOSED TODAY                    │
│  ┌─────────────────────────────┐   │
│  │ ┌─────┐                     │   │
│  │ │[img]│  Sweet Bee Bakery   │   │
│  │ │     │  Next: Thu 9am      │   │
│  │ └─────┘  Farmers Market     │   │
│  ├─────────────────────────────┤   │
│  │ ┌─────┐                     │   │
│  │ │[img]│  Burger Bus         │   │
│  │ │     │  Next: Sat 11am     │   │
│  │ └─────┘  Food Truck Rally   │   │
│  └─────────────────────────────┘   │
│                                     │
├─────────────────────────────────────┤
│  🗺️     ❤️      🔔      👤        │
│ Explore Favorites Alerts  Profile  │
└─────────────────────────────────────┘
```

### Design Notes:
- **Grouped by status** — open now, coming up, closed
- **Open vendors** at top for quick action
- Shows **next appearance** for closed vendors
- One tap to view profile or get directions

---

## 5. Alerts / Notifications

Push notifications and in-app alerts.

```
┌─────────────────────────────────────┐
│  Notifications                      │
├─────────────────────────────────────┤
│                                     │
│  TODAY                              │
│  ┌─────────────────────────────┐   │
│  │  🚚 Maria's Tacos is nearby! │   │
│  │  Now open at Downtown Park   │   │
│  │  0.3 miles · Open til 2pm    │   │
│  │                      2m ago  │   │
│  ├─────────────────────────────┤   │
│  │  🎉 Seoul Kitchen            │   │
│  │  "New item: Spicy Pork Bao!" │   │
│  │                      1h ago  │   │
│  └─────────────────────────────┘   │
│                                     │
│  YESTERDAY                          │
│  ┌─────────────────────────────┐   │
│  │  📍 Sweet Bee Bakery         │   │
│  │  Will be at Farmers Market   │   │
│  │  Saturday 8am-4pm            │   │
│  │                     1d ago   │   │
│  ├─────────────────────────────┤   │
│  │  ⭐ Rate your visit          │   │
│  │  How was Maria's Tacos?      │   │
│  │  [ Leave Review ]            │   │
│  │                     1d ago   │   │
│  └─────────────────────────────┘   │
│                                     │
│  NOTIFICATION SETTINGS              │
│  ┌─────────────────────────────┐   │
│  │  Favorites nearby       ✓   │   │
│  │  New menu items         ✓   │   │
│  │  Weekly schedule        ☐   │   │
│  │  Promotions             ☐   │   │
│  └─────────────────────────────┘   │
│                                     │
├─────────────────────────────────────┤
│  🗺️     ❤️      🔔      👤        │
│ Explore Favorites Alerts  Profile  │
└─────────────────────────────────────┘
```

### Design Notes:
- **"Nearby" alerts** are the key value prop — know when favorites are close
- **Review prompts** after visits
- **Settings** let users control notification types
- Grouped by time for easy scanning

---

## 6. Order Ahead

Simple ordering flow.

```
┌─────────────────────────────────────┐
│  ←  Order from Maria's Tacos       │
├─────────────────────────────────────┤
│                                     │
│  PICKUP TIME                        │
│  ┌─────────────────────────────┐   │
│  │  ⏰ Ready in ~15 min         │   │
│  │  📍 Downtown Food Park       │   │
│  └─────────────────────────────┘   │
│                                     │
│  YOUR ORDER                         │
│  ┌─────────────────────────────┐   │
│  │  2x Carne Asada Taco   $9.00│   │
│  │     [ - ]  2  [ + ]         │   │
│  ├─────────────────────────────┤   │
│  │  1x Al Pastor Burrito $12.00│   │
│  │     [ - ]  1  [ + ]         │   │
│  ├─────────────────────────────┤   │
│  │  1x Horchata           $4.00│   │
│  │     [ - ]  1  [ + ]         │   │
│  └─────────────────────────────┘   │
│                                     │
│  [ + ADD MORE ITEMS ]              │
│                                     │
│  ─────────────────────────────────  │
│                                     │
│  ADD A NOTE                         │
│  ┌─────────────────────────────┐   │
│  │  Extra salsa please         │   │
│  └─────────────────────────────┘   │
│                                     │
│  ─────────────────────────────────  │
│  Subtotal                    $25.00 │
│  Tax                          $2.19 │
│  ─────────────────────────────────  │
│  Total                       $27.19 │
│                                     │
│  ┌─────────────────────────────┐   │
│  │  💳 •••• 4242        [Edit] │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │    [ PLACE ORDER $27.19 ]   │   │
│  └─────────────────────────────┘   │
│                                     │
└─────────────────────────────────────┘
```

### Design Notes:
- **Pickup time estimate** shown upfront
- **Simple quantity controls**
- **Notes field** for special requests
- **Saved payment** for quick checkout
- Order goes to vendor's queue

---

## 7. Order Confirmation / Status

After placing order.

```
┌─────────────────────────────────────┐
│  ←  Order Status                   │
├─────────────────────────────────────┤
│                                     │
│           ┌───────────┐            │
│           │    ✓      │            │
│           │  ORDER    │            │
│           │ CONFIRMED │            │
│           └───────────┘            │
│                                     │
│  Order #1847                        │
│                                     │
│  ┌─────────────────────────────┐   │
│  │  ● Order Received           │   │
│  │  │                          │   │
│  │  ○ Being Prepared           │   │
│  │  │                          │   │
│  │  ○ Ready for Pickup         │   │
│  └─────────────────────────────┘   │
│                                     │
│  ESTIMATED READY                    │
│  ┌─────────────────────────────┐   │
│  │       12:45 PM              │   │
│  │       ~12 minutes           │   │
│  └─────────────────────────────┘   │
│                                     │
│  PICKUP LOCATION                    │
│  ┌─────────────────────────────┐   │
│  │  📍 Downtown Food Park       │   │
│  │  1847 Main Street           │   │
│  │  [ GET DIRECTIONS ]         │   │
│  └─────────────────────────────┘   │
│                                     │
│  YOUR ORDER                         │
│  ┌─────────────────────────────┐   │
│  │  2x Carne Asada Taco        │   │
│  │  1x Al Pastor Burrito       │   │
│  │  1x Horchata                │   │
│  │  ─────────────────────────  │   │
│  │  Total: $27.19              │   │
│  └─────────────────────────────┘   │
│                                     │
│  🔔 We'll notify you when ready    │
│                                     │
└─────────────────────────────────────┘
```

### Design Notes:
- **Progress indicator** shows order status
- **Time estimate** prominently displayed
- **Push notification** when ready
- Can show this from notification tap

---

## 8. Reviews

Leave feedback after visiting.

```
┌─────────────────────────────────────┐
│  ←  Review Maria's Tacos           │
├─────────────────────────────────────┤
│                                     │
│  ┌─────────────────────────────┐   │
│  │        [ LOGO ]             │   │
│  │     Maria's Tacos           │   │
│  │     Visited Jan 14, 2026    │   │
│  └─────────────────────────────┘   │
│                                     │
│  HOW WAS YOUR EXPERIENCE?           │
│                                     │
│  ┌─────────────────────────────┐   │
│  │                             │   │
│  │    ★  ★  ★  ★  ☆           │   │
│  │         4 stars             │   │
│  │                             │   │
│  └─────────────────────────────┘   │
│                                     │
│  WHAT STOOD OUT?                    │
│  ┌──────┐ ┌──────┐ ┌──────┐       │
│  │ 🌮   │ │ 😊   │ │ ⚡   │       │
│  │Great │ │Friend│ │ Fast │       │
│  │ Food │ │ -ly  │ │Servc │       │
│  └──────┘ └──────┘ └──────┘       │
│  ┌──────┐ ┌──────┐ ┌──────┐       │
│  │ 💰   │ │ 📍   │ │ 🧹   │       │
│  │Good  │ │ Easy │ │Clean │       │
│  │Value │ │ Find │ │      │       │
│  └──────┘ └──────┘ └──────┘       │
│                                     │
│  ADD A COMMENT (optional)           │
│  ┌─────────────────────────────┐   │
│  │  Best tacos in downtown!    │   │
│  │  The al pastor was perfect. │   │
│  │                              │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │    [ SUBMIT REVIEW ]        │   │
│  └─────────────────────────────┘   │
│                                     │
└─────────────────────────────────────┘
```

### Design Notes:
- **Star rating** is primary
- **Quick tags** for common feedback (reduces typing)
- **Optional comment** for details
- Simple, fast to complete

---

## 9. Search & Filter

Finding specific vendors or food.

```
┌─────────────────────────────────────┐
│  ←  🔍 tacos                       │
├─────────────────────────────────────┤
│                                     │
│  FILTERS                            │
│  ┌──────┐ ┌──────┐ ┌──────┐       │
│  │ Open │ │ Near │ │Rating│       │
│  │ Now  │ │ Me   │ │ 4+   │       │
│  └──────┘ └──────┘ └──────┘       │
│                                     │
│  CUISINE                            │
│  ┌──────┐ ┌──────┐ ┌──────┐       │
│  │ 🌮   │ │ 🍔   │ │ 🍜   │       │
│  │Mexicn│ │Burger│ │ Asian│       │
│  └──────┘ └──────┘ └──────┘       │
│  ┌──────┐ ┌──────┐ ┌──────┐       │
│  │ 🍕   │ │ 🥗   │ │ 🧁   │       │
│  │ Pizza│ │Healthy│ │Dessrt│       │
│  └──────┘ └──────┘ └──────┘       │
│                                     │
│  ─────────────────────────────────  │
│                                     │
│  12 RESULTS FOR "tacos"             │
│  ┌─────────────────────────────┐   │
│  │ ┌─────┐                     │   │
│  │ │[img]│  Maria's Tacos      │   │
│  │ │ 🟢  │  ⭐ 4.8 · 0.3 mi     │   │
│  │ └─────┘  Mexican · $$       │   │
│  ├─────────────────────────────┤   │
│  │ ┌─────┐                     │   │
│  │ │[img]│  Taco Libre         │   │
│  │ │ 🟢  │  ⭐ 4.5 · 0.7 mi     │   │
│  │ └─────┘  Mexican · $        │   │
│  ├─────────────────────────────┤   │
│  │ ┌─────┐                     │   │
│  │ │[img]│  El Fuego Truck     │   │
│  │ │ ⚫  │  ⭐ 4.7 · 1.2 mi     │   │
│  │ └─────┘  Opens 5pm · $$     │   │
│  └─────────────────────────────┘   │
│                                     │
└─────────────────────────────────────┘
```

### Design Notes:
- **Filter chips** for quick refinement
- **Cuisine categories** for browsing
- **Results show** open status, rating, distance, price range
- Open vendors sorted to top

---

## 10. Customer Profile

Account settings and order history.

```
┌─────────────────────────────────────┐
│  Profile                           │
├─────────────────────────────────────┤
│                                     │
│  ┌─────────────────────────────┐   │
│  │     [ AVATAR ]              │   │
│  │     Alex Johnson            │   │
│  │     alex@email.com          │   │
│  │     [ Edit Profile ]        │   │
│  └─────────────────────────────┘   │
│                                     │
│  ─────────────────────────────────  │
│                                     │
│  ORDER HISTORY                      │
│  ┌─────────────────────────────┐   │
│  │  Jan 14 · Maria's Tacos     │   │
│  │  $27.19 · 3 items        >  │   │
│  ├─────────────────────────────┤   │
│  │  Jan 10 · Seoul Kitchen     │   │
│  │  $18.50 · 2 items        >  │   │
│  ├─────────────────────────────┤   │
│  │  Jan 7 · Sweet Bee Bakery   │   │
│  │  $24.00 · 6 items        >  │   │
│  └─────────────────────────────┘   │
│  [ View All Orders ]               │
│                                     │
│  ─────────────────────────────────  │
│                                     │
│  PAYMENT METHODS                    │
│  ┌─────────────────────────────┐   │
│  │  💳 •••• 4242            >  │   │
│  │  [ + Add Payment Method ]   │   │
│  └─────────────────────────────┘   │
│                                     │
│  SETTINGS                           │
│  ┌─────────────────────────────┐   │
│  │  Notifications           >  │   │
│  │  Privacy                 >  │   │
│  │  Help & Support          >  │   │
│  └─────────────────────────────┘   │
│                                     │
│  [ Log Out ]                       │
│                                     │
├─────────────────────────────────────┤
│  🗺️     ❤️      🔔      👤        │
│ Explore Favorites Alerts  Profile  │
└─────────────────────────────────────┘
```

### Design Notes:
- **Order history** for reordering favorites
- **Payment management** for quick checkout
- **Notification settings** accessible here too

---

## Navigation Flow

```
EXPLORE (Map Tab)
├── Search → Search Results
├── Tap Truck → Vendor Profile
│   ├── Menu Tab
│   ├── Photos Tab
│   ├── Reviews Tab
│   ├── Schedule Tab
│   └── Order Ahead → Order Flow → Confirmation
└── Filter → Filtered Results

FAVORITES (Tab)
├── Open Now → Vendor Profile
├── Coming Up → Vendor Profile
└── Closed → Vendor Profile

ALERTS (Tab)
├── Nearby Alert → Vendor Profile
├── Review Prompt → Review Flow
└── Settings → Notification Preferences

PROFILE (Tab)
├── Order History → Order Detail
├── Payment Methods → Add/Edit
└── Settings
```

---

## Push Notification Types

| Notification | Trigger | Content |
|-------------|---------|---------|
| Favorite Nearby | Favorited vendor goes live within 1mi | "Maria's Tacos is nearby! Open at Downtown Park until 2pm" |
| Order Ready | Vendor marks order ready | "Your order from Maria's Tacos is ready for pickup!" |
| Review Prompt | 2 hours after order pickup | "How was Maria's Tacos? Leave a review" |
| New at Favorite | Vendor posts menu update | "Maria's Tacos: New item - Birria Tacos!" |
| Schedule Reminder | Morning of favorited vendor's open day | "Seoul Kitchen is open today 11am-3pm at Food Park" |

---

## Key Interactions

### Discovery
- **Map is primary** — see what's around you
- **List view** as secondary option
- **Search** for specific cravings

### Following
- **Heart = Follow** — get notified when they're nearby
- **Favorites tab** shows all followed vendors organized by status
- **Weekly schedule** helps plan visits

### Ordering
- **Order Ahead** optional — not all vendors support it
- **Simple flow** — no accounts required for browsing
- **Guest checkout** available, account for saved payment

### Feedback Loop
- **Review prompts** after visits
- **Quick tags** make reviewing fast
- **Reviews visible** to other customers
