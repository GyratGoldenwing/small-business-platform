# Small Business Platform

## Project Overview

A unified platform for mobile and cottage businesses (food trucks, home bakers, market vendors) that combines compliance tracking, operations management, customer discovery, and social media in one place.

**Core Philosophy:** "Give owners everything they need, but make it easy and not overwhelming for them to succeed."

## Problem We're Solving

Small mobile/cottage businesses currently need 4-5 separate apps and spend $28K+/year on permits while working 16+ hour days. No unified solution exists that handles:
- Compliance & permit tracking (the #1 underserved need)
- Customer discovery & location broadcasting
- Social media management
- Order management

## Target Verticals

1. **Food Trucks** (launch vertical)
2. **Cottage Food / Home Bakers**
3. **Farmers Market Vendors**

## Architecture

```
CORE PLATFORM (shared across verticals)
├── Compliance Engine
├── Operations Hub
├── Social Hub
└── Customer App

VERTICAL MODULES
├── Food Truck Module
├── Cottage Food Module
└── Market Vendor Module
```

## Key Documents

- `research/competitive-analysis.md` - Market landscape and competitor gaps
- `research/user-sentiment-research.md` - Real user pain points from forums/discussions
- `docs/core-features.md` - Full feature specification and MVP definition
- `design/wireframes-owner-app.md` - Owner app screens (dashboard, permits, location, social)
- `design/wireframes-customer-app.md` - Customer app screens (map, profiles, ordering)

## Design Principles

1. Every feature must save time, not add tasks
2. Compliance should feel automatic, not burdensome
3. Social media should be one-click, not a chore
4. Mobile-first for owners (they're never at a desk)
5. Desktop power for planning and reporting

## MVP Scope

**Owner Features:**
- Permit tracker with smart reminders
- Location broadcast (one-tap "I'm here")
- Weekly schedule planner
- One-click social posts
- Document vault for permits/certificates

**Customer Features:**
- Live map of operating vendors
- Vendor profiles with menus
- Favorites with location alerts

## Tech Stack

TBD - To be defined during technical architecture phase

## Development Status

- [x] Competitive analysis
- [x] User sentiment research
- [x] Core feature definition
- [x] Wireframes (owner app + customer app)
- [ ] Technical architecture
- [ ] Business model
- [ ] Prototype
