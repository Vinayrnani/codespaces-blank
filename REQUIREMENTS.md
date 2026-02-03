# Attendance & Addon Management System Requirements

## Overview
The system manages daily attendance tracking with intelligent addon management based on customer packages and preferences.

---

## Customer Packages

### Package Types
1. **Regular (R)** - ₹4,999/month
   - Inclusions: S1 (one salad daily)
   - Free addons: None

2. **Premium (P)** - ₹6,499/month
   - Inclusions: S1 (one salad) + 1 free addon daily
   - Free addons: 1 per day

3. **Couple (CP)** - ₹8,999/month
   - Inclusions: S1 (swappable with S2) × 2 + C (swappable) per person
   - Free addons: 2 per month total

4. **MealBox (M)** - ₹7,800/month
   - Inclusions: M1 (meal box)
   - Free addons: None

**Note:** Subscription is monthly (~26 days, excluding Sundays)

---

## Addon Types & Pricing

### Non-Veg Addons
- **C** - Grilled Chicken: ₹100
- **Pr** - Grilled Prawns: ₹140
- **F** - Grilled Fish: ₹110
- **SE** - Scrambled Eggs: ₹50
- **BE** - Boiled Eggs: ₹40

### Veg Addons
- **P** - Grilled Paneer: ₹90
- **T** - Grilled Tofu: ₹90
- **A** - Avocado: ₹60
- **V** - Mix Veggies: ₹60

---

## Card UI Design

### Layout (80/20 split)
```
[80% Content Area]                [20% Action]
┌─────────────────────────────────┬─────┐
│ A | CustomerName        [R]     │  +  │  ← Route, Name, Package Badge, Add Button
│ Inc: S1 C(s)                    │     │  ← Inclusions (swappable items)
│ Add: C F                        │     │  ← Extra Addons (removable)
└─────────────────────────────────┴─────┘
```

### Content Area (80%)
1. **Line 1:** Route Letter | Customer Name | Package Badge
   - Route: A, B, C, etc.
   - Name: Customer nickname (prominent)
   - Badge: R (Regular), P (Premium), CP (Couple), M (MealBox)

2. **Line 2:** Inclusions
   - Shows package-included items
   - Swappable items marked with (s) indicator
   - Tap to initiate swap

3. **Line 3:** Extra Addons
   - Customer-requested addons
   - Tap to remove addon

### Action Area (20%)
- Large **+** button
- Tap to open addon selection grid
- Shows available addons for the day

---

## Interactions

### Add Addon
1. Tap **+** button on card
2. Popup grid appears with available addons for the day
3. Select addon → Letter added to Line 3 (Extra Addons)
4. Multiple same addons possible (e.g., "C C F")

### Remove Addon
- Tap addon letter in **Line 3** → Addon removed

### Swap Inclusion
- Tap addon letter in **Line 2** → Swap dialog appears
- Customer can swap (e.g., S1 ↔ S2, C ↔ other addon)

---

## Chef Logic

### Daily Addon Rotation
1. Chef decides variety and quantities based on **Premium customer count**
2. Addons automatically rotated to each customer based on:
   - Historical addon data
   - Previous day's assignment
   - Customer preferences

### Addon Assignment Strategy
- **Rotation ensures variety** for regular customers
- **Chef capacity** determines daily addon mix available
- **Manual swap** available on customer request

---

## Data Structure Considerations

### Customer Record should include:
- Customer ID, Name, Route
- Package Type (R/P/CP/M)
- Subscription Start Date
- Package Inclusions (items included with package)
- Free Addon Count (remaining for month)
- Addon History (for rotation logic)

### Daily Attendance Record should include:
- Customer ID
- Date
- Status (delivered/skipped)
- Addons Provided
- Addon Cost (if paid addon)
- Whether addon used free quota or charged

---

## UI Reference
See `Test.html` for card design template
